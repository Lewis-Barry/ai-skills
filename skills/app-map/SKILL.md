---
name: app-map
description: Generate, refresh or audit APP_MAP.md from source and set up project instructions for ongoing maintenance. Use when asked to map a codebase, document where features live, or keep an app map current.
---

# App map

Help a contributor go from a feature they recognise to the exact file, symbol, state owner and other callers a change could affect.

## Scope

- **`$app-map`** creates or reconciles the full map and sets up ongoing maintenance. Work at the requested project root, defaulting to the repository root. Use `APP_MAP.md`. Reuse an established map and its path, including different casing, to avoid duplicates.
- **`$app-map update`** patches the affected rows and their cross-references. Use the requested feature, files or diff. Include staged, unstaged and relevant new files when reviewing working changes. Search for both old and new names after moves. If the scope is unclear, reconcile the full map. If the map is missing, run setup.
- **`$app-map check`** is read-only. Compare the map and maintenance instructions with the current source, reporting omissions, stale claims and broken references with evidence. Check the full scope unless the user limits it.

Preserve useful hand-written notes, local conventions and unrelated edits. Limit writes to the map and project guidance unless asked otherwise. Respect requests for map-only output. Leave application code, hooks and CI alone.

## Build the inventory

1. Read project instructions and manifests. Identify maintained packages, entry points and runtime boundaries. In a monorepo group by app or package and include shared code once. Skip generated output, vendor trees and secrets.
2. Enumerate actual entry points from routers, filesystem routing rules, command registrations, public exports, handlers, jobs or equivalent declarations. Resolve nested paths, prefixes, aliases and dynamic segments. Include distinct modes of the same screen and secondary surfaces such as dialogs.
3. Follow each entry to its implementation, state owner, reads and writes. Trace named clients to the actual operation, including method and path where applicable. Distinguish external dependencies from handlers implemented here.
4. Search back from shared symbols to their direct consumers across the project, including aliases, re-exports, wrappers and lazy imports. Distinguish direct use from parent screens. Check registrations before calling anything unused. Flag unresolved dynamic references explicitly.

## Write for lookup

Start with a brief guide to searching by feature, route or symbol and following links. State shared conventions once. Use compact Markdown tables with these sections, adapting names to the project and omitting inapplicable sections.

| Section | Information to capture |
|---|---|
| Page or entry directory | Route, command, trigger or public API · linked file and symbol · user-facing purpose · key components · data sources · state and change zones |
| Reusable components and modules | Symbol · linked definition · Used By · purpose · owned state, inputs or side effects |
| State, logic and services | Stores, hooks, shared logic, clients, endpoint families, persistence and startup wiring · where each lives · who calls it |
| Dependencies and conventions | Verified patterns that affect edits, notable exceptions and relevant test locations or commands |

Give every entry a searchable row. For a CLI, library or backend, use command handlers, exports or endpoint operations as the primary rows. For a small single-file project, link named functions or sections within that file.

**State and change zones** should answer “where would I make this change?” Name the handlers, branches and subcomponents that own distinct behaviours. Explain what is stored or derived, what refreshes after a write and where a mode differs from the common pattern. For example, a calendar row might say “`WeekGrid` positions overlapping bookings via `assignLanes`. Agenda view uses `AgendaList`. `saveBooking` refetches the week.”

Use clickable paths relative to the map, with exact casing. Prefer stable symbol names. Add verified start-line links for hard-to-find zones in large files. Escape table delimiters. Record current behaviour only. Mark uncertainty with what remains to verify.

## Keep it current

For setup, create or extend the project's `AGENTS.md`. Also update existing independent agent guides such as `CLAUDE.md` and `.github/copilot-instructions.md` where needed. Check imports and symlinks to avoid duplicate rules. Leave generated files and targets outside the project untouched. Adapt the following block to the actual map path and merge with equivalent instructions in place. Keep it useful even without this skill installed.

```md
## App map

- Before editing a feature, search `APP_MAP.md` for its name, route or symbol. Read the relevant rows and verify them against source.
- Before finishing, compare your changes with the map. In the same change, update affected rows for added, renamed, moved or removed entry points, components, data sources, state owners, behaviour branches and conventions.
- When a shared dependency changes, check its callers. When a caller changes, update the dependency’s Used By list too. Remove obsolete references and verify links and symbols. Skip edits for line shifts alone or when the map remains accurate.
```

Put a short same-change reminder in the map itself. On repeat runs, leave accurate guidance and unchanged rows intact.

## Verify

Compare the inventory against the map in both directions, including removed entries. Check local links, named definitions and consumer lists. Trace a shared dependency from each direction and a representative change through its state and data flow. For a scoped update, check the affected entries and their neighbours. Fix discrepancies in write modes. Report coverage, guidance files changed and any unresolved gaps. Distinguish instructions for future agents from automated enforcement.
