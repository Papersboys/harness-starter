---
layout: default
title: First run
order: 1
---
# Run your first check

This starter includes a word counter and a number summary in both Python
and Java, plus an HTML and JavaScript number summary. The scripts that set up the tools and verify each change form
the **harness**.

## 1. Check your terminal

Use a POSIX shell with Git, Python 3.11 or later, a Java Development Kit
(JDK) 17 or later, Node 26 with npm, uv, curl and shasum. Run these commands before setup.

```sh
git --version
python3 --version
java -version
javac -version
uv --version
node --version
npm --version
command -v curl
command -v shasum
command -v tar
```

The JDK includes the compiler, javac. The setup script uses
[uv](https://docs.astral.sh/uv/) to install Ruff into the checkout.

## 2. Set up one clone

```sh
git clone https://github.com/Papersboys/harness-starter.git
cd harness-starter
./harness/setup
```

If you already cloned the project, run only the last command from its root.
First setup needs internet access to download the style tools and Gitleaks. It checks
the checkout and enables local Git hooks unless you already have custom ones.

Look for passing word-count and number-summary cases in both languages and
`All checks passed.` If a command fails, see [Troubleshooting](troubleshooting.html).

## 3. Run the programs

```sh
printf 'hello from the harness\n' | python3 examples/word-count/word_count.py
printf 'hello from the harness\n' | java examples/word-count/WordCount.java
```

Both commands print `4`. Try an empty input with
`printf '' | python3 examples/word-count/word_count.py`. Expect `0`.

## 4. Review error handling with skills

```sh
printf '4, -2, 7, 4\n' | python3 examples/number-summary/number_summary.py
printf '4, -2, 7, 4\n' | java examples/number-summary/NumberSummary.java
```

Expect `count=4 sum=13 min=-2 max=7`. Replace the input with `4,7,` and
both programs should report an invalid third field and exit with status 2.

Try these agent prompts in Codex, or use a slash instead of the dollar sign
in Claude Code.

- `$python-conventions Find where number_summary.py handles an empty field.`
- `$java-conventions Explain how NumberSummary.java preserves the last empty field.`
- `$verify-changes Locate the shared regression test and check what it asserts.`

## 5. Try the browser version

Open `examples/number-summary/web/index.html` locally. Try the same numbers,
then an empty field. Confirm that an error clears the results and Restore
example returns the sum to 13. Run `npm test` from the repo root to exercise
the page with the same input cases as Python and Java.

## 6. Start your own project

Run `./harness/start` at the beginning of a session and `./harness/check`
after changes. Write the first user story and acceptance criteria in
`PROJECT.md`. Keep or remove the example code and its test runner together.

Next, [try a failing check](checks.html) or [choose an agent mode](agent-access.html).
