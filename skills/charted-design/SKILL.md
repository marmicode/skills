---
name: charted-design
description: Interviews the user section by section to collaboratively produce design documents. Use when creating a design doc, starting feature design, or when the user invokes the design command.
---

# Collaborative Design Document

## Goal

Interview the user section by section to produce a design document. Use AskUserQuestion tool if available.
IMPORTANT: Write the current state to the resolved design docs folder after each section (see **Design Docs Location** below).
The design doc file on disk is the primary deliverable.
Adapt the interview to feature complexity.

## Writing Style

Apply these rules to the **design doc output only** (not to this skill file):

- Prefer short bullet sentences over paragraphs.
- One idea per bullet; keep lines roughly screen-width (~150 chars).
- Use this style when proposing draft content during the interview and in the final assembled doc.

## Design Docs Location

Before writing anything, resolve where design documents live in this workspace:

- **Root**: `design-docs/` at the workspace root
- **Subfolder**: e.g. `contributing/design-docs/`, `docs/design/`, or other project-specific paths
- **Monorepo**: multiple projects may each have their own folder (e.g. `apps/web/design-docs/`, `packages/core/design-docs/`)

**How to resolve**:

1. Search for existing design doc folders (directories named `design-docs`, or numbered files like `001-*.md`)
2. If the user specifies a project or path, use that
3. If exactly one clear location exists, use it
4. If multiple candidates or none found, **ask the user** which folder to use before writing anything

Once resolved, use that folder for the rest of the session.

## Output File

- **Path**: the resolved design docs folder (see above)
- **Name**: `NNN-short-kebab-title.md` — `NNN` is zero-padded (e.g. `001`, `002`)
- **Sequence**: List files in that folder and its subfolders (e.g. `archived/`), take highest number, increment. Empty folder → start at `001`
- **Title**: Derive short kebab-case title from the feature description (ask user first)

## Interview Process

For **each section**:

1. Explain the section and what information is needed
2. Ask targeted questions to gather it
3. **Write the draft section to the design doc file immediately** — update the file on disk, not just chat
4. Tell the user the file path and which section was updated; ask them to review/edit the file and confirm or correct before moving on

If the user answers something that belongs to a later section, acknowledge it and say you'll add it when you reach that section.

## Section Order and Prompts

### 1. Goals

State **why** this work matters — user pain, business outcome, or opportunity. Focus on purpose, not the fix.

Ask: _Who has this problem? What pain or need do they have? Why does solving it matter now?_

**Write goals as outcomes and needs, not features or implementation:**

- Good: "Users lose time hunting through a large recipe catalog when planning meals."
- Bad: "Add a search input that filters recipes as the user types."

If the user describes a solution, reframe it into the underlying need before writing the section. Save features, UX, and technical approach for Desired Behavior and Design.

### 2. Non-Goals

Ask: _What is explicitly out of scope? What might people assume is included but is not?_

### 3. Desired Behavior

Ask: _Describe the user-visible behavior. What does the user see, click, or experience? Walk through the scenarios step by step._

Format each behavior as a checkbox:

```markdown
- [ ] User sees a search input and a list of rules below it.
- [ ] Typing in the search input filters the visible rules by name.
```

### 4. Design

Ask: _How should this be implemented at a high level? What components, services, or data structures are involved?_

#### 4a. Diagram

Produce a Mermaid `flowchart` of key components and interactions.

**Legend**:

- Square corners = Angular/React/Vue components or backend HTTP Controllers
- Round corners (i.e. `([xyz])`) = Services
- Arrows: `methodName({param1: Type1}): ReturnType`
- `[input1: Type1]` = Angular/React/Vue inputs/props or backend request/event parameters
- `(output1: Type1)` = Angular/React/Vue outputs/callbacks or backend response/events
- Use `<br>` in labels to avoid truncation
- Colors (blocks and arrows):
  - Default (unstyled) = existing unchanged
  - Orange = existing, changed
  - Green = new

**Color styling** (add at the bottom of the flowchart when applicable; omit unchanged blocks and arrows):

```
  classDef changed fill:#fed7aa,stroke:#ea580c,color:#000
  classDef added fill:#bbf7d0,stroke:#16a34a,color:#000

  class ExistingChangedBlock changed
  class NewBlockA,NewBlockB added

  linkStyle 0,1 stroke:#16a34a,stroke-width:2px
  linkStyle 2 stroke:#ea580c,stroke-width:2px
```

Use 0-based arrow indices in `linkStyle` matching the declaration order of arrows in the diagram.

Write the diagram to the design doc file and ask the user to review it there.

#### 4b. Implementation Details

Ask: _Any algorithms, edge cases, or conventions?_ Leave empty if nothing to add.

Prefer a code snippet over a checkbox. Snippet a type, interface, or signature only when it does not exist yet, is non-obvious, or is substantially changed. Put non-obvious behavior in JSDoc. Omit JSDoc when the signature already says it. Skip obvious existing code and small edits.

Use a checkbox only when the detail cannot be expressed as a type, interface, or signature (wiring, sequencing, registration).

Do **not** add waypoint numbers yet — that happens after the Waypoint Plan (see Waypoint Linking below).

````markdown
```ts
/**
 * Empty cart returns `[]`, never null.
 * Does not create a cart.
 */
interface CartRepository {
  getItems(): CartItem[];
}
```

- [ ] Cart reads items with `inject(CartRepository)`.
- [ ] Register `CartRepository` in the cart feature providers.
````

### 5. Testing Strategy

Ask: _For each component or unit from the design, what behaviors are important to test?_

Format: grouped by component (`##`), each test scenario as a `###` heading with lower-case test titles (e.g. `### displays cart items`) and plain bullet steps underneath. Do **not** add `🚧` markers or waypoint numbers yet — scenarios will be moved under their waypoint during Waypoint Linking below.

**Example**:

```markdown
## Cart component

### displays cart items

- Arrange fake cart repository to return 3 items: keyboard, mouse, monitor.
- Mount `Cart` component.
- Assert 3 items displayed with labels: "Keyboard", "Mouse", "Monitor".
```

### 6. Waypoint Plan

Propose ordered, small, focused, incremental waypoints that:

- Never break existing behavior
- Are independently reviewable and mergeable
- Keep diffs focused

**Rules**:

- **Scaffolding Waypoint**: If many new files, put WIP scaffolding in its own waypoint
- **Tidy-first Waypoint**: If interfaces must change, do backward-compatible changes first (optional params, deprecations)
- **Feature Waypoints**: Each adds one slice of user-visible or testable functionality

Include a Mermaid `flowchart` of waypoint dependencies. List each waypoint as a checkbox:

```markdown
- [ ] Waypoint #1 — Scaffold Cart component, repository interface, and test files.
- [ ] Waypoint #2 — Display cart items from repository.
```

Write the Waypoint Plan to the design doc file and ask the user to review it there.

### 7. Waypoint Linking

After the user confirms the Waypoint Plan:

1. For each waypoint in the confirmed checkbox list, add a `## 🚧 Waypoint #N — {waypoint_title}` heading under `# Waypoint Plan` (do **not** wrap waypoints in `<details>` blocks).
2. Under each waypoint heading, add `### Tasks` and `### Testing Strategy` subsections.
3. Move each `Implementation Details` item into the `### Tasks` subsection of the waypoint it belongs to. Keep code snippets as code snippets — do not duplicate them as checkboxes.
4. Move each test scenario from the top-level `# Testing Strategy` into its waypoint's `### Testing Strategy` as `#### 🚧 {test_title}` (keeping test titles lower case).
5. Verify nothing from `Implementation Details` or the top-level `# Testing Strategy` was left unassigned.
6. Remove the now-empty `## Implementation Details` and top-level `# Testing Strategy` sections.
7. Remove the checkbox list from `# Waypoint Plan`; keep the dependency diagram.

### 8. Alternatives Considered

Ask: _Did we consider other approaches? Why were they rejected?_

### 9. Kitchen Sink

Ask: _Anything else — open questions, risks, future ideas?_ Leave empty if nothing.

## Final Step

Ensure all sections are present in the file, apply Waypoint Linking if not done yet, and show the user the final path. The doc should already exist on disk — this step is verification and cleanup, not first-time assembly.

## Template

> Note: `## Implementation Details` (under `# Design`) and top-level `# Testing Strategy` are used during the interview and removed in step 7 (Waypoint Linking) once all items are moved under their respective waypoint headings.

````markdown
# Goals

{goals}

# Non-Goals

{non_goals}

# Desired Behavior

- [ ] {behavior_1}
- [ ] {behavior_2}

# Design

{design}

## Diagram

```mermaid
{diagram}
```

# Waypoint Plan

```mermaid
{waypoint_dependency_diagram}
```

## 🚧 Waypoint #N — {waypoint_title}

### Tasks

```ts
/**
 * Empty cart returns `[]`, never null.
 */
interface CartRepository {
  getItems(): CartItem[];
}
```

- [ ] {task_that_cannot_be_a_snippet}

### Testing Strategy

#### 🚧 {test_title}

- {step_1}
- {step_2}

# Alternatives Considered

{alternatives}

# Kitchen Sink

{kitchen_sink}
````

## Additional Resources

- For a complete example, see [resources/example-design-doc.md](resources/example-design-doc.md)
