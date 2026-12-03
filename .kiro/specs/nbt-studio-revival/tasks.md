# NBT Studio Revival — Tasks

> Authored implementation plan for the NBT Studio Revival project (Kiroween
> 2026). The tasks are listed in the order they were built. All are complete and
> merged to `main`; each landed as its own reviewed pull request.

| # | Task | Status |
|---|------|--------|
| 1 | **Binary NBT parser + serializer** — big-endian `DataView` codec; gzip detection/round-trip via `DecompressionStream`/`CompressionStream`; all tag types; compression remembered for faithful export. | ✅ Done |
| 2 | **SNBT parser + pretty-printer** — recursive-descent parser and deterministic serializer; number suffixes, typed arrays, quoted/unquoted strings. | ✅ Done |
| 3 | **Round-trip tests** — every tag type survives parse → serialize → parse for both binary and SNBT. *(Delivered within tasks 1 and 2.)* | ✅ Done |
| 4 | **Edit actions (Zustand)** — pure, path-based immutable edit core (`setValue`, `rename`, `add`, `remove`, `move` keyed by `NbtPath`); `remove` returns a `RemovalRecord`. | ✅ Done |
| 5 | **Tree view** — collapsible, keyboard-navigable tree with per-type sigils, driven by the `tagDisplay` helper. | ✅ Done |
| 6 | **Inline editing** — edit leaf values in place with per-type validation (bigint Long; typed-array element lists), committing through the store. | ✅ Done |
| 7 | **Add / remove / rename / reorder** — structure-editing controls wired to the store actions. | ✅ Done |
| 8 | **Import** — file picker + drag-and-drop; format detection (gzip magic → extension → byte sniff); failed import leaves the current document intact. | ✅ Done |
| 9 | **Export** — download as binary `.nbt` (keeping original compression) or `.snbt` text. | ✅ Done |
| 10 | **Spooky-mode features** — Graveyard undo, haunted unsaved-edit indicators (cleared on export), séance search, cursed parse-error locations, and distinct type sigils. | ✅ Done |
| 11 | **Polish** — WAI-ARIA tree keyboard navigation, empty/error-state consistency, a `prefers-reduced-motion` + WCAG AA audit, and a fix so haunted indicators follow List elements across a reorder. | ✅ Done |

**Status:** all 11 tasks complete. The app is feature-complete against the
spec, with 185 passing tests, and is deployed as a static site.
