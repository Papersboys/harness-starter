---
layout: default
title: Quality checks
order: 2
---
# Read a check failure

The harness runs small programs in filename order. When a check exits with
a nonzero status, the runner stops. Look at the last `Running` line to see
which check to run again.

## What is Ruff?

[Ruff](https://docs.astral.sh/ruff/) checks Python in two ways. A **linter**
looks for suspicious code, such as an import you never use. A **formatter**
makes layout consistent. Either can find a problem while the program still
produces the correct answer.

Try these commands from the repo root after setup. They use standard input
and leave your files alone.

```sh
printf 'import os\n' | .local/ruff/bin/ruff check -
printf 'total=1+2\n' | .local/ruff/bin/ruff format -
```

The first command intentionally fails with `F401` because nothing uses
`os`. Delete the unused import to fix it. The second prints `total = 1 + 2`.
The project selects rules and a 100-column target in `ruff.toml`.

## What is Checkstyle?

[Checkstyle](https://checkstyle.org/) examines Java source against rules
in `checkstyle.xml`. For example, `AvoidStarImport` flags
`import java.util.*;`. Import only the classes you need. Use
`./harness/checks/20-style` to recheck your changes.

The Java compiler checks whether the example builds. The tests determine
whether it returns the expected results. These steps catch different errors.

## Follow a change through Git

1. Run `./harness/check` to include both style and behavior checks.
2. Stage the intended files. Inspect `git diff --cached` to see the next commit.
3. Run `./harness/checks/20-style --staged` to check the staged source.
   If you fixed a file after staging, stage the fix too.
4. The pre-commit hook checks staged whitespace, private filenames and style.
   The pre-push hook runs the full harness against the current checkout.

## Add a check

Create `harness/checks/40-test` with a shell interpreter line, `set -eu`
and your test command. Make it executable with
`chmod +x harness/checks/40-test`. Run it directly, then run the full harness.
Keep helper files outside the checks directory because the runner executes
every regular file there.
