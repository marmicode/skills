---
name: apply-tidy-ups
description: Applies `// TIDYUP` deferred-cleanup markers on the current branch, removes the markers, and captures reusable conventions into `.agents/skills/workspace-conventions/`. Use when the user asks to apply tidy-ups, resolve `// TIDYUP` comments, run deferred cleanups on a branch, or capture workspace conventions from cleanup markers.
---

# Apply tidy-ups

Follow `.agents/skills/workspace-conventions` (when it exists) and any other relevant skills installed in the repository.

## Context

This branch added one or more `// TIDYUP` markers compared to the repository's default branch, `main` (unless a different base branch is specified). Complete the deferred cleanup each marker describes, then remove every `// TIDYUP` comment.

## Steps

1. Find all `// TIDYUP` comments introduced on this branch (diff against the base branch, plus any uncommitted changes in the working tree).
2. Group similar or related cleanups together (e.g. applying the same pattern across multiple files) while keeping unrelated cleanups separate.
3. For each group, apply the cleanups, remove the corresponding `// TIDYUP` comments, and commit that group on its own.
4. Capture conventions (below) from the cleanups you just applied, and commit them separately.
5. If there are no file changes after cleanup, stop without committing.

## Capture conventions

A `// TIDYUP` marker is a human telling the agent "this is not how we do it here". When the cleanup it asks for is a **reusable convention** rather than a one-off fix, persist it so future sessions apply it without being told again.

### Decide whether a cleanup generalizes

For each applied cleanup, look at the marker text **and** the before → after code you wrote. State the rule from the code pattern, not from the marker's wording.

Keep it only when, generalized, it would help **future** work on this repo beyond the spot it was found in:

- Coding conventions, API or decorator choices (“use X instead of Y”), naming, file layout
- Architecture or testing expectations that apply beyond one file
- Tool, workflow, or review habits

Drop it when it is specific to that spot:

- Renaming one variable, fixing a typo, moving one hardcoded value, deleting dead code
- Anything that only makes sense with the surrounding feature's context
- Something an installed skill already says (it was a lapse, not a new convention)

When unsure, drop it. Prefer no change over a low-quality or redundant convention.

### Generalize

- Write imperative, testable instructions (“Do X”, “Never Y”, “Prefer Z”).
- Replace specific paths and names with patterns when the rule is broader (“in components under `apps/`…”).
- Remove branch names, design doc numbers, and waypoint details.
- Preserve the intent of the marker; do not invent policies it does not imply.
- Never store secrets, tokens, or private personal data.

### Where it goes

All conventions go into one umbrella skill, **`.agents/skills/workspace-conventions/`**. Never create a separate skill directory per convention.

Skip a convention that duplicates or nearly duplicates one already in `references/` or in the hub's Index. Extend the existing reference instead when the topic matches, and update its Triggers in the Index.

When there is at least one convention to persist and the skill does not exist yet:

1. Copy [`assets/workspace-conventions/SKILL.template.md`](assets/workspace-conventions/SKILL.template.md) to `.agents/skills/workspace-conventions/SKILL.md`.
2. If the repository symlinks skills into `.claude/skills/`, link it like the other skills: `ln -s ../../.agents/skills/workspace-conventions .claude/skills/workspace-conventions`.

Add each new convention as `references/<domain>/<slug>.md` (kebab-case domain such as `testing/`, `workflow/`, etc.; slug stable, max 64 chars), from [`assets/workspace-conventions/reference.template.md`](assets/workspace-conventions/reference.template.md) (no frontmatter), and add a row to the Index with a path relative to the skill root.

## Committing

1. Commit each cleanup group separately — group similar or related `// TIDYUP` cleanups (e.g. the same refactor or convention applied in multiple spots) into a single commit, and keep unrelated cleanups in their own commits. Use a clear message for each (e.g. `refactor: 🛠️ tidy up <summary>`).
2. Commit convention changes separately from the cleanups, with `docs: 📝 capture workspace conventions`. List the captured conventions in the commit body.

Do not leave `// TIDYUP` markers in the tree when you finish.
