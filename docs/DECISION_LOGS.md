# Decision Log — Family Tree Webapp

A running record of significant decisions: what was decided, why, and what was explicitly rejected. Update this whenever a non-obvious choice is made.

---

## Format

```
### YYYY-MM-DD — Short title
**Decision:** What was decided.
**Reason:** Why.
**Rejected alternatives:** What else was considered and why it lost.
```

---

## Log

### — — React Flow chosen over D3 and Cytoscape

**Decision:** Use `@xyflow/react` as the graph rendering library.
**Reason:** React Flow nodes are native React components — the entire person detail panel can live inside a node if needed. It handles pan, zoom, drag, and selection out of the box. D3 requires building all interaction primitives manually. Cytoscape's React wrapper is unofficial and awkward.
**Rejected alternatives:** D3 (too low-level for this use case), Cytoscape.js (poor React DX), Sigma.js (canvas-based, overkill unless performance becomes a problem at 500+ nodes).

---

### — — Zustand over Redux and Context

**Decision:** Use Zustand with the `persist` middleware for all app state.
**Reason:** Redux is too much ceremony for a single-user tool. React Context causes broad re-renders — a problem when node positions update on every drag frame. Zustand allows isolated slice subscriptions and has a `persist` middleware that writes to localStorage automatically.
**Rejected alternatives:** Redux Toolkit (overkill), React Context (re-render cost), Jotai (similar to Zustand, no strong preference — Zustand chosen for familiarity).

---

### — — localStorage over IndexedDB and a local server

**Decision:** Use `localStorage` as the persistence layer.
**Reason:** A 500-person family tree serialised as JSON is well under 1 MB. localStorage is synchronous, requires no async wrappers, and works identically in all browsers. IndexedDB adds async complexity for no benefit at this scale.
**Rejected alternatives:** IndexedDB (async, more complex, same tradeoffs as localStorage until 5 MB+), SQLite via Electron (massive scope increase — makes this a desktop app project), server + database (out of scope for a local-first personal tool).

---

### — — Groups store member_ids (not persons storing group_ids)

**Decision:** The canonical membership list lives on the `Group` entity (`group.member_ids: string[]`). `Person.group_ids` is a derived convenience field that mirrors this.
**Reason:** Groups feel semantically like the container. Adding or removing someone from a group is an edit to the group, not an edit to the person. This makes group operations (list all members, render boundary) a single lookup.
**Rejected alternatives:** Membership stored only on Person (requires scanning all persons to find group members — awkward for group rendering), separate join table (overkill for JSON storage with no query layer).

> **Note:** Because both `group.member_ids` and `person.group_ids` exist, the store must keep them in sync. Any action that modifies group membership must update both sides atomically. Document this in the store implementation.

---

### — — No auth, no backend in v1

**Decision:** The app is entirely client-side. There is no login, no server, and no database.
**Reason:** The primary user is one person. Adding auth multiplies complexity (session handling, token storage, API routes) with zero user benefit at this scale.
**Rejected alternatives:** Next.js API routes + Postgres (correct architecture for a multi-user tool; wrong for this), Supabase (same — out of scope), Firebase (same).

---

### — — No dark mode in v1

**Decision:** Ship v1 in light mode only. Dark mode deferred to post-v1.
**Reason:** Theming doubles the number of colour decisions to test. v1 is about functionality, not polish.
**Rejected alternatives:** Tailwind dark mode from the start (fine technically, just not the priority — add to nice-to-have list).

---

_Last updated: 24/03/2026_
