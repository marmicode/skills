---
name: charted-green
description: Progressively activates todo tests one at a time (all of them by default, or just the next one with the single-test option), updates implementation code until each passes (verified via Wallaby), checks off matching design doc progress, then moves to the next—following the design doc as the single source of truth.
---

# Context

- designDocPath: $ARGUMENTS[0]
- testFilePath: $ARGUMENTS[1]
- singleTest: true if the invocation asks for "single test" / "just a single test" / `--single-test`, otherwise false

# Goal

Using the design doc at `${designDocPath}` as the single source of truth, progressively activate the tests in `${testFilePath}`.

# Steps

1. Categorize each test in `${testFilePath}` as:

- Implemented tests: tests that contain actual test code (not just empty or comments)
- Empty tests: tests that are empty or only contain comments - TOTALLY IGNORE THESE

2. For each implemented test, convert `it.todo(...)` into `it(...)`, but do it strictly one test at a time, then update the implementation just enough for that specific test to turn green — NOTHING MORE.

DO NOT IMPLEMENT ANYTHING THAT IS NOT DIRECTLY RELATED TO THE CURRENT TEST.

3. After the current test passes, update progress in `${designDocPath}` (see [Design Doc Progress](#design-doc-progress) below).

4. STOP when these tests are green.

- **Default (`singleTest` false)**: repeat steps 2–3 for every implemented test, one by one, until they are all green.
- **Single test (`singleTest` true)**: activate and make green **only the next** implemented test, then STOP.

5. Remove the wiprecation (@deprecated 🚧 work in progress) jsdoc from the implemented item if it is done and safe to use.

# Design Doc Progress

After each test turns green, update `${designDocPath}` to reflect completed work.

Flip `🚧` to `✅` and `- [ ]` to `- [x]`. Do not edit any other text, headings, diagrams, or structure in the design doc.

Check off items in these sections only:

1. **Waypoint's Testing Strategy** — the `#### 🚧 {test_title}` heading that matches the test you just activated.
2. **Waypoint's Tasks** — every `- [ ] ...task description...` item whose work is now done and verified by the passing test.
3. **Waypoint Plan** — the `## 🚧 Waypoint #N — {waypoint_title}` entry when all of the waypoint's Tasks and Testing Strategy items are checked off.

If you are unsure whether a waypoint's Tasks item is done, leave it unchecked.

# Rules

DO NOT IMPLEMENT EMPTY TESTS.

NEVER implement tests.

ONLY EDIT TESTS as a last resort after you have tried everything else.

**Design doc edits are only checkbox-based or `🚧` to `✅` replacements.** Never reword, reorder, add, or remove content in `${designDocPath}`.

Run tests after each change. Only once the current test passes should you advance to the next one.

Use the Wallaby Skill if available to run tests, otherwise run tests using the recommended approach for the project.
