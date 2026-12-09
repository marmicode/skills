---
name: charted-autopilot
description: Runs the full Charted Coding cycle (scaffold → commit → red → commit → green → commit → finalize) autonomously for a given waypoint or all waypoints (--all) of a design doc using single-intent commits. Use when the user wants to implement a waypoint or an entire design doc end-to-end on autopilot, or invokes charted-autopilot.
---

# Context

- `designDocPath`: `$ARGUMENTS[0]` (locate in the workspace's design docs folder or ask if omitted)
- `waypointNumber`: optional waypoint number (e.g. `2` or `#2`)
- `all`: `true` if `--all` (or "all waypoints") is provided, otherwise `false`

# Goal

Autonomously execute the complete Charted Coding cycle for the selected waypoint(s) in `${designDocPath}`, committing each phase as a **single-intent commit**:

```
scaffold → commit → red → commit → green → commit → finalize (single-intent commits)
```

# Steps

## 1. Resolve target waypoint(s)

Read `# Waypoint Plan` in `${designDocPath}` and list all waypoints (`## 🚧 Waypoint #N — ...` and `## ✅ Waypoint #N — ...`).

- **If `waypointNumber` is provided**: target that single waypoint. If it is already `✅`, inform the user and stop.
- **If `--all` is provided**: target every pending (`🚧`) waypoint in dependency/plan order, running the full cycle sequentially one waypoint at a time.
- **If neither `waypointNumber` nor `--all` is provided**: present only the pending (`🚧`) waypoints and **ask the user to choose** a specific pending waypoint or all remaining waypoints (use `AskUserQuestion` if available) before making any edits. If no pending waypoints remain, inform the user and stop.

## 2. Pre-flight check

Run `git status`. If there are unrelated uncommitted changes in the working tree that could mix into commits, pause and ask the user how to proceed before starting.

## 3. Run the waypoint cycle

For each target waypoint `N`, run the four phases in order. Check whether a phase is already complete before running it so the cycle can safely resume mid-waypoint; skip committing if a phase produced no changes.

### 3.1. Scaffold → Commit

- Check if scaffolding for Waypoint `#N` is already done (expected WIP source stubs and test files with `it.todo(...)` design-doc step comments exist).
- If not done: read and follow the `charted-scaffold` skill with `${designDocPath}` and `${waypointNumber}`.
- Commit only the scaffolding changes as a single-intent commit.

### 3.2. Red → Commit

- Find all test files containing not-yet-implemented `it.todo(...)` stubs for Waypoint `#N`'s `#### 🚧` scenarios.
- If any exist: read and follow the `charted-red` skill with `${designDocPath}` and each relevant `${testFilePath}` (default bulk mode — all pending tests of the waypoint).
- Commit only the newly written (still `it.todo`) tests as a single-intent commit.

### 3.3. Green → Commit

- Find all test files containing implemented `it.todo(...)` tests for Waypoint `#N`.
- If any exist: read and follow the `charted-green` skill with `${designDocPath}` and each relevant `${testFilePath}` (default bulk mode — activating tests one at a time until green, removing `@deprecated 🚧 work in progress` when safe, and checking off design-doc progress).
- Commit the activated passing tests, minimal implementation, and design-doc progress as a single-intent commit.

### 3.4. Finalize → Single-Intent Commits

- Inspect Waypoint `#N`'s `### Tasks`, `### Testing Strategy`, and any remaining `@deprecated 🚧 work in progress` markers belonging to this waypoint.
- Complete any remaining unchecked `- [ ]` tasks (e.g., wiring, provider registration, exports, cleanup, docs, or non-test tasks).
- Run the relevant tests (via Wallaby if available, otherwise the project's test runner) to verify everything is green.
- Update `${designDocPath}` checkboxes (`- [ ]` → `- [x]`) and flip `## 🚧 Waypoint #N` → `## ✅ Waypoint #N` once all tasks and tests in the waypoint are done (only checkbox and `🚧` → `✅` edits — never reword or restructure the design doc).
- Commit remaining work as **single-intent commits** — one focused commit per distinct intent.

## 4. Report summary

After the target waypoint (or all waypoints in `--all` mode) completes, report:
- Waypoint(s) completed
- Commits created (hash + subject)
- Test verification status

# Single-Intent Commits

Follow the Single-Intent Commits practice from [chartedcoding.dev](https://chartedcoding.dev):

- **One intent per commit**: Keep scaffolding (structure & names), red tests (behavior expectations), green implementation (tactics), and each remaining finalization task in separate commits.
- **Separate signal from noise**: Isolate housekeeping (renames, file moves, formatting, boilerplate) from behavioral changes so reviewers stay in one reading mode at a time and any step stays cheap to rewind.
- **Stage precisely**: Stage only the files/hunks belonging to the current intent; never bundle unrelated changes into a catch-all commit.
- **Follow commit conventions**: Use the `commit` skill if available, otherwise match the repository's commit message convention.

# Rules & Stop Conditions

- **Delegate to downstream skills**: Read and follow `charted-scaffold`, `charted-red`, and `charted-green` completely rather than improvising or merging phases together.
- **Pull the andon cord**: Stop and ask the user instead of guessing or looping if:
  - A test cannot pass without contradicting the design doc or altering the test's intent.
  - The design doc has an ambiguity or missing decision that blocks progress.
  - Tests outside the current waypoint fail unexpectedly.
- **Keep git history safe**: Never amend pre-existing commits, never skip hooks, and never push to a remote unless explicitly asked.
