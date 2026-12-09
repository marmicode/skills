---
name: charted-review
description: Repo-grounded review of a Charted Coding design doc before implementation. Catches pipeline deadlocks, codebase contract drift, and high-blast-radius risks at an explicit scrutiny level (L1/L2/L3).
---

# Inputs
- `designDocPath`: `$ARGUMENTS[0]` (locate or ask if omitted).
- `level`: `L1` (`quick`), `L2` (`standard`), or `L3` (`deep`). If omitted, ask the user to choose (`AskUserQuestion` if available). Never auto-detect or silently switch levels.
- `waypointNumber` (optional, e.g. `#2`): scope review to that waypoint only when explicitly provided.

# Scrutiny Levels
Ground every level in the codebase when available.

- **`L1` (Quick):** Single pass — Goals/Non-Goals clarity, codebase fit, major architectural/semantic contradictions, obvious blockers, and a light value-vs-complexity check (push back briefly when parts add high complexity for little value).
- **`L2` (Standard):** Single pass — `L1` + cross-section consistency, per-waypoint TDD closure (every feature task driven by a test in that waypoint), realistic functional edge cases & failure modes (e.g., empty/error states, races, boundaries, retries/idempotency), breaking changes needing a tidy-first waypoint, and whatever domain lenses fit the doc (e.g., security, accessibility/UX, performance, migrations). Flag semantic contradictions, not formatting nits.
- **`L3` (Deep):** `L2`, fanning out core (*Architecture*, *Edge Cases & Testing Strategy*, *Reviewability & Slicing*) and relevant domain profiles (e.g., *UX, Accessibility & i18n*, *Security & Privacy*, *Legal & Compliance*, *Performance, Reliability & Ops*, *Data & Migrations*) to parallel subagents (sequential fallback if unsupported) + strict falsification pass. Keep each lens focused on high-signal, cited findings with concrete failure scenarios; skip praise.

# Synthesis & Output
Fact-check every finding against the doc and repo (drop only falsified or duplicate items; never silently censor a real domain risk). Rank by blast radius and collapse low-priority nits into the footnote.

```markdown
## {✅ Ready | ⚠️ Ready with Minor Fixes | 🛑 Needs Revision}
{1–2 sentence summary: level, repo-grounding status, active lenses, key takeaway.}

### 🛑 Blocking Issues
1. **{Title}** (`{doc section / repo path}`) — **Failure mode:** {what breaks}. **Fix / Options:** {fix or A vs. B}.

### ⚠️ Risks & Warnings
1. **{Title}** (`{doc section / repo path}`) — **Risk:** {impact}. **Suggestion:** {mitigation or open question}.

_Filtered {N} lower-priority items/nits — ask to expand._
```

- **Verdict rule:** `🛑 Needs Revision` if ≥1 Blocking Issue; `⚠️ Ready with Minor Fixes` if 0 Blocking + ≥1 Risk or structural fix; `✅ Ready` otherwise. Omit empty sections/footnote.
- **Opt-in next step (never edit without permission):** Offer to apply **lossless structural patches** (e.g., `#### 🚧` casing, removing `<details>` or already-emptied headers) and/or walk through open decisions to update `${designDocPath}`. Never auto-patch semantic contradictions (including Diagram↔Tasks mismatches).
