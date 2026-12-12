# Harness starter

[Documentation](https://papersboys.github.io/harness-starter/) · [First run](docs/index.md) · [Quality checks](docs/checks.md) · [Agent access](docs/agent-access.md) · [Troubleshooting](docs/troubleshooting.md)

A **harness** is the set of scripts that prepares a project and checks changes
the same way every time. Try counting words or summarizing numbers in Python
and Java, or open the [browser demo](examples/number-summary/web/index.html)
locally. The number summary shares test cases across all three languages.
You can run everything from a terminal without an AI account.

## What's included

| Component | What it does here |
| --- | --- |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | Checks file contents for likely credentials. The harness reports the location and rule without printing the match. |
| [Ruff](https://docs.astral.sh/ruff/) | A Python linter and formatter. The linter flags likely mistakes such as unused imports. The formatter makes spacing and layout consistent. The harness reports differences without editing files. |
| [Checkstyle](https://checkstyle.org/) | A Java style checker. It reports rule violations such as wildcard imports or missing braces. Edit the code to resolve them. |
| [ESLint](eslint.config.mjs) | Checks JavaScript for coding mistakes, dynamic code execution and unsafe HTML insertion patterns. |
| [HTML-Validate](.htmlvalidate.json) | Checks standalone markup for issues such as duplicate IDs and missing form labels. |
| [jsdom](harness/web.test.mjs) | Simulates the page in Node so tests can exercise the form without installing a browser. |
| [EditorConfig](.editorconfig) | Gives compatible editors shared defaults for indentation, line endings and final newlines. |
| [Git](https://git-scm.com/) | Records versions of files. The working tree is your checkout. The index holds the changes staged for the next commit. |
| [Git hooks](.githooks/) | Local scripts that Git runs before committing or pushing. A failed hook stops that operation. |
| [Git ignore rules](.gitignore) | Keep local tools, credentials and editor files out of normal staging. They do not restrict file access. |
| [Project brief](PROJECT.md) | Records who the project serves, its first milestone and how to judge success. |
| [Agent instructions](AGENTS.md) | Tell Codex and Claude Code to present a design before edits, preserve existing work and verify results. |
| [Skills](.agents/skills/) | Reusable instructions for starting a project, inspecting a checkout, applying language conventions or verifying changes. Each skill lives in a SKILL.md file. |
| [Agent launcher](harness/agent) | Starts optional coding assistants with narrower permissions. A sandbox limits what a command can access. MCP is the Model Context Protocol used to connect agents to external tools. |
| [GitHub Pages](docs/) | Publishes the Markdown guides in this repository as a website. The [publishing guide](docs/maintaining.md) explains updates. |

## Quick start

Use a POSIX shell such as sh or zsh on a filesystem that supports symbolic
links. A symbolic link lets both agents share one skills directory.

| Prerequisite | Why you need it |
| --- | --- |
| Node.js 24.15+ on the 24.x line or Node.js 26+ with npm | Installs pinned development tools and runs web tests. See [package.json](package.json) for all supported versions. |
| Git | Clones the repo, finds changed files and runs hooks |
| Python 3.11+ as `python3` | Runs the checks and Python example |
| Java Development Kit (JDK) 17+ | `javac` compiles the Java example and `java` runs it and Checkstyle |
| [uv](https://docs.astral.sh/uv/) | Installs the pinned Ruff package locally without changing your project dependencies |
| curl, shasum and tar | Download and verify Checkstyle and Gitleaks, then extract the scanner for macOS or Linux on x64 or ARM64 |

For a new checkout, run these commands. Skip them if you already have a clone.

```sh
git clone https://github.com/Papersboys/harness-starter.git
cd harness-starter
```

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

### Count words

Run the [Python](examples/word-count/word_count.py) and
[Java](examples/word-count/WordCount.java) word counters from the repo root.
Each reads UTF-8 text from standard input and prints the number of words
separated by whitespace. Both commands below print `4`.

```sh
printf 'hello from the harness\n' | python3 examples/word-count/word_count.py
printf 'hello from the harness\n' | java examples/word-count/WordCount.java
```

### Summarize numbers

The [Python](examples/number-summary/number_summary.py) and
[Java](examples/number-summary/NumberSummary.java) examples accept a
comma-separated list of signed 32-bit integers. Use one to ten ASCII digits
per field, an optional sign and optional ASCII whitespace around each field.

```sh
printf '4, -2, 7, 4\n' | python3 examples/number-summary/number_summary.py
printf '4, -2, 7, 4\n' | java examples/number-summary/NumberSummary.java
```

Both print `count=4 sum=13 min=-2 max=7`. Try `4,oops,7` instead.
Both leave standard output empty, print `invalid integer at field 2` to
standard error and exit with status 2.

### Run the browser demo

Open [index.html](examples/number-summary/web/index.html) from the local
checkout in a browser. It needs no web server or npm installation.
On macOS, run `open examples/number-summary/web/index.html`.

Press Calculate with `4, -2, 7, 4` to see a sum of 13. Try `4,7,` to see
the error for field 3, then press Restore example. The form limits input to
4,096 characters. [JavaScript](examples/number-summary/web/summary.js) updates
text nodes, and [CSS](examples/number-summary/web/style.css) controls layout.

### Use skills to review the examples

Send these prompts in Codex. In Claude Code, replace each leading dollar
sign with a slash. The prompts work without editing files.

- `$python-conventions Review number_summary.py. Trace the input validation to the shared tests and check which Ruff rules apply.`
- `$java-conventions Review NumberSummary.java. Explain why split uses -1 and find the test that would fail without it.`
- `$javascript-conventions Trace how invalid numbers are rejected and rendered without inserting HTML.`
- `$html-conventions Check the labels, keyboard focus and resource policy of the number summary form.`
- `$verify-changes Compare both number summaries against the shared cases. Identify any untested inputs.`

For an editing exercise in a writable checkout, ask both language skills to
add a range field (maximum minus minimum) and update the shared tests.
The scoped Codex launcher only permits edits to the word counter.

### Run the shared tests

Run `./harness/checks/30-examples`. The [test runner](harness/checks/30-examples)
compiles Java in a temporary directory and checks the output, errors and
exit codes of both implementations against the same cases.

To see a test fail, temporarily change Python's `len(text.split())` to
`len(text.split(" "))` and rerun the examples. The empty input now counts
as one word. Undo that edit and run `./harness/check` to verify the fix.

Pre-commit checks style. The full harness also runs the examples at startup
and before push. To start with no sample code, remove both sample directories under `examples/`
and both `harness/checks/30-examples` and `harness/checks/35-web`. Also
remove those two entries from `CHECKS` in `harness/check`, remove the
sample-specific `harness/web.test.mjs` and update the npm test script.

## Start a scoped agent session

Run one of these optional commands from the repository root. They require
the corresponding CLI and affect only sessions started by [harness/agent](harness/agent).

| Command | Scope |
| --- | --- |
| `./harness/agent verify` | Exercise the Codex sandbox against temporary dummy files without starting a chat. |
| `./harness/agent codex` | Run the probe first, then launch Codex for edits under `examples/word-count/`. |
| `./harness/agent claude` | Launch Claude Code for review with Read, Glob and Grep built-ins and MCP tools disabled. |

The [Codex permission profile](https://developers.openai.com/codex/permissions)
requests read access to the checkout, with writes limited to the example
directory. It denies access to .git, .local, .env files and secrets directories,
disables sandbox networking and turns off approval escalation. The probe
checks representative reads and writes. An unexpected result stops launch.

The [Claude CLI options](https://code.claude.com/docs/en/cli-reference)
limit tools. They do not confine reads to the example directory.
Neither launcher isolates the agent process itself. Check active permissions,
MCP servers, plugins and hooks before working with private data. Keep
untrusted code in an isolated environment.

In a scoped session, skip startup or verification steps that require broader
access. Review the diff outside that session before running
`./harness/check` in a trusted environment. See
[access controls](#limit-what-agents-can-read-change-and-run) for details.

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
    H -->|index| G["00-boundaries · Gitleaks and links"]
    F -->|index and working tree| G
    H --> I["Private filenames<br/>and staged whitespace"]
    H -->|staged files| T["20-style"]
    F -->|tracked and unignored files| T
    F --> E["30-examples<br/>Python and Java CLI tests"]
    T --> L["ESLint · HTML-Validate · DOM rules"]
    F --> D["35-web · Browser behavior tests"]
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

## How the harness runs

| Entry point | Responsibility |
| --- | --- |
| [setup](harness/setup) | Installs tools, runs startup checks and configures hooks if no custom hooks are active |
| [install-style](harness/install-style) | Installs Gitleaks, Ruff and Checkstyle in `.local/` and runs npm ci to rebuild `node_modules/` from the lockfile |
| [start](harness/start) | Prints the checkout path, branch and local changes, then calls the check runner |
| [check](harness/check) | Verifies registered checks, runs them in the declared order and stops on failure |
| [00-boundaries](harness/checks/00-boundaries) | Validates symbolic links and scans isolated file snapshots for credentials |
| [00-settings.py](harness/checks/00-settings.py) | Parses the agent settings and checks required files, skill names, descriptions and the shared link |
| [05-private-files](harness/checks/05-private-files) | Looks for common private filenames in the Git index |
| [10-git](harness/checks/10-git) | Asks Git to check both staged and unstaged differences for whitespace errors |
| [20-style](harness/checks/20-style) | Checks text and configuration syntax, runs Ruff, Checkstyle and web validation |
| [30-examples](harness/checks/30-examples) | Compiles Java and checks each Python and Java pair against shared cases |
| [35-web](harness/checks/35-web) | Runs the shared number cases and browser interaction tests with Node and jsdom |

The `CHECKS` list in the runner sets execution order. The checks run offline after setup.
See [the walkthrough](docs/checks.md) for failure examples and fixes.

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

## JavaScript and HTML guardrails

After upgrading an existing checkout, rerun `./harness/setup`. It uses
`npm ci --ignore-scripts` to install [locked dependencies](package-lock.json)
without running package lifecycle scripts. The regular checks then work offline.

- `./harness/checks/20-style` checks JavaScript and standalone HTML. The
  [web checker](harness/lint-web.mjs) rejects inline event handlers and inline
  scripts and checks the demo's Content Security Policy (CSP), which tells
  the browser which resources it can load. Jekyll layouts are excluded.
- `./harness/checks/20-style --staged` checks the source staged for commit.
  These rules catch specific patterns. Review untrusted code before running it.
- `npm test` checks the [shared inputs](examples/number-summary/cases.json),
  error messages, input limit and reset behavior. Open the page in a real
  browser to verify layout and CSP enforcement.

## Repository guardrails

Run `./harness/install-gitleaks` once if your checkout already has the other
tools. Setup installs it automatically. The [installer](harness/install-gitleaks)
checks the archive's SHA-256 digest before extraction.

| Command | What it checks |
| --- | --- |
| `./harness/check --pre-commit` | Required check files, staged paths and executable bits, indexed credentials, links, private names, staged style and whitespace |
| `./harness/checks/00-boundaries --staged` | Gitleaks and symbolic links in the full Git index, including unchanged files |
| `./harness/checks/00-boundaries` | The index and a separate snapshot of tracked and non-ignored untracked files |
| `python3 harness/test_guardrails.py` | Regression tests in disposable repositories with synthetic credentials and unsafe links |

The runner rejects missing, non-executable, symlinked and unregistered check
files before executing checks. A valid repository symlink uses a relative
path and resolves to an existing file or directory inside its snapshot.
Absolute, escaping, dangling and circular links fail the check.

The scanner uses Gitleaks' default rules. Inline allow comments are disabled.
Snapshots are temporary on-disk copies. Ignored untracked files, submodule
contents and Git history are outside the scan. A clean scan can miss secrets.
Local checks can be changed or bypassed. Review changes to the runner,
checks and hooks before running them. See [troubleshooting](docs/troubleshooting.md).

## Add your first project check

Create an executable file such as `harness/checks/40-test` with a shebang
and your test command. Run `chmod +x harness/checks/40-test`. Review the
script and add `"40-test"` to `CHECKS` in [harness/check](harness/check).
Stage the script and runner together. The runner executes from the repository root and stops on
the first failure. Keep helper files outside that directory.

## Agent setup

Codex and Claude Code are optional coding assistants that can inspect files,
suggest edits and run tools. Open the repository root in your agent. Codex reads AGENTS.md and Claude Code
imports it from CLAUDE.md. Edit skills only in `.agents/skills/`.
`.claude/skills` is a symlink to that directory.

| Purpose | Codex | Claude Code |
| --- | --- | --- |
| Start a project | `$start-project` | `/start-project` |
| Inspect the checkout | `$repo-start` | `/repo-start` |
| [Python conventions](.agents/skills/python-conventions/SKILL.md) | `$python-conventions` | `/python-conventions` |
| [Java conventions](.agents/skills/java-conventions/SKILL.md) | `$java-conventions` | `/java-conventions` |
| [JavaScript conventions](.agents/skills/javascript-conventions/SKILL.md) | `$javascript-conventions` | `/javascript-conventions` |
| [HTML conventions](.agents/skills/html-conventions/SKILL.md) | `$html-conventions` | `/html-conventions` |
| Review test coverage for a change | `$verify-changes` | `/verify-changes` |

## Limit what agents can read, change, and run

**For an examples-only task, give the agent a disposable copy containing
only the examples it needs.** Keep credentials, production data and unrelated
projects out of that environment. A separate folder alone gives no protection
if the process can still read the rest of your machine.

Use [AGENTS.md](AGENTS.md) to describe the intended scope, for example
“Edit only `examples/word-count/`. Leave the harness and settings unchanged.”
Enforce that scope with filesystem permissions or a sandbox. Git ignores and
hooks cannot prevent an agent from reading or changing files.

### Codex

The [project config](.codex/config.toml) requests workspace writes with
on-request approvals. It disables sandbox network access, built-in web
search, apps and image generation. **Ordinary workspace files can still be
edited**, including the example code and harness.

For a review where the agent should make no local changes, start a new
CLI session from the repository root.

```sh
codex --sandbox read-only --ask-for-approval never
```

This prevents sandboxed writes and approval escalation. Commands can still
read accessible files. To disable the shell tool, uncomment `shell_tool = false`
in the project config. For each MCP server you keep, set `enabled_tools`
to the specific tool names you need. The config includes a commented example.
Check the active mode with `/permissions`.
See [Codex sandbox and approval settings](https://developers.openai.com/codex/agent-approvals-security/).

### Claude Code

The [project settings](.claude/settings.json) ask before Bash commands and
deny WebFetch and WebSearch. They currently have no path-specific deny rules.
To protect a root-level `.env` and `secrets/` and keep the harness readable
but protected from file edits, use this optional `permissions.deny` list.
Keep the existing `ask` and `defaultMode` fields.

```json
{
  "deny": [
    "WebFetch", "WebSearch",
    "Read(./.env)", "Edit(./.env)",
    "Read(./secrets/**)", "Edit(./secrets/**)",
    "Edit(./harness/**)", "Edit(./.githooks/**)"
  ]
}
```

These rules cover built-in file tools. Shell programs can still access
files the operating system permits. Review `/permissions` before approving
commands. See [Claude Code permission rules](https://code.claude.com/docs/en/permissions).

### Verify the boundary

1. Start a fresh session in a disposable checkout. Check the effective
   permissions and disable unnecessary MCP servers, plugins and credentials.
   External tools can act independently of the local filesystem sandbox.
2. Use harmless fixtures. For Codex read-only mode, try creating a scratch
   file. For the Claude rules above, try reading a dummy `secrets/probe.txt`
   and editing a dummy `harness/probe.txt` with the built-in file tools.
3. Confirm the tool reports a denial and inspect the files yourself. A
   voluntary refusal proves nothing about enforcement. If access succeeds,
   stop and correct the permissions before adding sensitive material.

For stricter isolation, run the agent in a container or separate account
with only the approved paths writable. Keep enforcement settings outside
the agent's write access. Review the diff before running modified scripts
or Git hooks on your host.

## Git hooks

The pre-commit hook runs `./harness/check --pre-commit`, including the
credential and link checks. The pre-push hook runs
`./harness/check` on the current working tree, which can differ from pushed
commits. For CI, run `./harness/install-style` then `./harness/check` on a clean checkout. To disable the hooks
installed by setup, run `git config --local --unset core.hooksPath`.
