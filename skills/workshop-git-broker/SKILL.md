---
name: workshop-git-broker
description: Set up host-side git for a Canonical Workshop so a sandboxed coding agent can commit and push with the host's identity, signing key, hooks, and credentials — via the git-mcp-host MCP broker and a Workshop tunnel. Use when asked to "enable git in a workshop", "set up the git broker", "let the sandboxed agent commit/push", or when a workshop needs signed commits.
---

Give a coding agent inside a Canonical Workshop sandbox controlled git access to the project, with **all git operations running on the host**: commits get the host user's identity, commit signing, and hooks; pushes use host credentials. Nothing credential-shaped enters the sandbox.

How it works: `git-mcp-host` (bundled with this skill) is a single-file MCP server run on the host against the project directory. A Workshop **tunnel** exposes its loopback port inside the sandbox, where the agent uses it as an HTTP MCP server. The tool surface is a fail-closed allowlist — force push, delete, reset, clean, rebase, amend, and `--no-verify` do not exist, and all arguments are validated (no flag injection, no path escapes, remotes/branches checked against the real repo).

Division of labour the agent must follow: **edit files via the shared mount; do ALL git via the broker tools** (in-sandbox git has no identity/signing/hooks).

## Step 0 — Preflight

```sh
command -v git-mcp-host || { mkdir -p ~/.local/bin && cp <this-skill-dir>/git-mcp-host ~/.local/bin/ && chmod +x ~/.local/bin/git-mcp-host; }
git -C <project> rev-parse --show-toplevel   # must print <project> — broker requires repo top level
```

The project needs a working workshop. If `.workshop/` doesn't exist (or `workshop list` shows none), don't stop — invoke the `workshop-setup` skill now to create and launch one (pick SDKs matching the project's stack, include `claude-code` so the workshop is agent-ready), then continue with Step 1.

Pick a port: default `3015`; if it's busy (`ss -ltn 'sport = :3015'`) or another project's broker already uses it, pick a free one and use it consistently below. **One broker instance per project, each on its own port.**

## Step 1 — Start the broker on the host

```sh
git-mcp-host <project-dir> --port 3015
```

Run it persistently — a transient user unit survives the terminal:

```sh
systemd-run --user --unit git-mcp-<projname> ~/.local/bin/git-mcp-host <project-dir> --port 3015
```

Verify: `curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:3015/mcp` → **406** (streamable HTTP rejecting a bare GET = server up).

## Step 2 — Declare the tunnel in the workshop definition

In `.workshop/<name>.yaml`, add a tunnel **plug** to one of the regular SDKs (the in-sandbox listen address) and a tunnel **slot** on the `system` SDK (the host-side service address):

```yaml
sdks:
  - name: uv            # any regular SDK already in the workshop
    plugs:
      git-mcp:
        interface: tunnel
        endpoint: 127.0.0.1:3015
  - name: system
    slots:
      git-mcp-host:
        interface: tunnel
        endpoint: 127.0.0.1:3015
```

Endpoint grammar: `host:port` (TCP default), `/udp` suffix, absolute paths or `@name` for unix sockets.

## Step 3 — Launch/refresh and connect

```sh
workshop launch <name>     # or: workshop refresh <name>  if it already exists
workshop connect <name>/<sdk>:git-mcp <name>/system:git-mcp-host
workshop connections       # tunnel row must show the plug AND slot, NOTES=manual
```

The manual `workshop connect` is required: as of Workshop 0.9.2 a `connections:` block in the definition does **not** auto-connect these. The connection persists across stop/start.

Verify from inside:

```sh
workshop exec <name> -- sh -c 'curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:3015/mcp'   # → 406
```

## Step 4 — Register the broker for the sandboxed agent

Inside the workshop (once per workshop):

```sh
workshop exec <name> -- claude mcp add --transport http git http://127.0.0.1:3015/mcp
```

## Step 5 — Verify end-to-end

From inside the workshop, exercise the real flow (via the agent, or `fastmcp.Client` in a uv script): edit a file through the mount, then `git_add` → `git_commit` → `git_push` through the broker. Then confirm **on the host**:

```sh
git -C <project> log -1 --show-signature   # correct author + "Good signature"
```

Hook output (pre-commit/pre-push) appears in the tool results — a hook failure is returned verbatim so the agent can fix and retry.

Negative check (should all be **rejected**, not executed): `git_push` with `branch="--force"`, `git_add` with `paths=["../x"]`, unknown remote.

## Broker tool surface (for reference)

Inspection: `git_status`, `git_diff`, `git_log`, `git_show`, `git_branch_list`, `git_remote_info`.
Commit: `git_add(paths)`, `git_commit(message)`.
Branch: `git_branch_create(name, from_ref?)`, `git_switch(branch)`.
Remote: `git_fetch`, `git_pull` (always `--ff-only`), `git_push(remote?, branch?, set_upstream?)` (never force/delete).

## Notes

- The broker binds loopback only; the tunnel scopes access to connected workshops. If multiple untrusted workshops share a host, add auth before reusing one broker.
- Destructive *file* edits remain possible via the mount — that's mount policy, not the broker's job. History/remote destruction is structurally impossible through the broker.
- Don't commit `.workshop/*.lock`; do commit the workshop YAML.

## Related

- `workshop-setup` skill — base Workshop install/init/launch/verify; run it first.
- Workshop tunnel docs: <https://ubuntu.com/workshop/docs/explanation/interfaces/tunnel-interface> (append `.md` for Markdown).
