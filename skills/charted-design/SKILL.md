---
name: charted-design
description: Interviews the user section by section to collaboratively produce single-file Charted Coding design documents. Use when creating or refactoring a design doc, starting feature design, planning architecture and waypoints, or when the user invokes the design command.
---

# Collaborative Design Document

## Goal

Collaboratively produce a single-file design document (`NNN-short-kebab-title.md`) by interviewing the user section by section. Use `AskUserQuestion` when available.

The design doc file on disk is the primary deliverable — update it after each section rather than keeping drafts only in chat.

## Core Principles

Keep these principles in mind across every section:

- **Single file, scannable first:** One Markdown file serves both humans reviewing the architecture and downstream Charted Coding skills executing waypoints. Keep the top level clean and scannable; fold verbose technical details inside `<details>` blocks.
- **State each fact once (zero duplication):** Every detail has one natural home:
  - `# Goals` / `# Non-Goals` → why this matters and scope boundaries
  - `# Desired Behavior` → user-visible outcomes
  - `# Design` → durable architecture, contracts, data models, APIs, flows, and algorithms
  - `# Waypoint Plan` → parallelizable, reviewable delivery slices, per-slice wiring/behavior tasks, and test scenarios (referencing `# Design`, never restating it)
- **Adapt to what the feature touches:** Every visual or technical building block (diagrams, sequence flows, tables, models, pseudo-code, alternatives, kitchen sink) is **optional**. Include only what genuinely clarifies the feature. Whenever you hesitate about whether an artifact adds value, **ask the user** before adding or skipping it.
- **Ground in the codebase:** Before drafting `# Design` or `# Waypoint Plan`, inspect relevant repo files to match the repository's language, conventions, and real boundaries — so diagrams clearly separate existing code from changes and additions.

## Writing Style

Apply these rules to the **design doc output only** (not to this skill file):

- Prefer short, scannable bullets over paragraphs — one idea per bullet, roughly screen-width (~150 chars).
- When a bullet starts turning into a paragraph (multiple conditions, endpoints, fields, or status codes), switch to a **table**, a **code/model snippet**, or a nested sub-list instead.
- Never repeat in prose what a table, diagram, or code snippet already says.
- Use the repository's actual programming language (or the relevant subproject's language in a polyglot repo) for models, signatures, and pseudo-code.

## Design Docs Location & Output File

Before writing anything, resolve where design documents live in the workspace:

- **Default (first design doc)**: `docs/design-docs/`
- **Existing locations**: e.g. `design-docs/`, `docs/design-docs/`, `contributing/design-docs/`, `docs/design/`, or per-project folders in a monorepo (`apps/web/design-docs/`, `packages/core/design-docs/`)

**How to resolve**:

1. Search for existing design doc folders (directories named `design-docs`, or numbered files like `001-*.md`).
2. If the user specifies a project or path, use that.
3. If exactly one clear location exists, use it.
4. If multiple candidates exist, **ask the user** which folder to use before writing anything.
5. If none exist (first design doc), default to `docs/design-docs/`.

**Output file naming**:

- **Name**: `NNN-short-kebab-title.md` — `NNN` is zero-padded (`001`, `002`, …).
- **Sequence**: List files in that folder and its subfolders (e.g. `archived/`), take the highest number, and increment. Empty folder → `001`.
- **Title**: Propose a short kebab-case title derived from the feature description and confirm with the user.

## Interview Process

Adapt pacing to feature complexity (lightweight sections like Goals + Non-Goals can be combined for simple features). For each section:

1. Explain briefly what the section captures and ask targeted questions.
2. **Write the draft section to the design doc file immediately** — keep the file on disk as the shared source of truth.
3. Tell the user the file path and which section was updated; invite them to review/edit the file and confirm before moving on.

If the user shares details belonging to a later section, acknowledge them and note that you'll capture them when reaching that section.

## Section Order and Guidance

### 1. Goals

State **why** this work matters — user pain, business outcome, or opportunity. Focus on purpose, not the fix.

Ask: _Who has this problem? What pain or need do they have? Why does solving it matter now?_

Write goals as outcomes and needs, not features or implementation:

- Good: "Users lose time hunting through a large recipe catalog when planning meals."
- Bad: "Add a search input that filters recipes as the user types."

If the user describes a solution, reframe it into the underlying need before writing the section; save UX and technical approach for Desired Behavior and Design.

### 2. Non-Goals

Ask: _What is explicitly out of scope? What might people assume is included but is not?_

### 3. Desired Behavior

Ask: _Describe the user-visible behavior. What does the user see, click, or experience? Walk through the key scenarios._

Format each behavior as a checkbox (`- [ ]`). For multi-flow features, group checkboxes under `## {Area / Flow}` subheadings.

```markdown
- [ ] User sees a search input and a list of recipes below it.
- [ ] Typing in the search input filters visible recipes by title.
```

### 4. Design

Ground yourself in the codebase first, then ask: _How should this be implemented at a high level? What components, services, flows, or data structures are involved?_

Start `# Design` with a brief high-level architectural summary (a few crisp bullets covering key responsibilities and invariants — not a prose recap of every implementation detail).

Then select **only the optional building blocks that fit what the feature touches**. If you're unsure whether a diagram, sequence flow, table, or code snippet is worth including, propose your pick and **ask the user**:

| Building Block | Reach for it when… | Skip it when… |
|---|---|---|
| **Tables** | Feature defines multiple endpoints, pipeline stages, storage artifacts, states, or error mappings | Only 1–2 trivial items |
| **System Context Diagram** | Feature spans multiple apps, services, queues, or external APIs | Single app / single layer |
| **Component Flowchart(s)** | Multiple new or modified components, services, or ports interact | Pure single-function or pure data-model change |
| **Sequence Diagram(s)** | Ordering, async/streaming, retries, caching, or cross-service handshakes matter | Straightforward synchronous CRUD |
| **Models, Contracts & Pseudo-code** | New or substantially changed types, interfaces, ports, or non-obvious algorithms | Obvious existing signatures or tiny edits |

Everything in `# Design` **stays in `# Design`** as the permanent technical reference — do not move durable contracts or models into Waypoint #1 during Waypoint Linking. Save per-slice wiring, registration, and rollout steps for `# Waypoint Plan` (Step 6) rather than duplicating them here.

#### 4a. Tables (optional)

Prefer compact Markdown tables over long bullets whenever specs are naturally tabular — e.g.:

- **API Endpoints**: `Endpoint | Auth / Guards | Purpose | Key Responses`
- **Pipeline / Workflow Stages**: `Step | Input | Output | Owner | Skip / Retry Rule`
- **Storage / Artifact Layout**: `Path / Table | Schema / Type | Producer | Notes`

#### 4b. Diagrams — Small, Focused, and Colored (optional)

Follow three strict diagram rules so diagrams remain immediately readable:

1. **Keep diagrams small:** Prefer **multiple small, single-concern diagrams** over one large diagram (e.g., a 5–8 node system context diagram + separate Frontend and Backend component flowcharts, or one focused sequence diagram per non-obvious flow).
2. **Don't clutter with unchanged code:** Omit unchanged components, services, and steps unless strictly needed to anchor where new or changed pieces connect.
3. **Keep labels concise:** Use `<br>` to avoid truncation; avoid piling long lists of method names onto a single arrow.

Use a consistent **change-highlight color legend** across both flowcharts and sequence diagrams:

- **Default (unstyled)** = existing, unchanged (only when needed for context)
- **Orange** = existing, changed (block/participant or arrow/interaction)
- **Green** = new (block/participant or arrow/interaction)

**Mermaid `flowchart` conventions**:

- Square corners (`Node`) = UI components or HTTP Controllers / entrypoints
- Stadium / round corners (`Node(["Node"])`) = Services / repositories / providers
- Arrows: `methodName(params): ReturnType` (or concise message/verb in high-level context diagrams)
- `[input: Type]` = UI inputs/props or request/event parameters
- `(output: Type)` = UI outputs/callbacks or response/events
- Use `subgraph` when grouping layers or boundaries clarifies the diagram
- Add color styling at the bottom of the flowchart (omit unused classes and unchanged nodes/arrows):

```mermaid
  classDef changed fill:#fed7aa,stroke:#ea580c,color:#000
  classDef added fill:#bbf7d0,stroke:#16a34a,color:#000

  class ExistingChangedBlock changed
  class NewBlockA,NewBlockB added

  linkStyle 0,1 stroke:#16a34a,stroke-width:2px
  linkStyle 2 stroke:#ea580c,stroke-width:2px
```

`linkStyle` indices are **0-based** in the exact declaration order of arrows in that diagram — double-check them whenever you add or reorder arrows.

**Mermaid `sequenceDiagram` conventions**:

- Use one short diagram per non-obvious flow (e.g., upload deduplication, SSE streaming, retry/fallback); skip trivial CRUD.
- Mermaid `sequenceDiagram` does **not** support `classDef` or `linkStyle` (using them breaks rendering). Apply the same orange/green legend with `rect` (for changed/new interactions) and optionally `box` (for changed/new participants):
  - **Changed (orange):** `rgba(234, 88, 12, 0.15)`
  - **New (green):** `rgba(22, 163, 74, 0.15)`
  - **Unchanged:** leave unboxed

```mermaid
sequenceDiagram
  participant Client
  box rgba(234, 88, 12, 0.15) Changed
    participant API
  end
  box rgba(22, 163, 74, 0.15) New
    participant Cache
  end

  Client->>API: GET /items/:id
  rect rgba(22, 163, 74, 0.15)
    API->>Cache: get(id)
    Cache-->>API: miss
  end
  rect rgba(234, 88, 12, 0.15)
    API->>API: load & populate cache
  end
  API-->>Client: 200 OK
```

#### 4c. Models, Contracts & Pseudo-code (optional)

Write models, interfaces/ports, signatures, and non-obvious algorithms in **the repository's language** (TypeScript, Python, Go, Java, Rust, etc.).

- Snippet a type, interface, signature, or pseudo-code block only when it does not exist yet, is non-obvious, or is substantially changed. Skip obvious existing code and trivial edits.
- Put non-obvious invariants or edge-case behavior in native doc comments (JSDoc, docstrings, etc.). Omit comments when the signature already says it.
- **Fold verbose technical details in `<details>`:** Keep a short 1–2 line visible summary above the fold so humans can skim the architecture cleanly, then fold lengthy definitions, schemas, or step-by-step pseudo-code inside `<details>`. (Short snippets of ~5–15 lines can stay inline when immediately helpful.)
- Always leave a **blank line** after `<summary>...</summary>` and before `</details>` so Markdown code fences render properly:

````markdown
`CartRepository` exposes read-only cart lookup; empty carts return `[]` without side effects.

<details>
<summary>Contracts & matching pseudo-code</summary>

```ts
/**
 * Empty cart returns `[]`, never null.
 * Does not create a cart.
 */
interface CartRepository {
  getItems(): CartItem[];
}
```

</details>
````

### 5. Testing Strategy

Ask: _For each component or unit from the design, what behaviors are important to test?_

Stage scenarios temporarily under a top-level `# Testing Strategy` section: grouped by component (`##`), with each test scenario as a lower-case `###` heading (e.g. `### displays cart items`) and plain bullet steps underneath. Do **not** add `🚧` markers or waypoint numbers yet — scenarios move under their waypoint during Waypoint Linking.

```markdown
## Cart component

### displays cart items

- Arrange fake cart repository to return 3 items: keyboard, mouse, monitor.
- Mount `Cart` component.
- Assert 3 items displayed with labels: "Keyboard", "Mouse", "Monitor".
```

### 6. Waypoint Plan

Propose incremental waypoints that:

- Never break existing behavior
- **Maximize safe parallelization** so independent tracks can be built and reviewed concurrently (by teammates or parallel agents)
- **Hit the right granularity**: few enough waypoints to avoid PR churn, yet small and cohesive enough that each diff is effortless to review and merge independently

**Parallelization rules**:

- **Design a wide, shallow DAG (fan-out → converge):** Prefer parallel tracks branching from a thin foundation over long serial chains; converge tracks in a short integration waypoint only when they must be wired together.
- **Front-load shared unlockers:** Put shared contracts, DTOs/OpenAPI specs, port interfaces, shared fakes/test harnesses, and route/DI shells into the foundation waypoint so downstream tracks (e.g., Backend, Frontend, independent adapters) can start immediately without waiting on each other.
- **Add only true code dependencies:** Draw `A --> B` only when `B` needs `A`'s implementation or edits the same code. Never chain waypoints just because they execute sequentially at runtime (e.g., pipeline stages or UI flows communicating through contracts/artifacts already defined in the foundation).
- **Minimize file contention across parallel tracks:** Scope parallel waypoints to disjoint modules, adapters, or components so concurrent branches merge cleanly without conflicts.

**Granularity & slicing rules**:

- **Aim for reviewable PR-sized slices:** Roughly **1–3 waypoints** for small features, **3–6** for medium features, and **5–8** for large multi-layer features — go higher only when the feature spans genuinely independent subsystems.
- **Merge micro-waypoints:** Combine tightly coupled work that is trivial alone, edits the same files, or is clearer reviewed together (e.g., a small provider + its thin step wrapper, or a page view + its local filter bar). Avoid single-helper or boilerplate-only splits that multiply review overhead.
- **Split overloaded waypoints:** Split when a waypoint mixes distinct reading modes (e.g., infra plumbing + complex domain logic + UI), bundles independent capabilities that could run in parallel, or outgrows a single focused review pass.
- **Waypoint roles:**
  - **Foundation / Scaffolding Waypoint:** Land new modules, contracts, DTOs, ports, and shared fakes first when multiple tracks depend on them (skip for small 1–3 waypoint features).
  - **Tidy-first Waypoint:** Land backward-compatible changes to existing interfaces first (optional params, deprecations).
  - **Parallel Feature / Capability Waypoints:** Each delivers one coherent, self-contained slice (an adapter, pipeline stage, endpoint group, or UI flow) testable in isolation via contracts and fakes.
  - **Integration / Rollout Waypoint (optional):** Converges parallel tracks (e.g., orchestrator wiring, cross-layer hookup, or menu/feature-flag rollout).

Include a Mermaid `flowchart` of waypoint dependencies when there are 3+ waypoints or parallel tracks (use `subgraph` for layers/tracks like Backend/Frontend when helpful; skip the graph for 1–2 simple linear waypoints). Draft the proposed list as checkboxes for user review, briefly noting which tracks can run in parallel:

```markdown
- [ ] Waypoint #1 — Scaffold Cart component, repository contract, and test files.
- [ ] Waypoint #2 — Display cart items from repository.
```

Write the Waypoint Plan to disk and ask the user to review and confirm both the granularity and parallelization there.

### 7. Waypoint Linking

After the user confirms the Waypoint Plan:

1. Under `# Waypoint Plan`, add a `## 🚧 Waypoint #N — {waypoint_title}` heading for each confirmed waypoint. **Never wrap waypoints in `<details>` blocks** — live progress must stay visible and downstream Charted Coding skills parse these headings directly.
2. Under each waypoint heading, add `### Tasks` and `### Testing Strategy`.
3. Under `### Tasks`, write concise `- [ ]` checkboxes describing only that waypoint's concrete scaffolding, wiring, or behavior delta. **Reference `# Design` contracts, tables, and diagrams by name instead of duplicating them.** (If a small snippet is strictly local to one waypoint and absent from `# Design`, include it here — folded in `<details>` if lengthy — without duplicating it as a checkbox.)
4. Move every scenario from the temporary top-level `# Testing Strategy` into its waypoint's `### Testing Strategy` as `#### 🚧 {test_title}` (keeping test titles lower case and bullet steps intact).
5. Verify no scenario from `# Testing Strategy` was left unassigned and every feature waypoint has tests covering its behavior tasks.
6. Remove the now-empty top-level `# Testing Strategy` section and the draft waypoint checkbox list (keep the dependency diagram if present, and keep `# Design` intact).
7. Do **not** add secondary status tables or duplicate progress counters outside `## 🚧`, `#### 🚧`, and `- [ ]` — downstream `charted-green` updates only those markers.

### 8. Alternatives Considered (optional)

Ask: _Did we consider other approaches? Why were they rejected?_

Omit this section if no meaningful alternatives were weighed. When comparing multiple choices, prefer a concise **decision table** over bolded paragraphs:

```markdown
| Decision | Chosen | Rejected | Why |
|---|---|---|---|
| Search matching | Case-insensitive substring | Regex search | Simpler, predictable, no escaping edge cases |
```

### 9. Kitchen Sink (optional)

Ask: _Anything else — open questions, risks, infra prerequisites, or future ideas?_

Omit this section if nothing remains. Group items under short subheadings (`## Open Questions`, `## Risks`, `## Future Plans`, etc.) as needed.

## Final Verification

Before finishing, review the file on disk (it should already be assembled incrementally):

- Waypoint Linking is complete (no leftover top-level `# Testing Strategy` or draft waypoint list; waypoints are not wrapped in `<details>`).
- Waypoint Plan maximizes safe parallelization (no artificial serial chains; shared contracts/fakes front-loaded) with balanced, PR-reviewable granularity.
- No duplication between `# Design` and `# Waypoint Plan`, and no paragraph-length bullets.
- Every diagram is small, omits unnecessary unchanged clutter, and uses the orange/green color convention accurately (valid Mermaid syntax for flowcharts vs. sequence diagrams).
- Verbose contracts or pseudo-code in `# Design` are folded cleanly in `<details>` with blank lines around inner code blocks, written in the repo's language.
- Show the user the final file path.

## Template

> Sections and building blocks marked `(optional)` are included only when they add clarity for the feature.

````markdown
# Goals

- {outcome_or_need_1}

# Non-Goals

- {out_of_scope_1}

# Desired Behavior

- [ ] {behavior_1}
- [ ] {behavior_2}

# Design

- {high_level_responsibility_or_invariant_1}
- {high_level_responsibility_or_invariant_2}

<!-- Include only the subsections below that fit the feature -->

## {API / Pipeline / Storage Table} (optional)

| Column A | Column B | Column C |
|---|---|---|
| … | … | … |

## {Scoped Diagram Title} (optional — split into multiple small diagrams when needed)

```mermaid
{colored_small_flowchart_or_sequence_diagram}
```

## Contracts & Logic (optional — in the repo's language)

{1–2 line summary of the contracts/algorithms below.}

<details>
<summary>{Descriptive label, e.g. Contracts & matching logic}</summary>

```{repo_lang}
{models_interfaces_or_pseudo_code}
```

</details>

# Waypoint Plan

```mermaid
{optional_waypoint_dependency_diagram}
```

## 🚧 Waypoint #1 — {waypoint_title}

### Tasks

- [ ] {concise_wiring_or_behavior_task_referencing_Design}

### Testing Strategy

#### 🚧 {lower_case_test_title}

- {step_1}
- {step_2}

# Alternatives Considered

| Decision | Chosen | Rejected | Why |
|---|---|---|---|
| {decision} | {chosen} | {rejected} | {rationale} |

# Kitchen Sink

## Open Questions

- {question}

## Future Plans

- {future_idea}
````

## Additional Resources

- For a complete example, see [resources/example-design-doc.md](resources/example-design-doc.md)
