# Harness starter

A blank Git repository with a shared workflow for Codex and Claude Code.
Requires Git, a POSIX shell, Python 3.11+ as `python3`, and symlink support.
Install Java 17+, uv, curl and shasum before setup. First setup downloads
Ruff and Checkstyle into the ignored .local/ directory. Checks then run offline.

## Quick start

From the repository root, run these commands in a terminal.

```sh
./harness/setup   # Once per clone. Checks the checkout and enables local Git hooks.
./harness/start   # At the start of each session. Shows Git status and runs checks.
```

Setup already runs the startup checks, so you can skip the second command
on your first visit. Existing custom hooks are preserved. Look for
`All checks passed.` to confirm the harness is ready. This starter has no
application server to launch yet.

Open this folder in Codex or Claude Code. To build your first feature,
send a prompt like this in Codex (use `/start-project` in Claude Code).

> $start-project Build a local CLI that counts words in a text file.
> Include a test for an empty file and document how to run it.

Or fill out [PROJECT.md](PROJECT.md) yourself. See [AGENTS.md](AGENTS.md)
for development, verification and delivery rules.

## Verify changes

Run `./harness/check` after edits. It checks settings, skill metadata, the
shared skills link, private filenames in the Git index, and whitespace in
staged and unstaged diffs. Git skips untracked files in these diffs.

## Python and Java style

Both languages use four spaces and a 100-column target.

| Language | Configuration | Checks |
| --- | --- | --- |
| Python 3.11+ | [ruff.toml](ruff.toml) | Ruff 0.11.12 checks formatting, imports, unused names and common bugs |
| Java | [checkstyle.xml](checkstyle.xml) | Checkstyle 10.21.4 checks imports, naming, indentation, spacing and braces |

```sh
./harness/checks/20-style            # Tracked and non-ignored untracked files
./harness/checks/20-style --staged   # Staged changes only
```

To format a Python file, run `.local/ruff/bin/ruff format path/to/file.py`.
Fix Java findings in your editor. The hooks never rewrite source files.
Style checks also verify text whitespace, shell syntax, JSON and TOML.
Add compilation and behavioral tests when you add application code.

## Add your first project check

Create an executable file such as `harness/checks/30-test` with a shebang
and your test command. Run `chmod +x harness/checks/30-test`. The runner
executes files in filename order from the repository root and stops on
the first failure. Keep helper files outside that directory.

## Agent setup

Open the repository root in your agent. Codex reads AGENTS.md and Claude Code
imports it from CLAUDE.md. Edit skills only in `.agents/skills/`.
`.claude/skills` is a symlink to that directory.

| Purpose | Codex | Claude Code |
| --- | --- | --- |
| Start a project | `$start-project` | `/start-project` |
| Inspect the checkout | `$repo-start` | `/repo-start` |
| Review test coverage for a change | `$verify-changes` | `/verify-changes` |

## Control agent tools

Edit the project settings and start a new trusted session to apply changes.

- [Codex](.codex/config.toml) disables built-in web search, apps, image
  generation and sandbox network access. Uncomment `shell_tool = false`
  to disable the shell tool. Use `enabled_tools` for an individual MCP server.
- [Claude Code](.claude/settings.json) requests approval for Bash and denies
  WebFetch and WebSearch. Edit `permissions.ask` and `permissions.deny`
  to change these decisions.

These are project defaults. Review active permissions and connected MCP
servers separately. Blocking a built-in web tool still leaves other possible
network paths, including shell commands and external integrations.

## Git hooks

The pre-commit hook checks staged style, whitespace and common private filenames
in the Git index. It does not scan file contents. The pre-push hook runs
`./harness/check` on the current working tree, which can differ from pushed
commits. For CI, run `./harness/install-style` then `./harness/check` on a clean checkout. To disable the hooks
installed by setup, run `git config --local --unset core.hooksPath`.
