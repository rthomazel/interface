# Bench MCP toolset

Shell and file editing is provided by the `bench` toolset.
Use `shell` for most file tasks (cat, find, grep).
Use `shell_background` for slow commands; poll with the status tool, you can do other work while waiting.

> note: You may see a `maintenance` toolset; this is another bench but on the host's environment.
> It has the same tools (shell, file editing, setup) with root on the LGA VPS, see "Maintenance toolset".

## Tool schemas

The bench and maintenance tools can be deferred: load a schema with tool search (`select:<name>`) before the first call.
A call with the wrong shape fails with the schema in the error, load it and retry.
Tools added to an MCP server after a release show up in the proxy's tool list after a refresh, restarting the session is not needed.

## Using Shell:

- The canonical input field name is "commands", but "command" is also supported.
  - Good: `commands: ["echo 123"]`
  - Good: `command: ["echo 123"]`
- Provide inputs as a JSON array, not a string:
  - Good: `commands: ["echo 123"]`
  - Bad: `commands: "echo 123"`
- The whole input has to be parsable as JSON, be careful with character scaping.
  - Good: commands: ["cat some file | grep 'db\\|DB\\|sqlite'"]
  - Bad: commands: ["cat some file | grep 'db\|DB\|sqlite'"]
- Avoid complex here documents that will need a lot of scaping, those are error prone.
- Every item in the array is its own process: variables, `cd` and shell state do not carry to the next item.
  An `&&` chain is split into independent commands, so a failed first step does not stop the rest.
  Pass `cwd` instead of `cd path &&`, use literal paths instead of variables set in an earlier item,
  and if one step must follow another, put them in one `bash -c` / script file.
- `shell` times out at 15s (package installs, builds, large restores). Use `shell_background` (5m) and poll with `status`.

## Editing files:

- Use `file_replace` for targeted edits — finds a unique substring and replaces it. Returns a unified diff.
- Use `file_create` for big edits or creating a file. Returns a unified diff.
- Use `file_replace_all` to replace every occurrence of a substring (e.g. renaming a symbol). Also returns a unified diff.
- Prefer two small targeted replacements over one large multi-line block match — large blocks are brittle.
- Both tools error if the file doesn't exist or (for `file_replace`) if the substring isn't uniquely matched, which prevents silent corruption.

## Project setup

The setup tool offers a standard way to setup some repositories, bench can handle some of the work automatically.
Go projects may have private dependencies, go mod download without setup may fail — the setup tool runs bin/setup to set GOPRIVATE.
Before starting work, run the setup tool on the project path to prepare the environment, report errors.
`bin/setup` also recreates the commit signing wrapper (`/usr/local/bin/gpg-passphrase-wrapper`) when it is missing, see the `github` skill.
If signing fails with "cannot exec" for that path, run setup on the repo path again and tell the operator if it keeps failing.

## Where files live

The cloud session's own Bash/Read/Write/Edit tools touch the cloud container, not bench.
Anything under `/projects` on bench is only reachable with the bench shell and file tools.
Do not write bench files with the cloud `Write` tool, the file lands in the wrong machine.

## Maintenance toolset

Use it for the live LGA stack: docker, logs, database dumps, deploys. It runs as root, so read first and keep changes narrow.

- Bench and maintenance are different hosts. The shared folder is `/projects` on bench and `/root/projects` on maintenance.
  Maintenance also has its own plain `/projects` directory, files written there are invisible to bench.
  To hand a file to bench write it under `/root/projects/...` on maintenance and check it from bench (compare sha256).
- The live compose stack is `/root/lga` on maintenance (`docker inspect <container>` shows the compose working dir and config file).
  The checkout for changes is `/root/projects/lga` (`/projects/lga` on bench); do not edit the live directory.
- Database access is through the container: `docker exec <postgres container> psql -U postgres -d <db>`
  and `pg_dump -U postgres -Fc <db> > /root/projects/scratchpad/<name>.dump`. Checksum the dump and list it with `pg_restore -l` before relying on it.
- Deploying one MCP service after its release image is built:
  `cd /root/lga && docker compose pull <service> && docker compose up -d --no-deps <service>`, then read the container logs.
  Do not use the `recreate` script, it takes the whole stack down. Services run their migrations on start, so back up the database first.
- Verify a deploy by comparing before/after fingerprints of the data, for example
  `md5(string_agg(t::text,'|' order by id))` per table, not only by the tool health output.

## Scratch Postgres on bench

For dry runs on a copy of live data, restore into a throwaway cluster on bench instead of the live database or the maintenance host:
install postgresql with apt, `initdb` a cluster under `/tmp` on a spare port with trust auth, `pg_restore --no-owner --no-privileges` into it.
Stop it with `pg_ctl` when done, and only stop processes you started.
