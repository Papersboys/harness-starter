---
name: verify-changes
description: Validate a local change before handoff and identify gaps between the diff and the checks that ran.
---

Inspect `git status --short`, `git diff`, and `git diff --cached`. Include
relevant untracked files in the review. Separate unrelated edits from the
requested change.

Run `./harness/check` and map each changed behavior to a check or a focused
manual test. If only the starter checks ran, explicitly identify untested
application behavior. For changes to the runner, exercise a failing check in
a disposable copy and verify its exit status reaches the caller.
