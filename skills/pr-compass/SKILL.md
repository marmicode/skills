---
name: pr-compass
description: Analyzes every commit of a GitHub pull request and updates the PR description with Review Focus Highlights and a Commit Analysis table (linked GitHub commit diff, layers, change type, risk, rationale). Use whenever the user asks to analyze, classify, or document a PR's commits, add a commit analysis table or review focus highlights to a PR description, help reviewers navigate a PR, or invokes pr-compass.
---

# Context

- `pr`: `$ARGUMENTS[0]` (optional PR number, URL, or branch name; defaults to the current branch's open PR)
- `full`: `true` if `--full` (or an explicit request to re-analyze all commits) is provided, otherwise `false` (incremental by default when a table already exists)

# Goal

Turn a pull request's commit history into a clear review guide inside the PR description — **Review Focus Highlights** up top so reviewers spend energy where it matters most, followed by a **Commit Analysis** table classifying every commit by layer, change type, risk, and rationale with direct links to each commit diff on GitHub.

# Steps

## 1. Resolve the target PR

Fetch the PR metadata and existing description via GitHub CLI:

```sh
gh pr view [pr] --json number,url,baseRefName,headRefName,body,commits
```

- If no PR exists for the current branch (or `gh` is not authenticated), stop and report the error — never create a PR silently.
- Record `number`, `url` (`https://github.com/<owner>/<repo>/pull/<number>`), `body`, and the ordered list of `commits` (GitHub returns them oldest-first).

## 2. Diff against any existing Commit Analysis table

Inspect `body` for an existing `## Commit Analysis` table (inside `<!-- pr-compass:start -->` / `<!-- pr-compass:end -->` or standalone):

- **If a table already exists and `full` is `false` (default incremental mode)**:
  - Extract the commit SHA from each existing row's link (`<pr-url>/commits/<full-sha>`).
  - **Preserve existing rows as-is** for commits whose SHA is still in the PR — do not re-inspect their diffs.
  - **Drop stale rows** whose SHA is no longer in the PR (e.g. commits rewritten by rebase, amend, or squash).
  - **Queue only new commits** whose SHA is not yet in the table.
  - **Early exit**: if no commits were added, removed, or reordered, inform the user that the PR compass is already up to date and stop without editing the PR.
- **If no table exists yet (or `full` is `true`)**: queue every commit in the PR.

## 3. Inspect queued commits

Use a **whole-PR diff first, targeted per-commit fallback** strategy for full runs, and direct per-commit inspection for small incremental updates:

- **Full analysis (no existing table, `full` is `true`, or most commits queued)**:
  1. Read the full squashed PR diff once via `gh pr diff [pr]` to understand the actual end-state code, cross-file interactions, risk, and subtle `needle` / `complex` / `public-api` issues.
  2. Build a lightweight commit-to-files map in chronological (oldest-first) order without fetching per-commit patches:
     - When commits are present in local git: run `git log --reverse --stat --format="=== %H %s" <base>..<head>` (or `--name-only`).
     - When commits are not local (e.g. another branch/fork): use the `commits` list from `gh pr view` and only fetch individual commit metadata via `gh api repos/{owner}/{repo}/commits/<sha>` if needed.
  3. **Targeted per-commit fallback**: only run `git show <sha>` (or `gh api repos/{owner}/{repo}/commits/<sha>`) for specific commits when needed to resolve ambiguity:
     - Multiple non-trivial commits modify the same production file and SHA attribution for a finding (`needle`, `complex`, `public-api`, etc.) is unclear.
     - A commit labeled `refactor:` / `chore:` / `style:` touches production files in the commit map and may hide a `mixed-intent` behavioral change.
     - A branch-sync merge commit (e.g. merging `main` into the PR branch) needs conflict-resolution inspection so upstream commits are not attributed to the PR.
- **Incremental update (existing table, only a few new commits queued)**:
  - Inspect only the newly queued commits individually, oldest-first, via `git show <sha>` (when local) or `gh api repos/{owner}/{repo}/commits/<sha>` (when not local) so you avoid re-reading the entire PR diff for 1–2 new commits. For branch-sync merge commits, inspect only conflict resolutions or changes introduced relative to the PR branch.

## 4. Classify each queued commit

First, align on the layer vocabulary — reuse the layer names already present in any preserved table rows, and check the repository's folder naming conventions (e.g. `feature`, `ui`, `data-access`, `domain`, `util`, `api`) or Nx project tags (`project.json` / `package.json` `nx.tags` such as `type:*` or `layer:*`) so layer names match how the team already talks about the codebase.

Then apply the [Criteria](#criteria) below to determine each queued commit's **Layers**, **Change Type**, **Risk** (plus any applicable optional review flags), and a crisp one-sentence **Rationale** explaining *what* changed and *why* it carries that classification (do not just paraphrase the commit message). Keep layer names consistent across all rows of the table.

## 5. Build the PR compass section

Assemble the markdown block using the [Output Format](#output-format) below:

- Merge preserved rows and newly analyzed rows in chronological (oldest-first) order matching the PR's current `commits` list.
- Write or refresh `## Review Focus Highlights` directly above `## Commit Analysis` using the full combined table (no need to re-read preserved commits' diffs).
- Wrap the entire generated section in HTML markers (`<!-- pr-compass:start -->` and `<!-- pr-compass:end -->`) so future runs can update it cleanly without touching author-written PR context.

## 6. Update the PR description idempotently

Preserve everything the PR author wrote outside the markers:

- **Markers already exist in `body`**: replace only the content between `<!-- pr-compass:start -->` and `<!-- pr-compass:end -->` (inclusive).
- **Previous `## Review Focus Highlights` / `## Commit Analysis` exists without markers**: replace that section in place and wrap the updated output in the markers.
- **No previous section exists**: keep the existing `body` verbatim and append a blank line followed by the marked section (or set the marked section as the full body if `body` is empty).

Apply the update using `--body-file` (piped via stdin or a temporary file) rather than inline shell arguments so markdown tables, backticks, and quotes are never mangled:

```sh
gh pr edit <number> --body-file - <<'EOF'
<updated PR body>
EOF
```

## 7. Report summary

Reply concisely with:
- The PR URL updated
- Commits analyzed vs. reused (e.g. `2 new commits analyzed, 4 preserved, 1 stale removed`) and overall risk breakdown (e.g. `1 high, 2 medium, 3 low`)
- Any notable flags surfaced in Review Focus Highlights

# Criteria

| Criterion   | Values                                                                  | How to judge                                                                                                                                                                                                                                   |
| ----------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Layers      | Repo-specific (e.g. `ui`, `infra`, `core`, `test`, `docs`, `config`, `ci`) | One or more (comma-separated), based on files actually changed. These values are **examples, not a fixed list** — adapt to the repository's architecture by inferring layers from folder naming conventions (e.g. `feature`, `data-access`, `shell`, `util`, `api`, `domain`) or Nx project tags (e.g. `type:ui`, `type:feature`, `type:data-access` → `ui`, `feature`, `data-access`). When no explicit convention exists, fall back to common names such as `ui` (presentational components/templates/styles), `infra` (adapters, HTTP/DB/external I/O, wiring), `core` (domain models, state, business logic), `test` (tests and test helpers), and `docs` / `config` / `ci`. |
| Change Type | `structural` / `behavioral`                                             | One or both: `structural` = no production behavior introduced or altered (refactoring, renames, formatting, WIP scaffolding/boilerplate, test-only changes, docs); `behavioral` = introduces or alters production runtime behavior.             |
| Risk        | `🟢 low` / `🟡 medium` / `🔴 high` (+ optional flags)                   | Exactly one risk level, based on blast radius, subtlety, and regression likelihood: `🟢 low` = mechanical, isolated, tests, docs, or WIP scaffolding; `🟡 medium` = localized behavioral change or non-trivial refactor; `🔴 high` = core logic, security/auth, data integrity, public API/contract changes, concurrency, or wide blast radius. Append optional review flags inline with `·` only when they apply (e.g. 🟢 low · `public-api`). |

## Optional Review Flags

Attach these sparse flags inline in the **Risk** column (e.g. 🟢 low · `flag` or 🟡 medium · `flag1`, `flag2`) **only when true** — omit them when none apply so they stay high-signal:

| Flag           | When to apply                                                                                                 |
| -------------- | ------------------------------------------------------------------------------------------------------------- |
| `public-api`   | Touches exported symbols/types, component inputs/outputs, HTTP/GraphQL/event contracts, or CLI/config APIs.   |
| `breaking`     | Introduces an incompatible change to an existing public contract, schema, or consumer-facing behavior.        |
| `migration`    | Modifies database/storage schemas, persisted formats, or data migrations that are hard to roll back.          |
| `security`     | Touches authentication, authorization, input sanitization, cryptography, secrets, or trust boundaries.        |
| `deps`         | Adds, removes, or upgrades dependencies (especially major bumps or transitive runtime changes).               |
| `mixed-intent` | Mixes `structural` and `behavioral` changes in the same commit (or diff contradicts a `refactor:` message).   |
| `needle`       | Contains something unusual, surprising, or subtly tricky that reviewers will want to look at closely (e.g. non-obvious workarounds, subtle edge-case hacks, or a tricky detail tucked inside a routine commit). |
| `complex`      | Introduces or modifies complex code (e.g. high cyclomatic complexity, deeply nested branching, or intricate control/state flow). |

# Output Format

Use this exact structure inside the markers:

```markdown
<!-- pr-compass:start -->
## Review Focus Highlights

- **Public API / contracts (if any)** — <Call out commits flagged `public-api` or `breaking` so reviewers check exported naming, types, and compatibility first.>
- **<Highest-risk / flagged focus area>** — <Why commits with `🔴 high` risk or `migration` / `security` / `complex` flags deserve close attention and what specifically to verify (invariants, edge cases, rollback safety, error handling, or opportunities to simplify complex logic).>
- **<Mixed-intent / surprises (if any)>** — <Flag commits marked `mixed-intent` or `needle` — e.g. diffs that contradict their message (`refactor:` altering behavior) or unusual/tricky spots reviewers should inspect closely.>
- **Safe to skim** — <Group purely mechanical, scaffolding, docs, or test-only commits so reviewers know where they can move quickly.>

## Commit Analysis

| Commit | Layers | Change Type | Risk | Rationale |
| --- | --- | --- | --- | --- |
| [<commit subject>](<pr-url>/commits/<full-sha>) | `core`, `test` | `behavioral` | 🟡 medium · `public-api` | <Concise 1-sentence justification of what changed and why it has this type, risk, and flag.> |
<!-- pr-compass:end -->
```

## Example

```markdown
<!-- pr-compass:start -->
## Review Focus Highlights

- **Public API ([feat: scaffold discount calculator](https://github.com/acme/shop/pull/42/commits/1a2b3c4...))** — Introduces exported `DiscountCalculator` signature; verify method names and input types before digging into implementation details.
- **Core pricing logic ([feat: apply tiered discount rules](https://github.com/acme/shop/pull/42/commits/8f12c3a...))** — High branching complexity across overlapping tiers (`complex`); verify rounding boundaries at tier thresholds and confirm zero-quantity carts cannot produce negative totals.
- **Mixed intent ([refactor: simplify checkout adapter](https://github.com/acme/shop/pull/42/commits/4b91e0d...))** — Labeled as a refactor, but changes timeout retry behavior from 3 attempts to 1; review retry semantics carefully.
- **Tricky spot ([fix: parse promo expiry timestamps](https://github.com/acme/shop/pull/42/commits/2e7a9c1...))** — Manually slices ISO date strings to work around a timezone parsing quirk (`needle`); double-check DST and non-UTC offset behavior.
- **Safe to skim** — Test-only specs (`5d6e7f8`) and docs update (`9a0b1c2`) do not alter production behavior.

## Commit Analysis

| Commit | Layers | Change Type | Risk | Rationale |
| --- | --- | --- | --- | --- |
| [feat: scaffold discount calculator](https://github.com/acme/shop/pull/42/commits/1a2b3c4...) | `core`, `test` | `structural` | 🟢 low · `public-api` | Exports `DiscountCalculator` WIP stubs and `it.todo` tests without changing production behavior. |
| [test: specify tiered discount scenarios](https://github.com/acme/shop/pull/42/commits/5d6e7f8...) | `test` | `structural` | 🟢 low | Adds unit test cases only; production code is untouched. |
| [feat: apply tiered discount rules](https://github.com/acme/shop/pull/42/commits/8f12c3a...) | `core`, `test` | `behavioral` | 🔴 high · `complex` | Implements nested tiered pricing calculation and activates tests; high branching complexity directly impacts order totals. |
| [refactor: simplify checkout adapter](https://github.com/acme/shop/pull/42/commits/4b91e0d...) | `infra` | `structural`, `behavioral` | 🟡 medium · `mixed-intent` | Restructures HTTP adapter and reduces retry count from 3 to 1 on transient failures. |
| [fix: parse promo expiry timestamps](https://github.com/acme/shop/pull/42/commits/2e7a9c1...) | `core` | `behavioral` | 🟡 medium · `needle` | Uses a manual ISO string slicing workaround for timezone parsing edge cases that merits a close look. |
| [docs: document discount tiers](https://github.com/acme/shop/pull/42/commits/9a0b1c2...) | `docs` | `structural` | 🟢 low | Updates README documentation only. |
<!-- pr-compass:end -->
```

# Rules

- **Judge the diff, not the commit message**: A `refactor:` or `chore:` commit that changes runtime behavior is `behavioral` (or `structural`, `behavioral` with `mixed-intent`) and should be called out in Review Focus Highlights.
- **Auto-surface high-signal flags**: Whenever any commit carries `public-api`, `breaking`, `migration`, `security`, `mixed-intent`, `needle`, or `complex`, surface it in **Review Focus Highlights** with what specifically to verify (e.g. contract shape and naming for `public-api`, rollback safety for `migration`, the exact tricky spot for `needle`, or branching/simplification opportunities for `complex`).
- **Test-only commits**: Assign `test` and `structural` (production behavior is untouched).
- **Link to the PR commit diff**: Always link each commit subject to `<pr-url>/commits/<full-sha>` so reviewers stay inside GitHub's PR review view. Escape `|`, `[`, and `]` inside commit subjects so links and table cells stay valid.
- **Keep Review Focus Highlights selective**: Aim for 3–6 high-signal bullets. Highlighting every commit defeats the purpose of helping reviewers focus.
- **Read-only git history**: Never amend, rebase, commit, or push. Only update the GitHub PR description.
