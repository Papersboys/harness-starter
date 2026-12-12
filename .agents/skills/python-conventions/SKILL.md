---
name: python-conventions
description: Apply this repository's Python 3.11 conventions when writing or reviewing Python code, tests, or executable harness scripts, including Ruff lint and formatting fixes.
---

Read AGENTS.md and present the design before edits. Resolve the following paths
from the repository root. Check ruff.toml and .editorconfig for current rules.

- Keep the code compatible with Python 3.11. Use four spaces and target 100
  columns. Use snake_case for functions and variables, PascalCase for classes
  and UPPER_CASE for constants. Annotate inputs and return values on public
  functions using built-in generics and union syntax where appropriate.
- Follow examples/word-count/word_count.py for CLI work. Keep computation in
  testable functions, handle UTF-8 input at the boundary and guard the entry
  point so imports do not execute the CLI.
- Keep imports sorted and remove unused names. For executable Python checks
  without a .py extension, use the existing #!/usr/bin/env python3 shebang
  so the harness recognizes them. Report failures with a nonzero exit code.

When permitted, run the pinned tools against the relevant paths. For example:

```sh
.local/ruff/bin/ruff check examples/word-count/word_count.py
.local/ruff/bin/ruff format --check examples/word-count/word_count.py
```

For requested fixes, format only the affected files and review the diff.
For behavior changes, add a focused test. The two word counters share cases
in harness/checks/30-examples. Run ./harness/check and report skipped checks.
