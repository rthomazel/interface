---
name: claude-cloud-litellm-mcp
description: Use when the litellm MCP server is missing or failed in a Claude Code cloud (claude.ai/code) session, when debugging the tailscale hook or localhost:4000 bridge, or when changing the tailnet ACL, auth key or cloud setup script for LiteLLM MCP access.
---

# Cloud sessions: LiteLLM MCP over Tailscale

Cloud sessions reach the LGA LiteLLM MCP gateway (`100.113.111.37:4000`, tailnet only) through a
userspace Tailscale node. The code lives in `doc/claude-code/startup-script.md`: the setup script,
the SessionStart hook (`/root/.claude/hooks/tailscale.sh`), the bridge script
(`tailscale-bridge.sh`), the watchdog (`tailscale-watchdog.sh`) and the user-scope MCP entry.

## Design

- The container joins the tailnet with an **ephemeral, pre-approved, tagged** auth key
  (`TAILSCALE_AUTH_KEY`, tag `tag:claude-code-remote`). `tailscaled` runs in userspace mode and reaches
  the control plane and DERP through the session's HTTPS proxy (`*.tailscale.com` is allowlisted). The
  proxy has no UDP, so DERP over HTTPS is the only data path.
- `socat` bridges `localhost:4000` to the gateway through `tailscale nc`. The bridge script waits
  for the tailnet before dialing, so socat can listen at once.
- The watchdog (started by the hook) dials the gateway every 10s while it is reachable, which keeps
  the DERP path warm, and every ~4s (3s timeout, 1s nap) while it is not, so the ready file appears
  soon after the path works. It touches `/run/tailscale-ccr.ready` while the dial works. The bridge
  waits for that file instead of just `Running`. Once the gateway has been down 30s it reruns the hook;
  after 60s it kills `tailscaled` first. Both are counted in seconds, so the fast polling does not
  shorten them, and act at most once per 10s.
- The watchdog also hashes the key's tool list (`/mcp-rest/tools/list`, every loop, ~10s while the gateway
  is reachable) and kills `mcp-remote` when it changes, so a grant or a new tool reaches the client without a
  manual bounce. The client respawns `mcp-remote` on its next call and lists again.
- A user-scope MCP entry (`/root/.claude.json`) points at `http://localhost:4000/mcp/` with
  `Authorization: Bearer ${LITELLM_API_KEY}`; the `${...}` is expanded at runtime, never written to disk.
- Tailnet ACL: gateway host tagged `tag:ai-gateway`; the cloud tag may reach only
  `tag:ai-gateway` on `tcp:4000`; no allow-all rule; `rthomazel` may reach everything. Tagged nodes
  are not covered by user rules, so check the gateway host can still reach any node it needs.

## Startup race

The MCP client connects in parallel with SessionStart hooks and does not retry a failed first connect.
Once, the hook spent ~13s on `apt-get install socat` and the first connect got ECONNREFUSED.
Mitigations: the setup script installs tailscale and socat (cached), socat listens first, and the
bridge waits for the tailnet. Cold-start test: a request fired 0.3s after the hook started waited 8.3s
and returned 200. Timestamps are in `/var/log/tailscale-ccr.log` (`hook:` lines). If `litellm` still
shows as failed, reconnect with `/mcp`.

## Container restarts

A resumed or restarted container loses all processes. The `resume` hook restarts them, but the first
dial to the gateway over DERP can take a minute, and the MCP client that connects meanwhile gets
`ECONNRESET` (logs show `magicsock: new contact ... via=derp` repeating). The ready file makes the
bridge hold those requests until the path works. Before the watchdog, a process dying between hook
runs stayed dead. Watchdog lines are in `/var/log/tailscale-ccr.log` (`watchdog:`).

An idle session is not just idle: the container is suspended and restored with a new `boot_id` and
`uptime` of a few seconds. Every process dies, including the stdio wrapper, so the MCP client restarts
it and `litellm` looks "still connecting" until the gateway answers (measured: 14s before the fast
polling, of which ~6s was the first dial waiting out the watchdog's timeout and 10s sleep; the log line
`gateway reachable after Ns down` now says how long the path took). Idle-timeout keepalives cannot help
here; a fast first dial after resume does.

Reading a restore in `/var/log/tailscale-ccr.log`, in order: `hook: start boot_id=...` (new boot_id,
tiny uptime), `watchdog: started`, `watchdog: gateway reachable`, then `mcp-wrapper[pid]: gateway http=200
... waited=Ns` (N is the user-visible gap). The wrapper also logs its `started` line with `boot_id` and
`ppid`, then `exec mcp-remote <version>`, every `mcp-remote:` stderr line (API key masked) and
`mcp-remote exited, stderr closed after Ns` when it ends. The lines just before the exit say why
(`ECONNRESET`, clean stdin close, crash).

## Recovery: stuck in NeedsLogin

Symptom: `litellm` fails with `CONNECT_TIMEOUT` or `ECONNREFUSED`, `/var/log/tailscale-ccr.log` shows
`machineAuthorized=false; authURL=true` and the watchdog repeating `restarting tailscaled` /
`rerunning hook` with growing `fails=`. The node lost its registration (ephemeral nodes are deleted
after a while offline) and tailscaled restarted with stale state, so it waits for a browser login
and the hook never ran `tailscale up --authkey`. Reset it, then reconnect `litellm` with `/mcp`:

```bash
pkill -f tailscale-watchdog.sh; pkill -x tailscaled
rm -rf /var/lib/tailscale-ccr /var/run/tailscale-ccr.sock /run/tailscale-ccr.ready
bash /root/.claude/hooks/tailscale.sh   # logs "hook: tailnet up", restarts the watchdog
```

The hook now joins whenever `BackendState` is not `Running`. If a fresh `tailscale up --authkey` is
still refused, the key is expired or revoked: make a new ephemeral, pre-approved, tagged key and update
`TAILSCALE_AUTH_KEY` in the environment.

## New tool not showing up (mcpkeys / api_keys)

After adding a tool to `services/mcpkeys/keys.yaml` (lga) and deploying it, the session may not list
`api_keys-<tool>`. Work through these in order, least intrusive first, and stop at the first that works:

1. **Key permission.** A virtual key only lists and calls the MCP tools it was granted (UI: Keys, the key,
   MCP servers), so a new tool is invisible until granted. Raw `tools/list` with the session key hides it too,
   which looks like a stale cache but is not. Thom grants it; the agent cannot.
2. **Gateway view.** The gateway applies grants at once, no LiteLLM restart. Check with the key's own view and
   grep the full output (do not truncate it):
   `curl -s "localhost:4000/mcp-rest/tools/list?server_id=api_keys" -H "Authorization: Bearer $LITELLM_API_KEY" | grep -o '"name":"eh_[a-z_]*"'`
   (the REST list follows the key's permissions; without `server_id` it returns every server and names are not
   prefixed). Call it end to end with `POST /mcp-rest/tools/call` and
   `{"server_id":"api_keys","name":"<tool>","arguments":{"method":"GET","path":"/..."}}`.
3. **Client list.** Kill only `mcp-remote` (`pkill -f "node /opt/node22/bin/mcp-remote"`), make any litellm call
   so the client respawns it, wait ~20s, then `ToolSearch select:mcp__litellm__api_keys-<tool>`. Tailscale,
   socat and the watchdog stay up. A new session also works. The watchdog does this itself within ~10s when
   its tool-list hash changes (see Design).
4. **Restart LiteLLM** only if the gateway view (step 2) still lacks the tool after the grant. LiteLLM has no
   tool cache reload endpoint (`/v1/mcp/server` only lists servers, the registry is disabled). Run it detached
   (`nohup sh -c 'sleep 1; docker compose restart litellm' &`): the maintenance shell goes through LiteLLM and
   the restart drops every MCP tool for ~45s.

Tested with the `bench-file_delete` tool, no LiteLLM restart in either direction:

- **Revoke:** the key's `tools/list` and the REST list dropped it at once, and a call failed with
  `Tool 'file_delete' is not allowed for your key/team on server 'bench'`. The client kept the old schema
  until `mcp-remote` was bounced and a call made; then the tool left the session's tool list.
- **Re-grant:** the gateway listed it at once; after one bounce the tool was back in the session within ~20s.

For `eh_doppler` a LiteLLM restart was done before checking step 2, so it was never shown to be necessary.

## Gotchas

- The watchdog runs `tailscale.sh` directly, so the file needs the exec bit (`chmod +x`, now in the
  setup script). Without it the `rerunning hook` lines are logged but nothing runs, and the
  "Permission denied" is not logged. settings.json runs the hook with `bash`, which hides the problem
  at session start.
- The auth key must be ephemeral, pre-approved and tagged on the key itself. A `?ephemeral=true&...`
  suffix on the key is rejected with `invalid key`. A tagged key needs `tagOwners` for the tag.
- The hook matcher is `startup|resume|compact`. A resumed container keeps binaries and state but
  loses processes, so without `resume` nothing restarts them.
- The hook starts only what is not running and logs in only when the node is not `Running`, so a
  rerun on a healthy node is a no-op.
- The hook returns once the processes run; the node can take a second more to be `Online`.
- `tailscale ping` (disco/TSMP) succeeds regardless of ACLs. Test ACLs with a TCP connect (see below).

## Checks

```bash
TS="/opt/tailscale/tailscale --socket=/var/run/tailscale-ccr.sock"
$TS status --json | python3 -c "import json,sys; d=json.load(sys.stdin); s=d['Self']; print(d['BackendState'], s['HostName'], s.get('Tags'), s.get('Online'))"
curl -s -H "Authorization: Bearer $LITELLM_API_KEY" localhost:4000/health/liveliness
# ACL: rc=0 in ~1s means open, rc=124 means blocked (hung until timeout)
timeout 8 $TS nc 100.113.111.37 4000 </dev/null; echo rc=$?   # expect 0
timeout 8 $TS nc 100.113.111.37 22 </dev/null; echo rc=$?     # expect 124
```

Also check `/mcp` lists `litellm` as connected without a manual reconnect, and that the `compact`
hook run is an idempotent no-op (not yet checked).
