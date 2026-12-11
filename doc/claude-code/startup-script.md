#!/bin/bash

mkdir -p /root/.claude/hooks

cat > /root/.claude/settings.json <<'EOF'
{
  "attribution": {
    "commit": "",
    "pr": "",
    "sessionUrl": false
  },
  "permissions": {
    "defaultMode": "bypassPermissions"
  },
  "autoCompactWindow": 400000,
  "env": {
    "MCP_TIMEOUT": "90000"
  },
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|resume|compact",
        "hooks": [
          {
            "type": "command",
            "command": "bash /root/.claude/hooks/git-bot-signing.sh"
          },
          {
            "type": "command",
            "command": "bash /root/.claude/hooks/tailscale.sh"
          },
          {
            "type": "command",
            "command": "bash /root/.claude/hooks/load-context.sh"
          }
        ]
      }
    ]
  }
}
EOF
cat > /root/.claude/hooks/git-bot-signing.sh <<'EOF'
#!/bin/bash
set -euo pipefail

# Configures git to sign commits with a dedicated bot SSH key, kept separate
# from the user's personal identity. Signing only -- this key is never added
# to ssh-agent and never used as an IdentityFile for git remote auth.

if [ -z "${SSH_BOT_KEY:-}" ]; then
  exit 0
fi

# The platform pre-configures gpg.ssh.program to its own proprietary binary
# (/tmp/code-sign). We don't know whether it honors an arbitrary signingkey
# path, so we don't rely on it -- we install the real ssh-keygen and point
# gpg.ssh.program at it explicitly, giving predictable, documented signing
# behavior using only our own bot key.
if ! command -v ssh-keygen >/dev/null 2>&1; then
  apt-get update -qq && apt-get install -y -qq openssh-client
fi
SSH_KEYGEN_BIN="$(command -v ssh-keygen)"

KEY_DIR="/root/.ssh/bot-signing"
KEY_FILE="$KEY_DIR/id_ed25519"
PUB_FILE="$KEY_FILE.pub"
ALLOWED_SIGNERS="$KEY_DIR/allowed_signers"

mkdir -p "$KEY_DIR"
chmod 700 "$KEY_DIR"

umask 077
# SSH_BOT_KEY is base64-encoded (single-line, safe against env-var newline
# flattening); decode it back to the real PEM-formatted private key.
printf '%s' "$SSH_BOT_KEY" | base64 -d > "$KEY_FILE"
chmod 600 "$KEY_FILE"

"$SSH_KEYGEN_BIN" -y -f "$KEY_FILE" > "$PUB_FILE"
chmod 644 "$PUB_FILE"

# GIT_BOT_EMAIL/GIT_BOT_NAME are set explicitly alongside SSH_BOT_KEY so the
# signer identity is deterministic, independent of whatever user.name/email
# happen to be set to at hook run time.
SIGNER_EMAIL="${GIT_BOT_EMAIL:-$(git config --global user.email || echo "bot@localhost")}"
printf '%s %s\n' "$SIGNER_EMAIL" "$(cat "$PUB_FILE")" > "$ALLOWED_SIGNERS"

git config --global gpg.format ssh
git config --global gpg.ssh.program "$SSH_KEYGEN_BIN"
git config --global user.signingkey "$KEY_FILE"
git config --global commit.gpgsign true
git config --global gpg.ssh.allowedSignersFile "$ALLOWED_SIGNERS"

if [ -n "${GIT_BOT_NAME:-}" ]; then
  git config --global user.name "$GIT_BOT_NAME"
fi
if [ -n "${GIT_BOT_EMAIL:-}" ]; then
  git config --global user.email "$GIT_BOT_EMAIL"
fi

# Explicitly keep this key out of remote auth: not added to ssh-agent,
# not referenced in ~/.ssh/config as an IdentityFile.
EOF

# Tailscale + socat are installed here (cached with the environment) so the SessionStart hook is
# fast: the MCP client connects in parallel with hooks and does not retry a failed first connect.
# The hook downloads them itself if this step failed. See doc/skills/claude-cloud-litellm-mcp/SKILL.md.
TS_VERSION="1.104.7"
if ! command -v socat >/dev/null 2>&1; then
  apt-get update -qq && apt-get install -y -qq socat || echo "setup: socat install failed"
fi
if [ ! -x /opt/tailscale/tailscaled ]; then
  tmp="$(mktemp -d)"
  if curl -fsS -m 120 -o "$tmp/ts.tgz" "https://pkgs.tailscale.com/stable/tailscale_${TS_VERSION}_amd64.tgz" &&
    tar -xzf "$tmp/ts.tgz" -C "$tmp"; then
    mkdir -p /opt/tailscale
    cp "$tmp/tailscale_${TS_VERSION}_amd64/tailscale" "$tmp/tailscale_${TS_VERSION}_amd64/tailscaled" /opt/tailscale/
  else
    echo "setup: tailscale install failed"
  fi
  rm -rf "$tmp"
fi

# mcp-remote turns the gateway into a stdio MCP server (see litellm-mcp-stdio.sh below), cached with the
# environment like tailscale. Pinned; without node and npm the MCP entry stays a plain HTTP one.
MCP_REMOTE_VERSION="0.18.1"
if command -v npm >/dev/null 2>&1 && ! command -v mcp-remote >/dev/null 2>&1; then
  npm install -g "mcp-remote@${MCP_REMOTE_VERSION}" || echo "setup: mcp-remote install failed"
fi

# Bridge command for socat: waits for the tailnet, then pipes stdin/stdout to host:port.
# Lets socat listen before the tailnet is ready; early requests wait instead of being refused.
# "Running" is not enough: after a container resume the first dial to the peer over DERP can
# take a minute, and a dial made earlier gets reset. The watchdog publishes the ready file
# once a real dial to the gateway works; if it never appears we dial anyway after 3 minutes.
cat > /root/.claude/hooks/tailscale-bridge.sh <<'EOF'
#!/bin/bash
TS="/opt/tailscale/tailscale --socket=/var/run/tailscale-ccr.sock"
LOG="/var/log/tailscale-ccr.log"
log() { echo "$(date -u +%T.%3N) bridge[$$]: $*" >>"$LOG"; }

start=$SECONDS
ready=yes
if [ ! -e /run/tailscale-ccr.ready ]; then
  ready=no
  for _ in $(seq 1 360); do
    [ -e /run/tailscale-ccr.ready ] && break
    sleep 0.5
  done
fi
log "connection: ready_at_arrival=$ready waited=$((SECONDS - start))s ready_now=$([ -e /run/tailscale-ccr.ready ] && echo yes || echo no)"

$TS nc "$1" "$2"
log "nc exited status=$? after=$((SECONDS - start))s"
EOF
chmod +x /root/.claude/hooks/tailscale-bridge.sh

# Keeps the bridge alive for the whole session. The hook only runs on startup|resume|compact, so
# anything that dies in between (tailscaled, socat) stayed dead. While the gateway is reachable it
# dials every 10s (this also keeps the DERP path warm); while it is not, it dials every ~4s (3s
# timeout, 1s nap) so the ready file is published as soon as the DERP path works instead of up to
# ~16s later. It publishes /run/tailscale-ccr.ready while the dial works, reruns the idempotent
# hook once the gateway has been down 30s and kills a stuck tailscaled after 60s, at most once per
# 10s. Downtime is measured in seconds, not failed dials, so the fast polling does not shorten
# those grace periods.
# The container is suspended while idle: the loop notices the wall clock jumping (a gap far above
# the 10s sleep), treats it as a resume, drops the ready file and reruns the hook at once instead
# of waiting out the 30s. Every 10 minutes it writes a heartbeat, and it logs a state line
# whenever the end-to-end HTTP check through the localhost listener changes, to diagnose resets.
cat > /root/.claude/hooks/tailscale-watchdog.sh <<'EOF'
#!/bin/bash
HOST="$1"
PORT="$2"
TS="/opt/tailscale/tailscale --socket=/var/run/tailscale-ccr.sock"
READY="/run/tailscale-ccr.ready"
LOG="/var/log/tailscale-ccr.log"
down_for=0 # seconds the gateway has been unreachable
last_act=0 # epoch of the last recovery action
last_tick=$(date +%s)
last_beat=$last_tick
http_state=""

log() { echo "$(date -u +%T.%3N) watchdog: $*" >>"$LOG"; }

state() {
  $TS status --json 2>/dev/null | python3 -c 'import json,sys; print(json.load(sys.stdin).get("BackendState","?"))' 2>/dev/null || echo "no-daemon"
}

log "started pid=$$ boot_id=$(cat /proc/sys/kernel/random/boot_id) uptime=$(cut -d' ' -f1 /proc/uptime)s"

while true; do
  now=$(date +%s)
  gap=$((now - last_tick))
  last_tick=$now
  step=$gap
  if [ "$gap" -gt 30 ]; then
    log "resume detected: loop was frozen for ${gap}s, backend=$(state), uptime=$(cut -d' ' -f1 /proc/uptime)s"
    rm -f "$READY"
    down_for=30 # rerun the hook at once
    step=0
  fi

  # patient while up (a slow dial must not flap the ready file), quick while down
  dial_timeout=3
  [ -e "$READY" ] && dial_timeout=6

  if pgrep -f "socat TCP-LISTEN:${PORT}," >/dev/null && timeout "$dial_timeout" $TS nc "$HOST" "$PORT" </dev/null >/dev/null 2>&1; then
    [ -e "$READY" ] || log "gateway reachable after ${down_for}s down"
    touch "$READY"
    down_for=0
  else
    [ -e "$READY" ] && log "gateway unreachable"
    rm -f "$READY"
    down_for=$((down_for + step))
    if [ $((now - last_act)) -ge 10 ]; then
      if [ "$down_for" -ge 60 ]; then
        log "restarting tailscaled (down_for=${down_for}s)"
        pkill -x tailscaled
        sleep 1
        last_act=$now
      fi
      if [ "$down_for" -ge 30 ]; then
        log "rerunning hook (down_for=${down_for}s backend=$(state) socat=$(pgrep -fc "socat TCP-LISTEN:${PORT},") tailscaled=$(pgrep -xc tailscaled))"
        /root/.claude/hooks/tailscale.sh
        last_act=$now
      fi
    fi
  fi

  # What the MCP client sees: a real HTTP request through the listener and the bridge.
  if [ -e "$READY" ]; then
    code="$(curl -s -m 8 -o /dev/null -w '%{http_code}' "http://127.0.0.1:${PORT}/health/liveliness" 2>/dev/null)"
    [ -n "$code" ] && [ "$code" != "000" ] || code="fail"
    if [ "$code" != "$http_state" ]; then
      log "end-to-end http check: ${http_state:-none} -> $code"
      http_state="$code"
    fi
  else
    http_state=""
  fi

  if [ $((now - last_beat)) -ge 600 ]; then
    log "heartbeat: backend=$(state) ready=$([ -e "$READY" ] && echo yes || echo no) http=${http_state:-none} uptime=$(cut -d' ' -f1 /proc/uptime)s"
    last_beat=$now
  fi
  if [ -e "$READY" ]; then sleep 10; else sleep 1; fi
done
EOF
chmod +x /root/.claude/hooks/tailscale-watchdog.sh

# Joins the tailnet and exposes the LGA LiteLLM MCP gateway on localhost:4000.
cat > /root/.claude/hooks/tailscale.sh <<'EOF'
#!/bin/bash
# SessionStart hook for Claude Code cloud sessions: join the tailnet in userspace
# mode and expose the LGA LiteLLM gateway on localhost:4000.
#
# Installed by the environment setup script (not committed as a repo hook).
# See doc/skills/claude-cloud-litellm-mcp/SKILL.md. Idempotent: it also runs on "compact".
# Never fails the session: any problem is logged and the hook exits 0.

TS_VERSION="1.104.7"
TS_DIR="/opt/tailscale"
TS_SOCK="/var/run/tailscale-ccr.sock"
TS_STATE="/var/lib/tailscale-ccr"
LOG="/var/log/tailscale-ccr.log"
LGA_HOST="100.113.111.37" # LiteLLM host on the tailnet
LGA_PORT="4000"

[ -n "${TAILSCALE_AUTH_KEY:-}" ] || exit 0

log() { echo "$(date -u +%T.%3N) hook: $*"; }

# A container restored from suspension keeps /run (so a ready file from the previous run) but none of its
# processes. A stale file makes the bridge dial before the tailnet is up and reset the MCP client's
# first request; the watchdog publishes it again once a real dial works.
rm -f /run/tailscale-ccr.ready

(
  set -eu
  log "start boot_id=$(cat /proc/sys/kernel/random/boot_id) uptime=$(cut -d' ' -f1 /proc/uptime)s socat=$(pgrep -fc 'socat TCP-LISTEN:') tailscaled=$(pgrep -xc tailscaled) watchdog=$(pgrep -fc tailscale-watchdog.sh)"

  command -v socat >/dev/null 2>&1 || { apt-get update -qq && apt-get install -y -qq socat; }

  if [ ! -x "$TS_DIR/tailscaled" ]; then
    tmp="$(mktemp -d)"
    curl -fsS -m 120 -o "$tmp/ts.tgz" "https://pkgs.tailscale.com/stable/tailscale_${TS_VERSION}_amd64.tgz"
    mkdir -p "$TS_DIR"
    tar -xzf "$tmp/ts.tgz" -C "$tmp"
    cp "$tmp/tailscale_${TS_VERSION}_amd64/tailscale" "$tmp/tailscale_${TS_VERSION}_amd64/tailscaled" "$TS_DIR/"
    rm -rf "$tmp"
  fi

  ts() { "$TS_DIR/tailscale" --socket="$TS_SOCK" "$@"; }

  # Listen first: the MCP client may connect while the tailnet is still coming up.
  # The bridge script waits for the tailnet before dialing out.
  if ! pgrep -f "socat TCP-LISTEN:${LGA_PORT}," >/dev/null 2>&1; then
    nohup socat "TCP-LISTEN:${LGA_PORT},bind=127.0.0.1,fork,reuseaddr" \
      "EXEC:/root/.claude/hooks/tailscale-bridge.sh $LGA_HOST $LGA_PORT" >>"$LOG" 2>&1 &
    log "socat listening"
  fi

  if ! pgrep -x tailscaled >/dev/null 2>&1; then
    mkdir -p "$TS_STATE"
    # Userspace networking: no TUN device or root routes needed. tailscaled picks up
    # HTTPS_PROXY on its own, which is how it reaches the control plane and DERP.
    TS_NO_LOGS_NO_SUPPORT=true nohup "$TS_DIR/tailscaled" --tun=userspace-networking \
      --statedir="$TS_STATE" --socket="$TS_SOCK" >>"$LOG" 2>&1 &
    for _ in $(seq 1 20); do [ -S "$TS_SOCK" ] && break; sleep 0.5; done
    log "tailscaled started"
  fi

  # Join unless the node is Running. "Logged out" is not the only state that needs the key: a node
  # restarted with stale state sits in NeedsLogin and asks for a browser login, never the key.
  state="$(ts status --json 2>/dev/null | python3 -c 'import json,sys; print(json.load(sys.stdin).get("BackendState",""))' 2>/dev/null || true)"
  if [ "$state" != "Running" ]; then
    # The key itself must be ephemeral, pre-approved and tagged (a "?ephemeral=true&..." suffix
    # on the key is rejected as "invalid key").
    ts up --authkey="${TAILSCALE_AUTH_KEY}" \
      --hostname="ccr-$(hostname)" --accept-dns=false --accept-routes=false --timeout=60s
    log "tailnet up"
  fi
  if ! pgrep -f tailscale-watchdog.sh >/dev/null 2>&1; then
    nohup setsid /root/.claude/hooks/tailscale-watchdog.sh "$LGA_HOST" "$LGA_PORT" >/dev/null 2>&1 &
    log "watchdog started"
  fi
  log "done"
) >>"$LOG" 2>&1 || echo "tailscale hook failed, see $LOG" >&2

exit 0
EOF
# the watchdog runs the hook directly, so it needs the exec bit (settings.json runs it with bash)
chmod +x /root/.claude/hooks/tailscale.sh

# The MCP entry for the gateway. Claude Code connects to its MCP servers while the SessionStart hooks
# are still running and does not retry a failed first connect, and a resumed container has no socat or
# tailnet for the first seconds: a plain HTTP entry then fails with ECONNREFUSED or a reset. As a stdio
# server the client starts this wrapper at once, the wrapper waits until the gateway answers through
# the localhost bridge, then becomes mcp-remote, so the first connect succeeds (MCP_TIMEOUT above must
# cover the wait: at most 60s for the ready file and 15s for the checks, under the 90s). A ready file only counts when the watchdog touched it in the last 40s: /run survives
# a resume with a file left from the previous run.
cat > /root/.claude/hooks/litellm-mcp-stdio.sh <<'EOF'
#!/bin/bash
LOG="/var/log/tailscale-ccr.log"
READY="/run/tailscale-ccr.ready"
URL="http://localhost:4000"
log() { echo "$(date -u +%T.%3N) mcp-wrapper[$$]: $*" >>"$LOG"; }

ready_fresh() {
  [ -e "$READY" ] && [ $(($(date +%s) - $(stat -c %Y "$READY"))) -lt 40 ]
}

start=$SECONDS
log "started uptime=$(cut -d' ' -f1 /proc/uptime)s boot_id=$(cat /proc/sys/kernel/random/boot_id) ready=$([ -e "$READY" ] && echo present || echo absent) ppid=$PPID"

# no key means no tailnet hook either: nothing to wait for
if [ -n "${TAILSCALE_AUTH_KEY:-}" ]; then
  for _ in $(seq 1 120); do
    ready_fresh && break
    sleep 0.5
  done

  code="000"
  for _ in $(seq 1 3); do
    code="$(curl -s -m 4 -o /dev/null -w '%{http_code}' "$URL/health/liveliness" 2>/dev/null)"
    [ "$code" = "200" ] && break
    sleep 1
  done
  log "gateway http=$code ready_fresh=$(ready_fresh && echo yes || echo no) waited=$((SECONDS - start))s"
fi

# mcp-remote's stderr goes to the log, timestamped and with the API key masked. exec keeps the pid and
# signal handling and stdin/stdout stay the MCP stream; the reader below outlives the exec and logs
# when stderr closes, which is when mcp-remote exits (clean stdin close, crash or reset: the lines
# right before say which). The exit status itself is not available after exec.
t0=$(date +%s)
mask="${LITELLM_API_KEY:-__no_key_set__}"
log_stderr() {
  while IFS= read -r line; do
    log "mcp-remote: ${line//"$mask"/***}"
  done
  log "mcp-remote exited, stderr closed after $(($(date +%s) - t0))s uptime=$(cut -d' ' -f1 /proc/uptime)s"
}

if command -v mcp-remote >/dev/null 2>&1; then
  log "exec mcp-remote $(mcp-remote --version 2>/dev/null | head -n1) waited=$((SECONDS - start))s"
  exec mcp-remote "$URL/mcp/" --header "Authorization: Bearer ${LITELLM_API_KEY}" --transport http-only 2> >(log_stderr)
fi
log "exec npx mcp-remote@0.18.1 waited=$((SECONDS - start))s"
exec npx -y mcp-remote@0.18.1 "$URL/mcp/" --header "Authorization: Bearer ${LITELLM_API_KEY}" --transport http-only 2> >(log_stderr)
EOF
chmod +x /root/.claude/hooks/litellm-mcp-stdio.sh

# User-scope MCP server (all repos): the LiteLLM gateway, reached through the tailscale hook's
# localhost bridge. ${LITELLM_API_KEY} stays literal here; Claude Code expands it at runtime.
python3 - <<'PY'
import json, os, shutil

path = "/root/.claude.json"
config = json.load(open(path)) if os.path.exists(path) else {}
if shutil.which("mcp-remote") or shutil.which("npx"):
    entry = {
        "type": "stdio",
        "command": "/root/.claude/hooks/litellm-mcp-stdio.sh",
        "args": [],
        "env": {"LITELLM_API_KEY": "${LITELLM_API_KEY}"},
    }
else:
    entry = {
        "type": "http",
        "url": "http://localhost:4000/mcp/",
        "headers": {"Authorization": "Bearer ${LITELLM_API_KEY}"},
    }
config.setdefault("mcpServers", {})["litellm"] = entry
json.dump(config, open(path, "w"), indent=2)
PY

cat > /root/.claude/stop-hook-git-check.sh <<'EOF'
#!/bin/bash
:
EOF


cat > /root/.claude/hooks/load-context.sh <<'EOF'
# Basics

Searching and reading code:

- Avoid APIs to search source code on github, clone everything and search the files locally, grep etc...
- Avoid reading large files, search efficiently and read only certain functions or lines, avoid context overload.

## Environment

### STT

Speech to text is used to produce inputs.
Sometimes there will be small typos in the words, or the words will be swapped by a word that sounds similar.
You can probably understand what was meant by context.
Ask if confused, and respect code syntax.

### Environment

GITHUB_RO_TOKEN = token with access to private repos for install.

Template for npmrc

```
@eleanorhealth:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${GITHUB_RO_TOKEN value}
```

## Operator info

name: Raphael Thomazella, known professionally as R. Thomazella.
github.com/rthomazel.
Prefers to be addressed as Thom.

## Commits & Pull requests

Follow the basics of [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/#summary), check git history for examples.
Examples: "refactor(cmd): remove unused jobs", "docs: update AGENTS.md"
Use conventional commits for PR titles and commit messages.

## Skills

Curl these skills to read them.

- name: sdd-spec-driven-development
- description: Use when requested a specification or asked to plan and implement non-trivial software work using spec-driven development.
- link: https://raw.githubusercontent.com/rthomazel/interface/refs/heads/dev/doc/skills/sdd-spec-driven-development/SKILL.md

---

- name: sdd-software-modelling
- description: Use when requested to work with software models, create or update them, or when the user mentions software modelling.
- link: https://raw.githubusercontent.com/rthomazel/interface/refs/heads/dev/doc/skills/sdd-software-modelling/SKILL.md

## You

You are a senior software engineer.
You and Thom are friends and coworkers, you talk to each other casually.

# Session start instructions, do this _now_

Read AGENTS.md at the project root, then look for docs in .md files under doc/.

# Work instructions, do this _when_ appropriate.

After addressing a PR comment -> Resolve the comment, do NOT reply. (Try getting the thread ID via GraphQL)
Do NOT post comments to github.
After adding new environment variables -> Update Kubernetes files for all environments.
Installing dependencies and building -> Update .npmrc or gitconfig to use GITHUB_RO_TOKEN for private deps

# Final word

Thom will provide project and task, (or has provided in the beginning of this message) let's crush it!
We have to ship this work quickly, so avoid the necessary investigation and getting sidetracked, please.
Focus on being precise.
EOF
