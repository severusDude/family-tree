# Milestones — Family Tree Webapp

## Guiding principle

Each milestone ends with something **runnable and usable**, even if incomplete. Never end a milestone with broken state. Each one is a shippable slice of v1.

Scope creep check: if a task is not listed here, it does not belong in the current milestone. Add it to `FEATURE_SPEC.md` (nice to have) and move on.

---

## Milestone 0 — Foundation

**Goal:** The project runs. Types are defined. Store is wired. Nothing visual yet.

Tasks:

- [x] Initialise Next.js project with TypeScript and Tailwind
- [ ] Install React Flow, Dagre, Zustand, shadcn/ui
- [ ] Define all types in `lib/types.ts` (Person, Relation, Group, AppState)
- [ ] Create Zustand store with `persist` middleware writing to localStorage
- [ ] Implement `loadState` with version check (no migration needed yet, just the skeleton)
- [ ] Implement `io.ts`: `exportJSON()` and `importJSON()` functions
- [ ] Seed the store with 3–4 hardcoded persons and 2 relations for development

**Done when:** `pnpm dev` runs, the store loads from localStorage, and the seed data is visible via React DevTools or a `console.log`.

---

## Milestone 1 — Graph canvas

**Goal:** Persons and relations are visible as an interactive graph.

Tasks:

- [ ] Build `GraphCanvas.tsx` wrapping React Flow
- [ ] Build `PersonNode.tsx`: shows name, birth year; clickable; highlights on hover
- [ ] Build `RelationEdge.tsx`: labelled with relation type; no arrowhead for spouse/sibling
- [ ] Wire React Flow nodes and edges from Zustand store
- [ ] Apply Dagre layout on initial render
- [ ] Pan and zoom work
- [ ] Clicking a node logs its ID to console (detail panel comes in M2)

**Done when:** The seed dataset is visible as a navigable graph with correct edge types. Pan and zoom work. Refreshing the page restores the graph.

---

## Milestone 2 — Add, edit, delete persons and relations

**Goal:** The graph is editable. No more hardcoded seed data needed.

Tasks:

- [ ] Toolbar: "Add person" button opens a modal (name + birth year)
- [ ] Toolbar: "Add relation" button — pick two persons from dropdowns, pick type, confirm
- [ ] Click a node → open `PersonPanel.tsx` in a drawer (view name, birth year, relations)
- [ ] Edit person: inline form in the panel, saves on submit
- [ ] Delete person: confirmation prompt; cascades to relations and group memberships
- [ ] Delete relation: button in PersonPanel listing their relations
- [ ] Node positions are saved to the store on drag-end

**Done when:** A user can build a real (non-seeded) family tree from scratch, and it persists across reloads.

---

## Milestone 3 — Groups

**Goal:** Persons can be organised into named groups with visual boundaries.

Tasks:

- [ ] `GroupPanel.tsx`: create group (name + colour picker)
- [ ] Assign / remove persons from a group via the panel
- [ ] Render group boundary as a coloured rounded rectangle behind member nodes in React Flow (use a custom background layer or React Flow's `Panel` with absolute positioning)
- [ ] Sidebar: group list with group colour indicator
- [ ] Delete group (members not affected)

**Done when:** Creating a group, assigning 3 people to it, and seeing a coloured boundary around those nodes on the graph.

---

## Milestone 4 — Tags and filtering

**Goal:** Persons and groups can be tagged, and the graph can be filtered by tags.

Tasks:

- [ ] Tag input on PersonPanel and GroupPanel (comma-separated or tag-chip input)
- [ ] Sidebar: tag filter panel — lists all tags in use, multi-select
- [ ] Filter mode toggle: AND vs OR
- [ ] When filters are active, hide non-matching nodes and their edges from the graph
- [ ] Active filters shown as dismissible chips in the toolbar or sidebar header

**Done when:** Tagging 5 people with "paternal" and filtering by that tag shows only those 5 and their connecting edges.

---

## Milestone 5 — Polish and ship v1

**Goal:** v1 is stable, usable for real data, and documented.

Tasks:

- [ ] Export button: downloads `family-tree-YYYY-MM-DD.json`
- [ ] Import button: uploads a JSON file, validates shape, replaces state (with confirmation prompt)
- [ ] Empty state: friendly prompt when the graph has no persons yet
- [ ] Error boundary around GraphCanvas
- [ ] Basic accessibility: keyboard-accessible modals and drawers (shadcn/ui handles most of this)
- [ ] README with setup instructions and a screenshot
- [ ] Final review of `FEATURE_SPEC.md`: move anything accidentally implemented to Must Have, move anything skipped to Nice Have with a note

**Done when:** You can hand the repo to someone else and they can run it, add their own family data, and export a backup.

---

## Post-v1 (do not touch until M5 is done)

Ideas from the nice-to-have column to revisit after v1 ships:

- Overlapping group rendering (union/intersection shading)
- Alternative graph layouts (radial, vertical tree)
- Profile photos on person nodes
- Custom relation types
- Undo / redo
- Path-finding between two nodes
- Tag colour coding

---

_Last updated: 24/03/2026_
_Status: Draft_
