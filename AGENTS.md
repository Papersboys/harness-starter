# Project rules

## Start

- In a scoped session, stay within the active permissions. Skip commands
  requiring unavailable tools or protected paths and report skipped checks.
  Never expand access to complete the steps below.

- Read PROJECT.md for the goal, constraints and acceptance criteria. An empty
  brief leaves those decisions open. Use the user's current request to guide work.
- Run `./harness/start` for baseline checks. Inspect relevant code and existing
  changes before editing. Preserve work owned by others, including staged edits.
- For a new project, use the start-project skill. For checkout issues use
  repo-start. For a handoff use verify-changes.
- For Python work, use python-conventions. For Java work, use java-conventions.
  For JavaScript use javascript-conventions and for HTML use html-conventions.
  Apply each relevant skill when a change spans languages.

## Present the design before editing

Before changing code, tests or configuration, inspect the relevant implementation
and share a short numbered list with the user. Include these points even for
small changes.

1. State the intended behavior and the existing design pattern you will follow.
   Point to a local example when available. If no pattern fits, explain the
   proposed approach and its tradeoffs.
2. List the affected files or components and what will change in each.
3. Name the checks that will demonstrate the change works.

Follow established patterns. If the design needs to change, explain why and
share the revised list before making the affected edits. Proceed after sharing
the design unless the user requests review first or an action requires approval.

## Design and implementation

- Describe the smallest observable outcome and how to verify it. Surface
  consequential ambiguity before choosing an irreversible direction.
- Keep application logic separate from I/O where practical. Follow the chosen
  stack's standard layout and formatter. Keep harness code independent of the app.
- Limit changes to the requested behavior. Preserve public interfaces and
  stored data unless a change is intended. Document migrations and rollback steps.
- Prefer existing dependencies. When adding packages, explain the need, use
  the project's package manager and commit its application lockfile.
- Validate external inputs at boundaries. Return actionable errors without
  exposing secrets. Keep credentials, personal data and machine paths out of
  tracked fixtures, logs and configuration. Use dummy values in .env.example.

## Verification

- Cover each new behavior with a focused test. For bugs, reproduce the failure
  first when practical. Include relevant errors and boundary cases.
- Keep default checks repeatable and offline. Isolate live integrations and
  document their prerequisites. Add stack-specific test, lint and build commands
  under harness/checks and register each reviewed script in harness/check.
- Run `./harness/check` and review the diff. Record skipped checks and why.
  A passing harness alone establishes no application behavior.
- Update README.md when setup, usage or verification changes. Update PROJECT.md
  when scope or architectural decisions change.

## Git and delivery

- Use focused commits with descriptive subjects. Stage only owned changes.
  Inspect the staged diff before committing. Keep unrelated cleanup separate.
- Get explicit authorization before publishing, pushing, deploying, rewriting
  shared history or deleting user data. Keep local hooks scoped to this repo.
- Report changes, test results and remaining risks. Distinguish local checks,
  CI and deployed behavior.
