# Data Model — Family Tree Webapp

## Design principles

- **Single source of truth.** All state lives in one `AppState` object. No derived data is stored — it is computed at render time.
- **Flat collections.** Persons, relations, and groups are stored as flat arrays (or maps keyed by UUID). No nesting.
- **Local-first.** The canonical store is `localStorage`. The JSON export is a snapshot of `AppState`.
- **Version field on root.** Every save file carries a `version` string. Future migrations compare against it.

---

## Entities

### `Person`

Represents a single individual as a graph node.

```ts
type Person = {
  id: string; // UUID v4, generated on creation
  name: string; // Required. Display name.
  birth_year: number | null;
  tags: string[]; // Free-form strings, e.g. ["paternal", "Indonesia"]
  group_ids: string[]; // IDs of groups this person belongs to
  position: {
    // Last known canvas position; used to restore layout
    x: number;
    y: number;
  } | null;
  created_at: string; // ISO 8601
  updated_at: string; // ISO 8601
};
```

**Constraints:**

- `name` must be non-empty.
- `group_ids` contains only IDs that exist in `AppState.groups`.
- `position` may be null if the person has never been laid out.

---

### `Relation`

Represents a typed edge between two persons.

```ts
type RelationType = "parent" | "spouse" | "sibling";

type Relation = {
  id: string; // UUID v4
  source_id: string; // ID of Person
  target_id: string; // ID of Person
  type: RelationType;
  label: string | null; // Optional override for the edge label
  created_at: string;
};
```

**Constraints:**

- `source_id !== target_id` (no self-relations).
- No duplicate `(source_id, target_id, type)` triple.
- `source_id` and `target_id` must both exist in `AppState.persons`.
- When a Person is deleted, all Relations referencing that person are also deleted.

**Directionality note:**
`parent` is directional: `source_id` is the parent, `target_id` is the child. `spouse` and `sibling` are treated as symmetric — the UI should render them without an arrowhead. The data layer does not enforce or deduplicate symmetric entries; the UI layer resolves display.

---

### `Group`

Represents a named collection of persons, rendered as a coloured boundary on the graph.

```ts
type Group = {
  id: string; // UUID v4
  name: string; // Required. Display name.
  color: string; // Hex colour string, e.g. "#4A90D9"
  tags: string[];
  member_ids: string[]; // IDs of Persons in this group
  created_at: string;
  updated_at: string;
};
```

**Constraints:**

- `name` must be non-empty.
- `member_ids` contains only IDs that exist in `AppState.persons`.
- Groups can overlap freely — a person can be in zero or more groups.
- When a Person is deleted, their ID is removed from all `group.member_ids`.
- When a Group is deleted, persons are not deleted (only the group boundary disappears).

---

### `AppState` (root)

The complete serialisable state of the application. This is what gets written to `localStorage` and exported as JSON.

```ts
type AppState = {
  version: string; // Semver string, e.g. "1.0.0". Increment on breaking schema change.
  persons: Person[];
  relations: Relation[];
  groups: Group[];
  ui: {
    viewport: {
      x: number; // Pan offset
      y: number;
      zoom: number; // 1.0 = 100%
    };
    active_tag_filters: string[];
    filter_mode: "AND" | "OR";
  };
};
```

**Notes:**

- `ui` state is saved so the user returns to the same viewport on reload.
- `active_tag_filters` filters both persons and groups simultaneously.
- No derived data (e.g. adjacency lists, computed group boundaries) is stored. These are computed at runtime.

---

## Storage

### localStorage key

```
family-tree-v1
```

The full `AppState` JSON is stored under this key. On app load:

1. Read `localStorage["family-tree-v1"]`.
2. If absent, initialise with an empty `AppState` at the current version.
3. If present, check `state.version`. If it differs from the current app version, run the appropriate migration before use.

### Export format

The JSON export is the raw `AppState` object, pretty-printed with 2-space indentation. Suggested filename: `family-tree-YYYY-MM-DD.json`.

---

## Migration strategy

When the schema changes in a breaking way:

1. Increment the `version` field in the app constants.
2. Write a migration function `migrate_v1_to_v2(state)` that transforms the old shape to the new one.
3. On load, detect the version and run migrations in sequence before handing state to the store.

Example skeleton:

```ts
function loadState(): AppState {
  const raw = localStorage.getItem("family-tree-v1");
  if (!raw) return emptyState();

  let state = JSON.parse(raw);

  if (state.version === "1.0.0") state = migrate_v1_to_v2(state);
  // add future migrations here

  return state;
}
```

---

_Last updated: 24/03/2026_
_Status: Draft_
