# Project Brief — Family Tree Webapp

## One-liner

A personal webapp to visualise and explore family relationships as an interactive graph, where people are nodes, relations are edges, and groups can organise them into overlapping family units.

## Problem

Family trees stored in static tools (photos, spreadsheets, genealogy software) are hard to navigate, hard to filter, and hard to share informally. This project builds a personal, local-first graph view that makes it easy to see connections, tag members, and group them into family branches.

## Primary user

One person (the owner). No multi-user, no auth, no sharing in v1.

## Core value

- See the whole family as a connected graph at a glance
- Navigate relationships quickly by clicking through nodes
- Filter the view by tags (e.g. "paternal", "deceased", "Indonesia")
- Group people into named family units (e.g. "Santoso household") that can overlap

## What this is NOT

- Not a genealogy research tool (no GEDCOM, no sources/citations)
- Not a social network (no comments, no collaboration)
- Not a document archive (no photo albums, no biography pages)
- Not a mobile app (desktop browser is fine)
- Not multi-user in v1

## Success criteria for v1

- [ ] Can add 50+ people without the graph becoming unusable
- [ ] Can set parent/spouse/sibling relations between any two people
- [ ] Can create groups and assign people to multiple groups
- [ ] Can tag people and groups, and filter the view by one or more tags
- [ ] Data persists across page reloads (local storage or file export)
- [ ] Can export and import a JSON file as a backup

---

_Last updated: 24/03/2026_

_Status: Draft_
