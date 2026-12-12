# Working in this repository

Run `./harness/start` from the root for a checkout summary and baseline checks.
Identify existing edits before changing files and preserve unrelated work.

Keep reusable checks in `harness/checks/`. Add a focused, repeatable check
when introducing the first application behavior. Keep machine-specific files
in `.local/` and credentials out of version control.

Run `./harness/check` after edits. Report what ran, what failed, and any
behavior left untested. Distinguish local results from CI and deployment.
