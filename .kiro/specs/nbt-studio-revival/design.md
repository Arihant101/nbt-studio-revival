# NBT Studio Revival — Design

> Authored specification for the NBT Studio Revival project (Kiroween 2026).
> This document describes the architecture and how the requirements are
> implemented. It is a human-written spec, not tool-generated output.

## Stack

React 19 + TypeScript (strict) + Vite, Zustand v5 for state, Tailwind CSS v4 for
styling. Vitest for tests. No backend — the app is a static single-page app
deployed on Vercel.

## Tag model (`src/nbt/types.ts`)

The authoritative model; every layer uses it rather than a parallel
representation.

- `TagType` ids: `End=0, Byte=1, Short=2, Int=3, Long=4, Float=5, Double=6,
  ByteArray=7, String=8, List=9, Compound=10, IntArray=11, LongArray=12`.
- `Tag` is a discriminated union keyed by `type`:
  - Byte / Short / Int / Float / Double → `{ value: number }`
  - Long → `{ value: bigint }`
  - String → `{ value: string }`
  - ByteArray → `Int8Array`, IntArray → `Int32Array`, LongArray → `BigInt64Array`
  - List → `{ elementType: TagType, value: Tag[] }`
  - Compound → `{ value: Map<string, Tag> }`
- `NbtDocument = { name: string, root: Compound, compression: 'none' | 'gzip' }`.

## Binary codec (`src/nbt/binary.ts`)

- A custom big-endian reader/writer over a `DataView` (Node NBT libraries depend
  on `Buffer`/`zlib` and don't run in the browser).
- `parseBinary(bytes)` detects the `1f 8b` gzip magic, inflates via
  `DecompressionStream` when present, reads the named root Compound, and records
  `compression` on the resulting `NbtDocument`.
- `serializeBinary(doc)` re-applies `doc.compression` (gzipping via
  `CompressionStream` when `'gzip'`), so a file imported gzipped exports gzipped.
- Strings use standard UTF-8 via `TextEncoder`/`TextDecoder` (correct except
  embedded NUL and non-BMP characters); full Modified UTF-8 is a documented TODO.

## SNBT codec (`src/nbt/snbt.ts`)

- `parseSnbt(text)` is a recursive-descent parser returning a bare `Tag`. It
  handles the typed-array containers, the numeric suffixes (case-insensitive;
  bare decimal = double), and quoted/unquoted strings, and throws on malformed
  input with an `at position N` character offset.
- `serializeSnbt(tag)` is a deterministic pretty-printer; whole-valued doubles
  carry a `d` suffix so they don't read back as ints, and values that would
  otherwise reparse as numbers are quoted.

## Edit core (`src/nbt/edit.ts`)

A pure, immutable, path-addressed module — no React, independently unit-tested.

- `NbtPath = readonly (string | number)[]`: a string step indexes a Compound's
  Map by key, a number step indexes a List's array by position, `[]` is the root.
- Functions: `getIn`, `setValueIn`, `renameIn`, `addIn`, `removeIn`, `moveIn`.
  A single `updateAt` primitive copies only the containers along the mutated
  path (structural sharing), so React/Zustand detect changes by reference.
- `removeIn` returns a **`RemovalRecord`** `{ removed, parentPath, key?, index? }`
  capturing where a tag was, which is what powers the Graveyard undo.
- Validation is enforced here and surfaced as thrown errors (integer ranges,
  list element-type homogeneity, rename-to-existing-key, out-of-range index,
  removing the root). Because it throws *before* building a new tree, a caught
  error leaves the document uncorrupted.

## Store (`src/store/useNbtStore.ts`, `useThemeStore.ts`)

- `useNbtStore` holds `fileName`, `doc`, and the edit actions `setValue`,
  `rename`, `add`, `remove`, `move` — thin wrappers that call the edit core and
  set a new `doc`/`root` reference. It also holds the spooky-feature state:
  the **graveyard** list (each entry is a `RemovalRecord` plus a stable id) with
  a `resurrect(id)` action, and a **dirty** set of path ids for haunted
  tracking, cleared by `markExported()` (called on a successful export) and by
  `load`/`clear`.
- `useThemeStore` persists the `dark` / `spooky` theme.

## UI components (`src/tree/`, `src/App.tsx`)

- `NbtTree` — collapsible, keyboard-navigable tree following a WAI-ARIA tree
  subset (`role=tree/treeitem/group`, roving tabindex, arrow keys, Enter/Space).
  Each node knows its real `NbtPath`; nodes expose both a display path and an
  injective `data-nbt-path-json` identity.
- `EditableLeafValue` — inline value editing per type, committing via the store.
- `StructureControls` — add / remove / rename / reorder controls.
- `Graveyard` — the deleted-tags panel; "Deleted (undo)" in dark, tombstones in
  spooky, with keyboard-accessible Resurrect buttons.
- `tagDisplay` — the single source for each type's sigil, label, and color
  (colors constrained to the semantic token utilities, so raw hex is a type
  error).
- `searchMatch` — pure `computeMatches(root, query)` returning match + ancestor
  id sets, matching both keys and values.

## Import / export

- `src/import/importFile.ts` — a DOM-free helper. Format detection order:
  gzip magic `1f 8b` → extension hint (`.snbt` vs `.nbt`/`.dat`) → byte sniff
  (leading `0x0a` Compound-root byte ⇒ binary, first non-whitespace `{` ⇒ SNBT).
  SNBT is wrapped into an `NbtDocument` only after narrowing the root to a
  Compound. `src/import/parseErrorLocation.ts` extracts the SNBT
  `at position N` offset for the "cursed file" surface.
- `src/export/exportFile.ts` + `download.ts` — a pure helper returns
  `{ fileName, data, mimeType }` (binary keeps compression via
  `serializeBinary`; SNBT via `serializeSnbt(doc.root)`); a thin trigger builds
  a Blob + object URL and clicks a temporary anchor.

## Spooky features

- **Graveyard = undo:** `remove` pushes the `RemovalRecord`; `resurrect`
  re-inserts via the edit core at the original slot (List index, or Compound key
  then move back to the original ordinal), after checking the original parent
  still exists; otherwise it surfaces a themed error and leaves the doc
  unchanged.
- **Haunted tags:** a dirty set of path ids is marked on edits and cleared on a
  successful export. List dirty ids are remapped across a reorder so the
  indicator follows the correct element.
- **Séance search:** `computeMatches` drives highlight + ancestor expansion; the
  query is view-local and clearable.
- **Cursed file:** import errors keep the parser message and add the located
  character position; a crack marker appears in spooky mode.

## Theming

`data-theme` on `<html>` selects a block of semantic CSS variables in
`src/index.css`; Tailwind v4 exposes them as `bg-*`/`text-*`/`border-*`
utilities. Components use only these tokens. Animations (`.nbt-caret`,
`.nbt-haunted`, `.nbt-crack`, `.nbt-lantern`) are declared only inside
`@media (prefers-reduced-motion: no-preference)`, each with a static fallback.

## Testing

Vitest. Pure logic (codecs, edit core, import/export/search helpers, store) runs
in the node environment; React components run under jsdom
(`@testing-library/react`). The suite includes round-trip fixtures
(`src/nbt/fixtures/level.dat`, a gzip NBT sample) asserting every tag type
survives parse → serialize → parse. The project currently has **185 passing
tests**.
