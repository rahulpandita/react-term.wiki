The `@react-term/core` package provides the terminal data model: the SharedArrayBuffer-backed cell grid, the VT100/ANSI parser state machine, and the buffer management layer. It has no browser or React Native dependencies.

Source: [`packages/core/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/core/src)

## Component Relationships

```mermaid
classDiagram
  class BufferSet {
    +normal: Buffer
    +alternate: Buffer
    +active: Buffer
    +scrollback: Uint32Array[]
    +activateAlternate()
    +activateNormal()
    +scrollUpWithHistory()
  }
  class Buffer {
    +grid: CellGrid
    +cursor: CursorState
    +scrollTop: number
    +scrollBottom: number
    +tabStops: Set
    +saveCursor()
    +restoreCursor()
    +scrollUp()
    +scrollDown()
  }
  class CellGrid {
    +cols: number
    +rows: number
    +data: Uint32Array
    +dirtyRows: Int32Array
    +cursorData: Int32Array
    +isShared: boolean
    +setCell()
    +markDirty()
    +rotateUp()
    +rotateDown()
  }
  class VTParser {
    +write(bytes)
  }
  BufferSet o-- Buffer
  Buffer o-- CellGrid
  VTParser --> BufferSet
```

## CellGrid

[`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is the central data structure shared between the parser worker and the render worker via `SharedArrayBuffer`.

### Cell Packing

Each cell occupies two `Uint32` words (`CELL_SIZE = 2`):

| Bits | Word | Field |
|------|------|-------|
| 0–20 | 0 | Unicode codepoint |
| 21 | 0 | Foreground is RGB |
| 22 | 0 | Background is RGB |
| 23–30 | 0 | Foreground palette index |
| 0–7 | 1 | Background palette index |
| 8 | 1 | Bold |
| 9 | 1 | Italic |
| 10 | 1 | Underline |
| 11 | 1 | Strikethrough |
| 14 | 1 | Inverse |
| 15 | 1 | Wide character |

### Circular Row Buffer

Scrolling rotates `rowOffsetData[0]` rather than copying rows. Logical row `r` maps to physical row `(r + rowOffset) % rows`. Full-screen scroll is O(1).

### Dirty Rows

Dirty flags are stored as `Int32Array` so `Atomics` can be used for lock-free cross-worker signaling. `markDirty(row)` uses `Atomics.store`; `isDirty(row)` uses `Atomics.load`.

### Cursor Data

The cursor is stored in the SAB at `cursorData`: `[row, col, visible, style]`. `setCursor()` and `getCursor()` use `Atomics` when the buffer is shared, allowing render workers to read cursor state without main-thread involvement.

### Key Methods

| Method | Description |
|--------|-------------|
| `setCell(row, col, cp, fg, bg, attrs, fgIsRGB, bgIsRGB)` | Write a single cell |
| `markDirty(row)` / `clearDirty(row)` | Atomic dirty flag management |
| `markDirtyRange(from, to)` | Bulk dirty marking with release fence |
| `rotateUp(n)` / `rotateDown(n)` | O(1) circular buffer scroll |
| `copyRow(row)` / `pasteRow(row, src)` | Row copy for scrollback |
| `setCursor(row, col, visible, style)` | Write cursor to SAB |
| `extractText(grid, startRow, startCol, endRow, endCol)` | Text selection extraction |

## Buffer

[`Buffer`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) wraps a `CellGrid` with cursor state and scroll-region management.

- **`cursor`** — `CursorState` (row, col, visible, style, wrapPending)
- **`scrollTop` / `scrollBottom`** — scroll region boundaries (0-based)
- **`tabStops`** — `Set(number)` of custom tab stop columns; defaults to every 8 columns
- **`saveCursor()` / `restoreCursor()`** — DECSC/DECRC cursor save and restore
- **`scrollUp()` / `scrollDown()`** — scroll the active scroll region, using O(1) rotation for full-screen scroll and `copyWithin` for partial scroll regions

## BufferSet

`BufferSet` manages the normal and alternate screen buffers:

- **`normal`** — primary screen with scrollback
- **`alternate`** — full-screen apps (vim, htop); cleared on activation
- **`active`** — reference to whichever is currently active
- **`scrollback`** — array of `Uint32Array` rows, capped at `maxScrollback` (default 5000)
- **`activateAlternate()` / `activateNormal()`** — switch between screens
- **`scrollUpWithHistory()`** — scroll up, pushing the top row into scrollback when on the normal buffer

## VTParser

[`VTParser`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/parser/index.ts) implements the Paul Williams VT100/ANSI state machine with a pre-computed 14×256 lookup table.

Supported sequences include:
- SGR: 16-color, 256-color, and RGB foreground/background; bold, italic, underline, strikethrough, inverse
- Cursor control: absolute/relative positioning, save/restore (DECSC/DECRC), cursor visibility
- Scroll regions: DECSTBM
- Alternate buffer: `\x1b[?1049h` / `\x1b[?1049l`
- Erase: ED, EL (line and screen erase)
- DEC private modes: application cursor keys, autowrap
- OSC: title change (`OSC 0`), hyperlinks

## Types

[`packages/core/src/types.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/types.ts) exports the shared type definitions:

```ts
interface CursorState {
  row: number;
  col: number;
  visible: boolean;
  style: 'block' | 'underline' | 'bar';
  wrapPending: boolean;
}

interface TerminalOptions {
  cols: number;
  rows: number;
  scrollback: number;
  theme?: Theme;
}

interface Theme {
  foreground: string;
  background: string;
  cursor: string;
  cursorAccent: string;
  selectionBackground: string;
  // 16 ANSI colors: black, red, green, yellow, blue, magenta, cyan, white
  // and their bright variants
}

enum DirtyState { NONE = 0, PARTIAL = 1, FULL = 2 }
```

The default theme (`DEFAULT_THEME`) uses VS Code Dark+ colors.
