---
layout: default
title: First run
order: 1
---
# Run your first check

This starter gives you a small Python program, a Java program and a shared
test runner. Both programs read text and print a word count. The scripts that
set up the tools and verify each change form the **harness**.

## 1. Check your terminal

Use a POSIX shell with Git, Python 3.11 or later, a Java Development Kit
(JDK) 17 or later, uv, curl and shasum. Run these commands before setup.

```sh
git --version
python3 --version
java -version
javac -version
uv --version
command -v curl
command -v shasum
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
First setup needs internet access to download the style tools. It checks
the checkout and enables local Git hooks unless you already have custom ones.

Look for five passing Python cases, five passing Java cases and
`All checks passed.` If a command fails, see [Troubleshooting](troubleshooting.html).

## 3. Run the programs

```sh
printf 'hello from the harness\n' | python3 examples/word-count/word_count.py
printf 'hello from the harness\n' | java examples/word-count/WordCount.java
```

Both commands print `4`. Try an empty input with
`printf '' | python3 examples/word-count/word_count.py`. Expect `0`.

## 4. Start your own project

Run `./harness/start` at the beginning of a session and `./harness/check`
after changes. Write the first user story and acceptance criteria in
`PROJECT.md`. Keep or remove the example code and its test runner together.

Next, [try a failing check](checks.html) or [choose an agent mode](agent-access.html).
