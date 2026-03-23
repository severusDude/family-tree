# Feature Spec — Family Tree Webapp

## How to use this document

Every feature idea lives in one of three columns. Before implementing anything, confirm it is in **Must have**. If an idea comes up mid-development, add it to **Nice to have** and keep working — do not implement it in the same session unless v1 is already complete.

The **Explicitly out** column is a veto list. If something is there, the answer is no, not "maybe later in this sprint".

---

## Features

### Nodes (people)

| Must have (v1)                                       | Nice to have (post-v1)  | Explicitly out                 |
| ---------------------------------------------------- | ----------------------- | ------------------------------ |
| Add a person with name + optional birth year         | Profile photo           | Full biography page            |
| Edit a person's name and birth year                  | Notes / free-text field | Document / certificate uploads |
| Delete a person (and cascade-remove their relations) | Death date              | Duplicate detection            |
| Display person as a clickable node on the graph      | Gender field            | Medical history                |

---

### Relations (edges)

| Must have (v1)                                                          | Nice to have (post-v1)                    | Explicitly out                                |
| ----------------------------------------------------------------------- | ----------------------------------------- | --------------------------------------------- |
| Set a typed relation between two persons: `parent`, `spouse`, `sibling` | Custom relation types defined by user     | Relation timelines (e.g. "married 1990–2005") |
| Display relation as a labelled edge on the graph                        | Relation notes                            | Divorce / remarriage tracking in v1           |
| Delete a relation                                                       | Directionality toggle (mutual vs one-way) | Confidence / source citations                 |
| Prevent duplicate (source, target, type) pairs                          |                                           |                                               |

---

### Graph display

| Must have (v1)                                       | Nice to have (post-v1)                                         | Explicitly out                       |
| ---------------------------------------------------- | -------------------------------------------------------------- | ------------------------------------ |
| Render all persons as nodes and relations as edges   | Alternative layout modes (vertical tree, radial, hierarchical) | 3D graph                             |
| Force-directed or dagre layout with auto-positioning | Layout presets saved per-view                                  | Animated transitions between layouts |
| Pan and zoom the canvas                              | Minimap overview                                               | AR / VR rendering                    |
| Click a node to open its detail panel                | Keyboard navigation through nodes                              |                                      |
| Highlight a node's direct connections on hover       | Path-finding between two nodes                                 |                                      |

---

### Groups

| Must have (v1)                                              | Nice to have (post-v1)                                      | Explicitly out                 |
| ----------------------------------------------------------- | ----------------------------------------------------------- | ------------------------------ |
| Create a named group with a display colour                  | Overlapping groups rendered with union/intersection shading | Nested group hierarchies in v1 |
| Assign / remove persons from a group                        | Group notes                                                 | Auto-grouping by shared tags   |
| Render group as a coloured boundary around its member nodes | Rename and recolour groups                                  |                                |
| Delete a group (members are not deleted)                    |                                                             |                                |

---

### Tags

| Must have (v1)                                             | Nice to have (post-v1)      | Explicitly out             |
| ---------------------------------------------------------- | --------------------------- | -------------------------- |
| Tag any person or group with free-form strings             | Tag colour coding           | Auto-tagging               |
| Remove tags from any person or group                       | Tag hierarchy / parent tags | Cross-entity tag analytics |
| Filter the graph view by one or more tags (AND or OR mode) | Saved filter presets        |                            |
| Show active filters clearly in the UI                      |                             |                            |

---

### Persistence

| Must have (v1)                                    | Nice to have (post-v1)                      | Explicitly out                  |
| ------------------------------------------------- | ------------------------------------------- | ------------------------------- |
| Auto-save state to `localStorage` on every change | Cloud sync (e.g. Google Drive)              | Real-time collaborative editing |
| Export full state as a `.json` file               | Auto-backup on export (versioned filenames) | Server-side database            |
| Import a `.json` file to restore state            | Merge two JSON files                        | GEDCOM import/export            |

---

### UI shell

| Must have (v1)                                       | Nice to have (post-v1)          | Explicitly out            |
| ---------------------------------------------------- | ------------------------------- | ------------------------- |
| Sidebar panel: person list, group list, tag filter   | Collapsible / resizable sidebar | Multiple open panels      |
| Detail drawer: view + edit a person or group         | Command palette (⌘K)            | Mobile layout             |
| Toolbar: add person, add relation, add group, export | Undo / redo                     | Theming / dark mode in v1 |

---

## Scope change process

If a new feature idea comes up:

1. Add it to the appropriate **Nice to have** row.
2. Note the date and a one-sentence reason.
3. Do **not** implement it in the current session.
4. Review the nice-to-have list only when v1 is shipped.

---

_Last updated: 24/03/2026_
_Status: Draft_
