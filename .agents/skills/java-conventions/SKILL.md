---
name: java-conventions
description: Apply this repository's Java 17 conventions when writing or reviewing Java source and tests, fixing Checkstyle findings, or verifying Java CLI behavior.
---

Read AGENTS.md and present the design before edits. Resolve the following paths
from the repository root. Check checkstyle.xml and .editorconfig for current rules.

- Target Java 17 for the examples, even on a newer JDK. Use four spaces,
  a 100-column target and one statement per line. Use UpperCamelCase for
  types, lowerCamelCase for methods and fields, and UPPER_CASE for constants.
- Import specific types. Remove redundant and unused imports. Use braces for
  control flow, put opening braces on the declaration or condition line and
  leave spaces around operators and after commas.
- Follow examples/word-count/WordCount.java for CLI work. Keep input decoding
  and output in main, use StandardCharsets.UTF_8 for text input and move
  computation into a separately testable method. Keep compiled files out of
  the source tree.

When permitted, run ./harness/checks/20-style from the root. Correct the
reported source lines and rerun the check. Checkstyle checks source conventions
only. For the word counter, add relevant cases to harness/checks/30-examples
and run it to compile with javac --release 17 and test both CLIs.

For other Java code, run its own build and tests. The example runner compiles
only WordCount.java. Run ./harness/check and report any untested behavior.
