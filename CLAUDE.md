# CLAUDE.md

Two standalone CLI scripts, no build step, no package manager beyond what's
declared inline:

- `git-mcp-host` — declares its own deps via a PEP 723 `# /// script` block
  and runs through `uv run --script`. If it needs a new dependency, add it
  there, not to a requirements file.
- `git-broker` — stdlib only, on purpose (it has to run on a bare host
  without assuming a venv exists). Don't add third-party imports here;
  if something needs a library, it probably belongs in `git-mcp-host`
  instead, called over MCP.

`git-broker` locates `git-mcp-host` as a sibling file next to its own
resolved path (`Path(__file__).resolve().parent`), not via a hardcoded
`~/.local/bin` path — the two files must stay in the same directory.

## Testing changes

There's no test suite. Verify by hand against a scratch git repo:

```sh
git init /tmp/scratch-repo && cd /tmp/scratch-repo && git commit --allow-empty -m init
git-broker start
git-broker verify
git-broker stop
```

`verify` covers the read path (`git_status`) and the three negative checks
(force-push branch, path-escaping add, unknown remote) — if you change the
allowlist logic in `git-mcp-host`, extend `cmd_verify` in `git-broker` to
cover the new case rather than checking it by hand once and moving on.

## Safety invariant

`git-mcp-host`'s tool surface is a fail-closed allowlist: force push,
delete, reset, clean, rebase, amend, `--no-verify`, and arbitrary git args
must stay structurally impossible, not just discouraged in a docstring. Any
change that adds a new git_* tool needs to argue explicitly why it can't be
used to rewrite history or bypass hooks/signing.
