The [`@react-term/core`](https://github.com/rahulpandita/react-term/tree/main/packages/core) package provides the foundational data structures and VT parsing logic. It has no DOM dependency and can run in any JavaScript environment — browser main thread, Web Worker, or Node.js.

## CellGrid

[`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is a compact, typed-array-backed cell store. When `SharedArrayBuffer` is available and the page is cross-origin isolated, it allocates a `SharedArrayBuffer` so the same memory can be read by the render worker without copying.

### Cell Packing Format

Each cell occupies exactly **2 × `Uint32`** (8 bytes):

| Word | Bits | Field |
|------|------|-------|
| Word 0 | 0–20 | Unicode codepoint |
| Word 0 | 21 | Foreground is RGB (`fgIsRGB`) |
| Word 0 | 22 | Background is RGB (`bgIsRGB`) |
| Word 0 | 23–30 | Foreground palette index (8-bit) |
| Word 0 | 31 | Reserved |
| Word 1 | 0–7 | Background palette index (8-bit) |
| Word 1 | 8 | Bold |
| Word 1 | 9 | Italic |
| Word 1 | 10 | Underline |
| Word 1 | 11 | Strikethrough |
| Word 1 | 12–13 | Underline style |
| Word 1 | 14 | Inverse |
| Word 1 | 15 | Wide character |
| Word 1 | 16–31 | Reserved |

### Dirty Row Tracking

The `dirtyRows` field is an `Int32Array` with one entry per row. When SAB mode is active, writes use `Atomics.store` and reads use `Atomics.load`, enabling lock-free communication between the parser worker and the render worker.

### RGB Color Storage

A 512-entry `Uint32Array` (`rgbColors`) holds extended RGB colors referenced by cells that have `fgIsRGB` or `bgIsRGB` set. This separates palette-indexed and direct-RGB colors without expanding the per-cell footprint.

### Cursor Data

A 4-element `Int32Array` (`cursorData`) at the end of the SAB stores the cursor position, visibility, and style. Both the parser worker and render worker can read this atomically.

```mermaid
classDiagram
  class CellGrid {
    +cols: number
    +rows: number
    +data: Uint32Array
    +dirtyRows: Int32Array
    +rgbColors: Uint32Array
    +cursorData: Int32Array
    +isShared: boolean
    +setCell()
    +markDirty()
    +setCursor()
    +getCursor()
    +extractText()
  }
  class Buffer {
    +grid: CellGrid
    +cursor: CursorState
    +scrollTop: number
    +scrollBottom: number
    +tabStops: Set
    +scrollUp()
    +scrollDown()
    +saveCursor()
    +restoreCursor()
  }
  class BufferSet {
    +normal: Buffer
    +alternate: Buffer
    +active: Buffer
    +scrollback: Uint32Array[]
    +activateAlternate()
    +activateNormal()
    +scrollUpWithHistory()
  }
  class VTParser {
    +write(data: Uint8Array)
  }
  Buffer --> CellGrid
  BufferSet --> Buffer
  VTParser --> BufferSet
```

## Buffer and BufferSet

[`Buffer`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) wraps a `CellGrid` and adds terminal state:

- **Scroll region** — `scrollTop` and `scrollBottom` define the active scroll region for `scrollUp()` and `scrollDown()`
- **Tab stops** — default every 8 columns; individually settable via `tabStops: Set(number)`
- **Cursor save/restore** — `saveCursor()` / `restoreCursor()` implement DECSC/DECRC

[`BufferSet`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) holds the normal and alternate buffers, manages the active pointer, and maintains a scrollback ring (default 5000 lines):

- `activateAlternate()` — switch to alternate screen (clears it on entry)
- `activateNormal()` — switch back to normal screen
- `scrollUpWithHistory()` — pushes the top line into scrollback when the normal buffer scrolls

## VTParser

[`VTParser`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/parser/index.ts) implements a table-driven VT100/ANSI state machine based on Paul Williams's state chart. A pre-computed 14×256 lookup table maps `(state, byte)` pairs to `(action, nextState)` tuples for O(1) dispatch per byte.

Supported escape sequences include:

- **SGR** — 16-color, 256-color, and 24-bit RGB foreground/background; bold, italic, underline, strikethrough, inverse
- **Cursor control** — CUP, CUF, CUB, CUU, CUD, CNL, CPL, HPA, VPA, ED, EL, DCH, ICH, SU, SD
- **Scroll regions** — DECSTBM
- **Alternate buffer** — DECSET/DECRST 1049 (alternate screen), 25 (cursor visibility)
- **Window title** — OSC 0/2
- **Tab handling** — HT, CHT, TBC

## Exported Types

| Type | Description |
|------|-------------|
| `CursorState` | `{ row, col, visible, style: 'block'\|'underline'\|'bar', wrapPending }` |
| `TerminalOptions` | `{ cols, rows, scrollback, theme? }` |
| `Theme` | Full 16-color ANSI palette + cursor/selection colors |
| `DirtyState` | `NONE=0`, `PARTIAL=1`, `FULL=2` |
| `SelectionState` | `{ anchor, focus }` cell coordinates |
| `SelectionRange` | `{ startRow, startCol, endRow, endCol }` |

The `DEFAULT_THEME` export provides VS Code Dark+ colors as the baseline theme.
