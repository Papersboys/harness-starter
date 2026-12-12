# Harness starter

A starter repository with a shared workflow for Codex and Claude Code.
Requires Git, a POSIX shell, Python 3.11+ as `python3`, and symlink support.
Install a JDK 17+ (including javac), uv, curl and shasum before setup. First setup downloads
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

> $start-project Extend both word counters to accept an optional file path.
> Test an empty file and a missing file. Document how to run both versions.

Or fill out [PROJECT.md](PROJECT.md) yourself. See [AGENTS.md](AGENTS.md)
for development, verification and delivery rules.

## Try the examples

Run the [Python](examples/word-count/word_count.py) and
[Java](examples/word-count/WordCount.java) word counters from the repo root.
Each reads UTF-8 text from standard input and prints the number of words
separated by whitespace. Both commands below print `4`.

```sh
printf 'hello from the harness\n' | python3 examples/word-count/word_count.py
printf 'hello from the harness\n' | java examples/word-count/WordCount.java
```

Run `./harness/checks/30-examples` to test both programs against the same
five cases. The [test runner](harness/checks/30-examples) compiles Java in
a temporary directory. It checks empty input, whitespace, a sentence,
mixed separators and Unicode text.

To see a test fail, temporarily change Python's `len(text.split())` to
`len(text.split(" "))` and rerun the examples. The empty input now counts
as one word. Undo that edit and run `./harness/check` to verify the fix.

Pre-commit checks style. The full harness also runs the examples at startup
and before push. To start with no sample code, remove `examples/word-count/`
and `harness/checks/30-examples` together.

## How the pieces work together

Each agent has its own tool settings. Both follow the same project rules
and use the same skills. The Git hooks also check changes made by hand.

```mermaid
flowchart TD
    C[".codex/config.toml"] -->|configures| X["Codex"]
    A[".claude/settings.json"] -->|configures| Y["Claude Code"]
    R["AGENTS.md · PROJECT.md<br/>.agents/skills/"] -.->|guides| X
    R -.->|shared rules and skills| Y
    X --> W["Working tree"]
    Y --> W
    W -->|git commit| H["Pre-commit<br/>Staged changes"]
    W -->|git push| P["Pre-push"]
    S["./harness/start"] --> F["./harness/check<br/>Full working tree"]
    P --> F
    H --> I["Private filenames<br/>and staged whitespace"]
    H -->|staged files| T["20-style"]
    F -->|tracked and unignored files| T
    F --> E["30-examples<br/>Python and Java CLI tests"]
    F --> V["Settings, skills, private filenames<br/>and Git whitespace checks"]
    T --> B["Python · Ruff<br/>ruff.toml"]
    T --> J["Java · Checkstyle<br/>checkstyle.xml"]
    classDef agent fill:#e0edff,stroke:#3874b5,color:#12355a
    classDef checks fill:#daf5e9,stroke:#278262,color:#103d30
    class X,Y agent
    class H,F,T checks
```

A failed check stops the corresponding Git operation. Fix the issue and
retry. For a commit, stage the fix first. Pre-push checks the current
checkout, which can differ from the commits being pushed.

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
Add application tests alongside the example checks.

## Add your first project check

Create an executable file such as `harness/checks/40-test` with a shebang
and your test command. Run `chmod +x harness/checks/40-test`. The runner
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
