# gitman — Claude Code plugin design

**Date:** 2026-07-05
**Status:** Approved (pending spec review)

## Problem

Roughly 10% of session tokens are spent on git commands and their output. For git *write* commands (add, commit, push, …) Claude does not need the output — only confirmation of success. Often the user has already run the command themselves, or would rather run it in their own terminal.

## Solution

A Claude Code plugin whose PreToolUse hook intercepts git write commands before they run, shows a native Windows dialog with the exact command, and offers:

- **Run** — the hook executes the command itself and reports only exit status (plus a trimmed error tail on failure). Claude never sees raw git output.
- **Done manually** — the user already ran it; the hook tells Claude the command is done, do not re-run, continue with the next task.
- **Cancel** — the user declines; Claude stops and asks what to do.

Both non-cancel paths return `permissionDecision: "deny"` with a crafted reason string — deny-with-reason is the mechanism for replacing a tool call's result with a short message, which is where the token savings come from.

## Scope

**Intercepted (git write commands):** `add`, `commit`, `push`, `pull`, `fetch`, `merge`, `rebase`, `tag`, `checkout`, `switch`, `branch` (with creation/deletion flags), `stash`, `reset`, `revert`, `cherry-pick`, `restore`, `clean`, `rm`, `mv`.

**Passed through untouched (no dialog, no hook decision):**
- Git read commands: `status`, `diff`, `log`, `show`, `blame`, and anything else not in the write list. Claude needs their output to reason.
- All non-git commands.

**Also handled:**
- `rtk git <write-cmd> …` prefix (the user's rtk wrapper).
- Command chains (`… && git commit …`): if any segment is a git write command, the whole chain is intercepted and shown in the dialog verbatim; Run executes the entire chain.

## Architecture

```
gitman/
├── .claude-plugin/
│   └── plugin.json          # name, version, description
├── hooks/
│   ├── hooks.json           # PreToolUse hook on Bash tool
│   └── gitman.ps1           # the hook script (PowerShell 5.1 compatible)
└── docs/superpowers/specs/  # this spec
```

- **plugin.json** — standard Claude Code plugin manifest.
- **hooks.json** — registers `gitman.ps1` as a PreToolUse hook with matcher `Bash`. Hook timeout set generously high (dialog has no timeout of its own; see Error handling).
- **gitman.ps1** — reads hook JSON from stdin, decides, writes hook JSON to stdout.

## Hook script flow

1. Read stdin JSON; extract `tool_input.command`.
2. Parse: strip optional `rtk ` prefix per segment; split on `&&`/`;`/`||` for chain detection.
3. If no segment is a git write command → exit 0 with no output (no decision; normal permission flow applies).
4. Otherwise show a WinForms dialog (topmost window) displaying the full command with three buttons: **Run**, **Done manually**, **Cancel**. The dialog waits indefinitely — no timeout.
5. On **Run**: execute the command via the same shell semantics Claude would have used (`bash -c` if available for chains, else `cmd /c`), capture output, then output:
   - success → `deny` with reason `gitman: command executed successfully (exit 0). Do not re-run. Continue.`
   - failure → `deny` with reason `gitman: command failed (exit N). stderr tail: <last ~5 lines>. Do not re-run blindly; decide how to proceed.`
6. On **Done manually**: `deny` with reason `gitman: user already executed this command manually and confirms it succeeded. Do not re-run. Continue with the next task.`
7. On **Cancel**: `deny` with reason `gitman: user declined this command. Stop and ask the user how to proceed.`

Hook output uses the PreToolUse schema:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "<reason>"
  }
}
```

## Error handling

- **Script crash / malformed input:** wrap everything in try/catch; on any internal error, exit 0 with no output so git commands are never blocked by a gitman bug. Fail open.
- **Run-path failure:** exit code + last ~5 lines of stderr in the reason string; enough for Claude to react without full output.
- **No dialog timeout** (per user decision): an unattended session will wait on the dialog. The hooks.json `timeout` field is set high (e.g. 86400s) so Claude Code does not kill the hook while the dialog is open.
- **Non-interactive environments** (no desktop session, e.g. SSH/CI): dialog creation fails → caught → fail open to normal flow.

## Testing

- **Unit-ish:** invoke `gitman.ps1` directly, piping sample hook JSON to stdin; assert on stdout JSON for: non-git command (no output), git read command (no output), git write command with a test flag that auto-selects each button (`GITMAN_TEST_CHOICE` env var bypasses the dialog).
- **Parser cases:** plain `git commit`, `rtk git push`, chain `git add . && git commit -m x`, read-only `git status`, non-git `npm test`.
- **End-to-end:** install the plugin locally, run Claude Code in a scratch git repo, ask it to commit, verify each of the three buttons behaves as specced.

## Out of scope (v1)

- Cross-platform support (Windows-only; script is swappable later without manifest changes).
- Intercepting read commands.
- Batching multiple pending commands into one dialog.
- Configurable command list.
