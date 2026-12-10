---
name: pr-compass
description: Analyzes every commit of a GitHub pull request one by one and updates the PR description with Review Focus Highlights and a Commit Analysis table (linked GitHub commit diff, layers, change type, risk, rationale). Use whenever the user asks to analyze, classify, or document a PR's commits, add a commit analysis table or review focus highlights to a PR description, help reviewers navigate a PR, or invokes pr-compass.
---

# Context

- `pr`: `$ARGUMENTS[0]` (optional PR number, URL, or branch name; defaults to the current branch's open PR)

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

## 2. Inspect commits one by one

Iterate through every commit in the PR **oldest-first** and inspect each commit's own diff individually:

- When the commit is present in local git: run `git show --stat <sha>` and `git show <sha>`.
- When the commit is not local (e.g. another branch/fork): inspect it via `gh api repos/{owner}/{repo}/commits/<sha>`.
- For branch-sync merge commits (e.g. merging `main` into the PR branch), inspect only conflict resolutions or changes introduced relative to the PR branch rather than attributing upstream commits to the PR.

Do not shortcut by reading only the squashed PR diff (`gh pr diff`) — a commit's true change type and risk only show up in its own diff (for example, a later commit may alter code added earlier, or a `refactor:` commit may quietly change behavior).

## 3. Classify each commit

Apply the [Criteria](#criteria) below to determine each commit's **Layers**, **Change Type**, **Risk**, and a crisp one-sentence **Rationale** explaining *what* changed and *why* it carries that classification (do not just paraphrase the commit message).

## 4. Build the PR compass section

Assemble the markdown block using the [Output Format](#output-format) below:

- Put `## Review Focus Highlights` directly above `## Commit Analysis`.
- Wrap the entire generated section in HTML markers (`<!-- pr-compass:start -->` and `<!-- pr-compass:end -->`) so re-runs can replace it cleanly without touching author-written PR context.

## 5. Update the PR description idempotently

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

## 6. Report summary

Reply concisely with:
- The PR URL updated
- Total commits analyzed and risk breakdown (e.g. `1 high, 2 medium, 3 low`)
- Any notable flags surfaced in Review Focus Highlights

# Criteria

| Criterion   | Values                                                                  | How to judge                                                                                                                                                                                                                                   |
| ----------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Layers      | Core: `ui`, `infra`, `core`, `test`<br>Fallback: `docs`, `config`, `ci` | One or more (comma-separated), based on files actually changed: `ui` = purely presentational components, templates, styles; `infra` = adapters, HTTP/DB/external I/O, wiring, framework glue; `core` = domain models, state, business logic; `test` = tests and test helpers. Use `docs`, `config`, or `ci` only for files outside the four core layers (documentation, build/lint/package config, CI workflows). |
| Change Type | `structural` / `behavioral`                                             | One or both: `structural` = no production behavior introduced or altered (refactoring, renames, formatting, WIP scaffolding/boilerplate, test-only changes, docs); `behavioral` = introduces or alters production runtime behavior.             |
| Risk        | `🟢 low` / `🟡 medium` / `🔴 high`                                      | Exactly one, based on blast radius, subtlety, and regression likelihood: `🟢 low` = mechanical, isolated, tests, docs, or WIP scaffolding; `🟡 medium` = localized behavioral change or non-trivial refactor; `🔴 high` = core logic, security/auth, data integrity, public API/contract changes, concurrency, or wide blast radius. |

# Output Format

Use this exact structure inside the markers:

```markdown
<!-- pr-compass:start -->
## Review Focus Highlights

- **<Focus area or commit link>** — <Why it deserves close attention and what specifically to verify (invariants, edge cases, contracts, error handling).>
- **<Surprises / mixed commits (if any)>** — <Flag commits whose diff contradicts their message (e.g. a `refactor:` that alters behavior) or that mix structural and behavioral changes.>
- **Safe to skim** — <Group purely mechanical, scaffolding, docs, or test-only commits so reviewers know where they can move quickly.>

## Commit Analysis

| Commit | Layers | Change Type | Risk | Rationale |
| --- | --- | --- | --- | --- |
| [<commit subject>](<pr-url>/commits/<full-sha>) | `core`, `test` | `behavioral` | 🟡 medium | <Concise 1-sentence justification of what changed and why it has this type and risk.> |
<!-- pr-compass:end -->
```

## Example

```markdown
<!-- pr-compass:start -->
## Review Focus Highlights

- **Core pricing logic ([feat: apply tiered discount rules](https://github.com/acme/shop/pull/42/commits/8f12c3a...))** — Verify rounding boundaries at tier thresholds and confirm zero-quantity carts cannot produce negative totals.
- **Mixed intent ([refactor: simplify checkout adapter](https://github.com/acme/shop/pull/42/commits/4b91e0d...))** — Labeled as a refactor, but changes timeout retry behavior from 3 attempts to 1; review retry semantics carefully.
- **Safe to skim** — Scaffolding (`1a2b3c4`), test-only specs (`5d6e7f8`), and docs update (`9a0b1c2`) do not alter production behavior.

## Commit Analysis

| Commit | Layers | Change Type | Risk | Rationale |
| --- | --- | --- | --- | --- |
| [feat: scaffold discount calculator](https://github.com/acme/shop/pull/42/commits/1a2b3c4...) | `core`, `test` | `structural` | 🟢 low | Adds WIP stubs and `it.todo` tests without changing production behavior. |
| [test: specify tiered discount scenarios](https://github.com/acme/shop/pull/42/commits/5d6e7f8...) | `test` | `structural` | 🟢 low | Adds unit test cases only; production code is untouched. |
| [feat: apply tiered discount rules](https://github.com/acme/shop/pull/42/commits/8f12c3a...) | `core`, `test` | `behavioral` | 🔴 high | Implements pricing calculation and activates tests; errors directly impact order totals. |
| [refactor: simplify checkout adapter](https://github.com/acme/shop/pull/42/commits/4b91e0d...) | `infra` | `structural`, `behavioral` | 🟡 medium | Restructures HTTP adapter and reduces retry count from 3 to 1 on transient failures. |
| [docs: document discount tiers](https://github.com/acme/shop/pull/42/commits/9a0b1c2...) | `docs` | `structural` | 🟢 low | Updates README documentation only. |
<!-- pr-compass:end -->
```

# Rules

- **Judge the diff, not the commit message**: A `refactor:` or `chore:` commit that changes runtime behavior is `behavioral` (or `structural`, `behavioral`) and should be called out in Review Focus Highlights.
- **Test-only commits**: Assign `test` and `structural` (production behavior is untouched).
- **Link to the PR commit diff**: Always link each commit subject to `<pr-url>/commits/<full-sha>` so reviewers stay inside GitHub's PR review view. Escape `|`, `[`, and `]` inside commit subjects so links and table cells stay valid.
- **Keep Review Focus Highlights selective**: Aim for 3–6 high-signal bullets. Highlighting every commit defeats the purpose of helping reviewers focus.
- **Read-only git history**: Never amend, rebase, commit, or push. Only update the GitHub PR description.
