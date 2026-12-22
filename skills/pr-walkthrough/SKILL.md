---
name: pr-walkthrough
description: Generates a standalone, zero-dependency interactive single-file HTML walkthrough of a GitHub pull request (sequence/flow diagram with Before/After toggle, color-coded changes, hover micro-diffs, click-to-pin copyable inspector, SHA-256 GitHub diff links, step-by-step walkthrough mode, and test coverage strip) and publishes it directly to the PR's Artifacts tab via github/gh-pr-artifact. Use whenever the user asks for a PR walkthrough, visual PR explanation, interactive PR diagram, sequence diagram of a PR, HTML walkthrough for a pull request, or publishing a walkthrough to a PR's Artifacts tab (even if they don't mention gh-pr-artifact by name). Do not use when the user only wants a markdown commit table edited into the PR description (use pr-compass for that).
---

# PR Walkthrough

Turn a GitHub pull request into a standalone, zero-dependency interactive HTML walkthrough and publish it directly to the PR's **Artifacts** tab via `github/gh-pr-artifact`.

Why zero-dependency inline SVG + vanilla CSS/JS? GitHub renders `.html` PR artifacts inside a strict sandboxed `embedded_html` iframe where:
- External CDNs and runtime dependencies may fail or break offline.
- **Normal left-click link navigation is blocked** (`<a target="_blank">` and `window.open()` silently fail inside GitHub's sandbox). Design the interaction around **click-to-pin + copyable code/URLs** while keeping real `<a href="...">` tags so **right-click → "Open Link in New Tab"** (which bypasses the iframe sandbox via the browser's native context menu) works directly on every item.

## Arguments

- `pr`: optional PR number, PR URL, or branch name (defaults to the current branch's open PR).
- Optional overrides: custom artifact display name (defaults to `Interactive PR Walkthrough`), or local-only / dry-run mode (skip `gh pr-artifact publish` when requested).

---

## Step 1: Inspect the PR

Fetch PR metadata and the full unified diff via GitHub CLI:

```bash
gh pr view [pr] --json number,url,title,body,baseRefName,headRefName,headRefOid,files
gh pr diff [pr]
```

- If no open PR exists for the current branch or `gh` is not authenticated, stop and report the error — never create a PR silently.
- Parse `OWNER` and `REPO` from `url` (`https://github.com/<OWNER>/<REPO>/pull/<PR>`).
- Read the diff carefully (and surrounding local files only if needed for context on unchanged callers) to identify the core behavioral narrative:
  1. **Actors / layers (2–6)**: Ordered left-to-right along the request or event path (e.g. `UI → Thunk → Store → API`, or `Client → Router → Middleware → Redis → Service`).
  2. **After flow**: Ordered steps (aim for 5–10 high-signal steps) using arrows for cross-layer calls/events (dashed for async callbacks or reactive UI renders) and self-loops for in-actor state transitions (reducers, guards, cache checks). Classify every step:
     - **Green** (`new`): newly introduced code or behavior
     - **Orange** (`changed`): modified or renamed code, events, or contracts
     - **Neutral** (`neutral`): unchanged context steps that make the flow legible
  3. **Before flow**: Whenever the PR fixes a bug, closes a UX gap, or alters existing behavior, map the previous flow too — highlighting the broken/missing step in **Red** (`bug`) and contrasting the old gap against the new behavior with shaded callout bands. (For pure net-new features with no prior flow, either show the baseline without the feature or omit the Before view and hide the toggle.)
  4. **Exact diff line numbers**: Read unified diff hunk headers (`@@ -oldStart,oldCount +newStart,newCount @@`) so every step and test card links to the exact hunk:
     - Added/modified lines in the PR diff → right-side anchor `R<line>`
     - Deleted lines referenced in *Before* mode → left-side anchor `L<line>`
     - Untouched context files **not** in `gh pr diff` → commit blob link `https://github.com/<OWNER>/<REPO>/blob/<HEAD_SHA>/<relativePath>#L<line>` instead of a dead `#diff-` anchor
  5. **Test coverage & helpers**: Collect added/updated test specs and test helpers/fakes from the PR diff.

---

## Step 2: Generate the Standalone Interactive HTML Walkthrough

Keep all generated files (spec JSON, HTML output, and any helper scripts) outside the repository working tree — e.g. in `${TMPDIR:-/tmp}/pr-walkthrough/` — so `git status` stays clean.

### Tip: Generate & Cache a Reusable Builder Script + Template

Writing ~1,000 lines of HTML/CSS/SVG/JS by hand on every PR is slow and error-prone. Instead, you can generate a small zero-dependency Node.js builder script + HTML template once and cache them in a local cache directory (for example `${XDG_CACHE_HOME:-$HOME/.cache}/pr-walkthrough/` or `${TMPDIR:-/tmp}/pr-walkthrough-cache/`):

- On the first run (or if the cached builder doesn't exist yet), create:
  - `template.html` — the reusable dark-theme SVG sequence viewer shell accepting an embedded `<script id="walkthrough-data" type="application/json">` payload
  - `build.mjs` — a zero-dependency Node script using `node:crypto` that validates a compact per-PR JSON spec, computes exact SHA-256 GitHub diff anchors, escapes `<` as `\u003c` inside the JSON payload, injects it into `template.html`, and verifies zero external CDN references
- On subsequent runs, check if the cached script + template already exist and reuse them directly — you only need to write a small JSON spec for the new PR and run the cached builder.

### Required Features & Visual Polish

Whether built via a cached generator or directly, the standalone `.html` file must satisfy all of the following:

1. **Zero external dependencies**:
   - Inline `<style>`, inline `<svg>`, and vanilla `<script>` only — no external `<script src=...>`, `<link rel="stylesheet" href="http...">`, `@import url(http...)`, or web fonts (use system sans + monospace font stacks).

2. **Exact GitHub PR diff links & sandbox-safe navigation DX**:
   - Compute deterministic SHA-256 hashes at generation time using Node's built-in `crypto.createHash('sha256')` on the **exact repo-relative path** from `gh pr diff` (no leading `./` or `/`):
     ```bash
     node -e 'const c=require("crypto"); console.log(c.createHash("sha256").update(process.argv[1]).digest("hex"))' "<relativePath>"
     ```
   - Anchor format: `https://github.com/<OWNER>/<REPO>/pull/<PR>/files#diff-<sha256(relativePath)>R<line>` (or `L<line>` for deleted lines in Before mode).
   - **GitHub iframe link constraint**: Because GitHub's `embedded_html` iframe blocks normal left-click navigation (`<a target="_blank">` and `window.open()`), do **not** make left-clicking a step or test card attempt `window.open()`, and do **not** label the UI `"Click to open GitHub diff"`. Instead:
     - Wrap every SVG step, test card, PR badge, and pinned diff link in a real `<a href="..." target="_blank" rel="noopener">` element so **right-clicking the item itself → "Open Link in New Tab" / "Copy Link Address"** works via the browser's native context menu.
     - Intercept left-clicks on diagram steps and test cards (`e.preventDefault()`) to **pin** that item in the interactive detail panel instead.
     - Surface an upfront hint above the diagram setting the exact expectation:
       `Hover to preview · Click to pin & copy · Right-click any step → "Open Link in New Tab" for GitHub diff`

3. **Layout, theme, and color coding**:
   - Clean dark-slate UI (`#0b1020` canvas with subtle top radial glow, `#12192c` surface cards, `#19233c` elevated controls, `#263354` borders, `#e6edf8` text, `#93a4c3` muted labels).
   - Header showing a PR badge (`PR #<N> ↗`, real `<a>` tag for right-click), `OWNER/REPO`, `headRef → baseRef`, PR title, and a concise 1–2 sentence before→after summary.
   - Responsive inline SVG sequence diagram with dynamically spaced actors/steps (`viewBox` computed from actor and step count), clamped label pills, self-loops that flip leftward on the rightmost actor so nothing clips, and optional dashed callout bands highlighting key behavioral windows.
   - Consistent color semantics:
     - **Green** (`#22c55e`): new code / new behavior
     - **Orange** (`#f59e0b`): modified / renamed code
     - **Neutral** (`#7c8fb0`): unchanged context
     - **Red** (`#f43f5e`, *Before* mode): old bug / UX gap (show in legend only when present)

4. **Hover popovers & click-to-pin interactive inspector**:
   - **Hovering** any diagram step or test card shows a lightweight floating preview popover (`pointer-events: none`, viewport-clamped) with: symbol + status badge, repo-relative file path + line range, a 3–6 line pseudo-code or inline `-`/`+` color-coded micro-diff snippet, a 1-line **why** note explaining intent/impact (not just restating the symbol name), and a subtle footer hint (`Click to pin & copy · Right-click → Open Link in New Tab`).
   - **Left-clicking** any diagram step or test card **pins** it into an interactive docked detail panel below the diagram (with a close `×` button and `Esc` to dismiss) where all text is selectable (`user-select: text`) and includes:
     - **Copy Code** button on the micro-diff block
     - **Copy `file:line`** chip (e.g. `slice.ts:36`) for fast IDE / GitHub file-finder jumps
     - **Copy Diff URL** button + a real `<a href="..." target="_blank" rel="noopener">` link with a subtle `(right-click → Open in New Tab)` hint
   - Implement copy helpers with `navigator.clipboard.writeText(...)` plus a hidden `<textarea>` + `document.execCommand('copy')` fallback (and brief `"Copied ✓"` confirmation) in case the iframe restricts the async Clipboard API.

5. **Built-in interactive controls & keyboard shortcuts**:
   - **After / Before** segmented toggle (`B` shortcut; hidden cleanly when no Before flow exists).
   - **Changes only** toggle button (dims neutral steps to spotlight what changed).
   - **Walkthrough mode** (`←` / `→` step-by-step navigation, `Esc` to reset; ignore key presses with `Cmd`/`Ctrl`/`Alt` or inside editable inputs) unified with the pinned interactive detail panel (showing step counter `Step i / N`, badge, symbol, `file:line`, 1-line why, selectable micro-diff, copy buttons, and right-clickable GitHub diff link).

6. **Test coverage strip** at the bottom:
   - Responsive grid of `<a href="...">` cards for added (`New`, green left border) and updated (`Updated`, orange left border) specs and test helpers: hover previews in the popover, left-click pins the card in the copyable detail panel (`e.preventDefault()`), right-click opens the test diff in a new tab.
   - When no test files were changed in the PR, render a clean muted note instead of a broken/empty grid.

7. **Safety & verification before publishing**:
   - Render all dynamic text with `textContent` (never unescaped `innerHTML`) and escape `<` as `\u003c` inside embedded JSON so generics (`CacheEntry<T>`) and JSX (`<Component />`) never corrupt the DOM or break `</script>`.
   - Sanity-check the generated HTML (inline JS parses cleanly, zero external URLs in script/style tags, and SHA-256 diff anchors match changed files).

---

## Step 3: Publish to the PR's Artifacts Tab via `gh-pr-artifact`

Skip this step only if the user explicitly requested a local-only preview or dry run.

1. Check if `gh-pr-artifact` is installed:
   ```bash
   gh extension list
   ```
2. If `github/gh-pr-artifact` is missing, install it:
   ```bash
   gh extension install github/gh-pr-artifact
   ```
3. Publish the generated `.html` file (GitHub automatically stores `.html` files as `embedded_html` and updates in place when reusing the same artifact name after `#`):
   ```bash
   gh pr-artifact publish <PR_URL_OR_NUMBER> '/tmp/pr-walkthrough/pr-<N>-walkthrough.html#Interactive PR Walkthrough'
   ```
   - Use the full PR URL (`https://github.com/<OWNER>/<REPO>/pull/<PR>`) when targeting another repository.
   - Default to `Interactive PR Walkthrough` unless the user specifies another display name.

---

## Step 4: Report Summary

Reply concisely with:
- **Published artifact**: name and ID returned by `gh pr-artifact publish` (or note that publishing was skipped if local-only)
- **PR link**: `https://github.com/<OWNER>/<REPO>/pull/<PR>` (noting the walkthrough is live in the PR's **Artifacts** tab)
- **Local HTML path**: path in the scratch/temp directory (confirming the git working tree stayed clean)
- **Walkthrough highlights**: 1–2 lines summarizing the actors, Before/After flow, and test coverage cards included
