# Tech Stack — Family Tree Webapp

## Stack summary

| Layer            | Choice                                | Reason                                                                                           |
| ---------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Framework        | Next.js (App Router)                  | Familiar; easy to deploy; file-based routing is fine for a single-page tool                      |
| Language         | TypeScript                            | Type safety on the data model pays off immediately                                               |
| Graph rendering  | React Flow (`@xyflow/react`)          | Purpose-built for interactive node-edge graphs; handles pan/zoom/layout/selection out of the box |
| Layout algorithm | Dagre (via `@dagrejs/dagre`)          | Good hierarchical layout for family trees; React Flow has a built-in integration                 |
| State management | Zustand                               | Minimal boilerplate; easy to subscribe to slices; serialises cleanly to JSON                     |
| Persistence      | localStorage (via Zustand middleware) | Zero infrastructure; enough for a single-user personal tool                                      |
| Styling          | Tailwind CSS                          | Already in the Next.js ecosystem; utility classes are fast for one-person projects               |
| UI components    | shadcn/ui                             | Unstyled-but-good components (dialogs, drawers, tooltips); no lock-in                            |
| Package manager  | pnpm                                  | Faster installs; no strong opinion, use whatever you prefer                                      |

---

## Key decisions and rationale

### React Flow over D3 or Cytoscape

D3 gives you full control but requires writing everything: zoom behaviour, node rendering, drag, selection. Cytoscape.js is powerful but its React integration is awkward. React Flow is a first-class React library: nodes are React components, edges are SVG, and it handles all the interaction primitives. The tradeoff is less control over the rendering pipeline, but that is acceptable here — the graph is the UI, not a data visualisation.

**Revisit if:** the graph needs to render 500+ nodes smoothly. React Flow's DOM-based approach can lag at scale. At that point, consider a canvas-based renderer like Sigma.js.

### Zustand over Redux or Context

Redux is overkill for a single-user local app. Context re-renders too broadly for frequent graph updates (node position changes on every drag). Zustand gives isolated subscriptions, middleware support, and a trivial `persist` middleware that handles localStorage serialisation automatically.

### localStorage over IndexedDB or a local server

IndexedDB can store more data but requires async reads everywhere. A local server (e.g. SQLite via Electron) adds significant complexity. The full state of a 500-person family tree as JSON is well under 1 MB — localStorage is fine. If it ever exceeds 5 MB, migrate to IndexedDB with the same JSON shape.

### Next.js App Router over plain Vite + React

This app is effectively a single-page tool — there is no server-side data fetching, no SSR benefit. Next.js is chosen purely because it is a familiar environment. If you prefer Vite, there is no architectural reason to use Next.js here. The entire app can live in a single route (`app/page.tsx`).

### No backend, no auth

Explicitly descoped. All data is local. If sharing becomes a need, the JSON export/import flow covers the simple case. A backend is a separate project.

---

## Recommended project structure

```
/
├── app/
│   └── page.tsx                  # Single route — mounts the app shell
├── components/
│   ├── graph/
│   │   ├── GraphCanvas.tsx       # React Flow wrapper
│   │   ├── PersonNode.tsx        # Custom node component
│   │   ├── RelationEdge.tsx      # Custom edge component
│   │   └── GroupBoundary.tsx     # Rendered as a React Flow background layer
│   ├── sidebar/
│   │   ├── Sidebar.tsx
│   │   ├── PersonList.tsx
│   │   ├── GroupList.tsx
│   │   └── TagFilter.tsx
│   └── panels/
│       ├── PersonPanel.tsx       # View + edit a person
│       └── GroupPanel.tsx        # View + edit a group
├── store/
│   ├── index.ts                  # Zustand store root
│   ├── personsSlice.ts
│   ├── relationsSlice.ts
│   ├── groupsSlice.ts
│   └── uiSlice.ts
├── lib/
│   ├── types.ts                  # AppState, Person, Relation, Group types
│   ├── migrations.ts             # Version migration functions
│   ├── layout.ts                 # Dagre layout helpers
│   └── io.ts                     # Export / import JSON helpers
└── docs/                         # This spec folder
```

---

## Dependencies to install

```bash
pnpm add @xyflow/react @dagrejs/dagre zustand
pnpm add -D @types/dagre
```

shadcn/ui is initialised separately via its CLI — follow the official setup for Next.js App Router.

---

## What to build first

Start with the store and types (`lib/types.ts` + `store/`), then the graph canvas with a hardcoded seed dataset, then the sidebar and panels. This order means you always have something visible to test against.

See `MILESTONES.md` for the full phased plan.

---

_Last updated: 24/03/2026_
_Status: Draft_
