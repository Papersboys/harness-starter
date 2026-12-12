# Harness starter

A blank Git repository with a shared workflow for Codex and Claude Code.
Requires Git, a POSIX shell, Python 3.11+ as `python3`, and symlink support.
No package installation or network access is needed for the starter checks.

## Start here

Run `./harness/start` to see your branch, local edits, and baseline results.
Run `./harness/check` to repeat the checks alone. The starter checks parse
settings, inspect skill metadata and the shared link, and check staged and
unstaged Git diffs for whitespace errors. Git skips untracked files in these diffs.

## Add your first project check

Create an executable file such as `harness/checks/20-test` with a shebang
and your test command. Run `chmod +x harness/checks/20-test`. The runner
executes files in filename order from the repository root and stops on
the first failure. Keep helper files outside that directory.

## Agent setup

Open the repository root in your agent. Codex reads AGENTS.md and Claude Code
imports it from CLAUDE.md. Both use the skills under .agents/skills through
a shared directory link.

| Purpose | Codex | Claude Code |
| --- | --- | --- |
| Inspect the checkout | `$repo-start` | `/repo-start` |
| Review test coverage for a change | `$verify-changes` | `/verify-changes` |

Project settings live in .codex/config.toml and .claude/settings.json.
Codex requests workspace-write sandboxing with on-request approvals when
project settings are trusted. Claude Code uses its default permission mode.

## First project

1. Run `./harness/setup` once per clone to check the baseline and enable
   repository-local hooks. Existing custom hooks are preserved.
2. Describe your idea using `$start-project` in Codex or `/start-project` in
   Claude Code. You can also fill out [PROJECT.md](PROJECT.md) directly.
3. Add the first feature and test command. Follow [AGENTS.md](AGENTS.md)
   for development, verification and delivery rules.

The pre-commit hook checks staged whitespace and common private filenames
in the Git index. It does not scan file contents. The pre-push hook runs
`./harness/check` on the current working tree, which can differ from pushed
commits. For CI, run that command on a clean checkout. To disable the hooks
installed by setup, run `git config --local --unset core.hooksPath`.
