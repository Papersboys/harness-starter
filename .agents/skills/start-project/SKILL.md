---
name: start-project
description: Turn a concrete project idea into the first working feature in this blank starter, or draft its brief when only planning is requested.
---

Read PROJECT.md and run ./harness/start. Preserve existing decisions. Extract
the intended user, one observable outcome, constraints and exclusions from
the request. If the product goal is absent, ask for it before selecting a stack.

For planning, fill the brief with known facts and label assumptions. For
implementation, choose a minimal compatible stack, record the rationale,
and build one end-to-end path with a success test and a failure case.
Add a numbered executable to harness/checks that runs the tests from the
root. Document setup, run and test commands in README.md, including any
installation step needed before the offline checks can run.

Run ./harness/check and exercise the documented path. Report what remains
outside this milestone.
