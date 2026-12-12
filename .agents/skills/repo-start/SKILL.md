---
name: repo-start
description: Inspect a new checkout or diagnose startup failures before beginning work in this repository.
---

Run `./harness/start` at the Git root. If Python is missing or too old,
check `python3 --version` against README.md. If a check fails, reproduce it
with the named script in harness/checks before proposing a fix.

Summarize the branch, pre-existing changes, and baseline result. For a
first feature, identify which project checks already exist and where the
first behavioral test belongs. Leave the checkout unchanged during inspection.
