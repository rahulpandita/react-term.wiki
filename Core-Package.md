The `@next_term/core` package ([`packages/core/`](https://github.com/rahulpandita/react-term/tree/main/packages/core)) contains the shared data structures and VT parser used by all render targets.

## Component Relationships

```mermaid
classDiagram
  class CellGrid {
    +cols: number
    +rows: number
    +data: Uint32Array
    +dirtyRows: Int32Array
    +cursorData: Int32Array
    +rowOffsetData: Int32Array
    +isShared: boolean
    +constructor(cols, rows, existingBuffer?)
    +setCell(row, col, cp, fg, bg, attrs)
    +markDirty(row)
    +isDirty(row): boolean
    +clearDirty(row)
    +rotateUp(n)
    +rotateDown(n)
    +setCursor(row, col, visible, style)
    +getCursor()
    +getBuffer()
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
    +parse(data: Uint8Array)
    +resize(cols, rows)
  }
  BufferSet "1" *-- "2" Buffer
  Buffer "1" *-- "1" CellGrid
  VTParser --> BufferSet : writes to
```

## CellGrid

[`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is the low-level cell storage layer. It allocates a contiguous `SharedArrayBuffer` (or `ArrayBuffer` when SAB is unavailable) and exposes typed array views over it.

### Buffer Layout

Each cell occupies **2 × `uint32`** (8 bytes):

| Word | Bits | Field |
|------|------|-------|
| Word 0 | 0–20 | Unicode codepoint |
| Word 0 | 21 | `fg-is-rgb` flag |
| Word 0 | 22 | `bg-is-rgb` flag |
| Word 0 | 23–30 | Foreground palette index |
| Word 0 | 31 | Dirty flag (legacy; row-level dirty used in practice) |
| Word 1 | 0–7 | Background palette index |
| Word 1 | 8 | Bold |
| Word 1 | 9 | Italic |
| Word 1 | 10 | Underline |
| Word 1 | 11 | Strikethrough |
| Word 1 | 12–13 | Underline style |
| Word 1 | 14 | Inverse |
| Word 1 | 15 | Wide character |

The full SAB layout is: `[cell data][dirty rows][rgb colors (512)][cursor data (4)][row offset (1)]`.

### Constructor

```ts
new CellGrid(cols: number, rows: number, existingBuffer?: SharedArrayBuffer)
```

When `existingBuffer` is provided, the constructor creates typed array views over the **existing** SAB instead of allocating a new one. This is how the parser worker shares the same memory as the main thread — the main thread creates the `CellGrid` and sends its `SharedArrayBuffer` to the worker, which constructs its own `CellGrid` over the same memory.

### Dirty Row Tracking

`markDirty(row)` uses `Atomics.store` when the buffer is shared, making dirty signaling safe across workers without locks. Renderers call `isDirty(row)` to skip unchanged rows and `clearDirty(row)` after rendering.

### Circular Buffer

Full-screen scroll rotates `rowOffsetData[0]` rather than copying cell data. `physicalRow(r)` maps a logical row to its physical position in the ring:

```ts
physicalRow(row: number): number {
  const sum = row + this.rowOffsetData[0];
  return sum >= this.rows ? sum - this.rows : sum;
}
```

### Cursor in SAB

`setCursor(row, col, visible, style)` writes cursor state into `cursorData` using `Atomics.store`, so render workers can read the cursor position atomically without message passing.

## Buffer

[`Buffer`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) wraps a `CellGrid` with higher-level terminal state:

- **Scroll region** (`scrollTop`, `scrollBottom`) — `scrollUp()` and `scrollDown()` use O(1) rotation for full-screen scrolls and `copyWithin` for partial scroll regions
- **Tab stops** — default 8-column interval with `nextTabStop` / `prevTabStop`
- **Cursor save/restore** — `DECSC` / `DECRC` support via `saveCursor()` / `restoreCursor()`
- **Wrap pending** — `cursor.wrapPending` defers wrap to next character write

## BufferSet

[`BufferSet`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) manages the normal and alternate screen buffers:

```ts
new BufferSet(
  cols: number,
  rows: number,
  maxScrollback = 5000,
  sharedBuffer?: SharedArrayBuffer,   // SAB for normal screen
  sharedAltBuffer?: SharedArrayBuffer // SAB for alternate screen
)
```

When SABs are provided, both `Buffer` instances are constructed over the shared memory. This is essential for alternate-screen applications (vim, top, htop) — without sharing the alternate buffer SAB, fullscreen apps render blank in worker mode.

**Scrollback**: `scrollUpWithHistory()` pushes the evicted top row (`copyRow(0)`) into `scrollback: Uint32Array[]` before rotating the buffer. The array is capped at `maxScrollback` lines.

**Alternate buffer**: `activateAlternate()` clears the alternate grid and resets cursor/scroll region. `activateNormal()` switches back without clearing.

## VTParser

[`VTParser`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/parser/index.ts) implements the Paul Williams VT state machine using a pre-computed 14×256 lookup table. It writes parsed cell data and cursor updates directly into a `BufferSet`.

### Supported OSC Sequences

| OSC | Purpose |
|-----|---------|
| 4 | Set indexed-colour palette entry |
| 7 | Working-directory reporting |
| 8 | Hyperlinks |
| 10/11/12 | Dynamic foreground / background / cursor color query and set |
| 52 | Clipboard access |
| 104 | Reset indexed-colour palette |
| 133 | Shell integration (FinalTerm / iTerm2) |

### Kitty Keyboard Protocol

The parser handles push/pop stack, progressive enhancement flags (1 = disambiguate, 2 = event types, 4 = alternate keys, 8 = all keys, 16 = associated text) and generates CSI-u sequences for key events.

## Exported Types

| Type | Description |
|------|-------------|
| `CursorState` | `{ row, col, visible, style, wrapPending }` |
| `Theme` | 20-color palette (foreground, background, cursor, cursorAccent, selection, 16 ANSI) |
| `TerminalOptions` | `{ cols, rows, scrollback, theme? }` |
| `DirtyState` | `NONE / PARTIAL / FULL` enum |
| `SelectionRange` | `{ startRow, startCol, endRow, endCol }` |

The default theme is VS Code Dark.
