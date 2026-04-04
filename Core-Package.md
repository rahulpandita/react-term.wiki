The [`@next_term/core`](https://github.com/rahulpandita/react-term/tree/main/packages/core) package provides the terminal emulation primitives: a SharedArrayBuffer-backed cell grid, buffer management, and a full VT100/ANSI parser.

## Component Relationships

```mermaid
classDiagram
  direction LR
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
    +rotateUp()
    +getCursor()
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
  }
  class VTParser {
    +kittyFlags: number
    +mouseProtocol: MouseProtocol
    +bracketedPasteMode: boolean
    +syncedOutput: boolean
    +parse()
    +setOsc52Callback()
    +setOsc4Callback()
    +setOsc7Callback()
    +setOsc133Callback()
  }
  Buffer --> CellGrid
  BufferSet --> Buffer
  VTParser --> BufferSet
```

## CellGrid

[`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is the central data structure. It allocates a single `SharedArrayBuffer` (or `ArrayBuffer` fallback) that holds all cell, cursor, and color data in a contiguous layout that can be shared across Web Workers without copying.

**Cell packing** — each cell occupies two `Uint32` words:

| Bits | Word 0 | Word 1 |
|------|--------|--------|
| 0–20 | Unicode codepoint | — |
| 21 | fg-is-RGB flag | — |
| 22 | bg-is-RGB flag | — |
| 23–30 | fg palette index | — |
| 0–7 | — | bg palette index |
| 8–15 | — | attribute flags (bold, italic, underline, strikethrough, inverse, wide…) |

**Dirty tracking** — `markDirty(row)` uses `Atomics.store` when the buffer is shared, ensuring visibility across workers. The render worker checks `Atomics.load` on each frame and only redraws changed rows.

**Circular scroll buffer** — a single `rowOffsetData[0]` integer acts as the rotation offset. Full-screen scrolling is O(1): `rotateUp()` increments this offset rather than copying row data.

**Cursor in SAB** — four `Int32` values (`row`, `col`, `visible`, `style`) are stored in the shared buffer so the render worker can read cursor position atomically without a message round-trip.

## Buffer and BufferSet

[`Buffer`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) wraps a `CellGrid` with terminal cursor state, scroll region boundaries (`scrollTop`/`scrollBottom`), and tab stop management. It implements `scrollUp()` / `scrollDown()` using either O(1) rotation (full-screen) or `copyWithin` (partial scroll regions).

[`BufferSet`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) holds the normal and alternate screen buffers. `activateAlternate()` switches to the alternate buffer (clearing it), and `activateNormal()` switches back — a VT sequence pair used by editors like vim and tmux. The normal buffer accumulates scrollback lines up to `maxScrollback` (default 5000).

## VTParser

[`VTParser`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/parser/index.ts) implements the Paul Williams VT state machine using a pre-computed `14×256` lookup table. All parsing state is maintained in pre-allocated typed arrays to minimize GC pressure in hot parse paths.

**Supported OSC sequences:**

| OSC | Purpose |
|-----|---------|
| 0/1/2 | Window/icon title change |
| 4 | Indexed color palette set/query |
| 7 | Current working directory (URI) |
| 8 | Hyperlinks (OSC 8) |
| 10/11/12 | Dynamic foreground/background/cursor color set/query |
| 52 | Clipboard access (read/write) |
| 104 | Reset palette entry |
| 133 | Shell integration (prompt/command markers) |

**DCS sequences:**
- Generic DCS handler via `setDcsCallback()` — `finalByte`, `params`, `intermediate`, `data`
- tmux passthrough — `ESC P tmux; ... ESC \\` sequences are unescaped and dispatched via `setDcsTmuxCallback()`

**Kitty keyboard protocol** — flags are a bitmask:

| Bit | Flag | Effect |
|-----|------|--------|
| 1 | Disambiguate | Use `CSI u` for ambiguous keys |
| 2 | Report event types | Press/repeat/release modifier on CSI |
| 4 | Alternate keys | Include shifted/base codepoints |
| 8 | All keys as escapes | Report all printable keys as CSI sequences |
| 16 | Associated text | Include Unicode text with CSI sequences |

The flags stack is managed with `CSI > u` (push) and `CSI < u` (pop), matching the xterm/Kitty spec.

## Exported Types

| Type | Description |
|------|-------------|
| `CursorState` | `{ row, col, visible, style, wrapPending }` |
| `TerminalOptions` | `{ cols, rows, scrollback, theme? }` |
| `Theme` | Full 20-color terminal theme (foreground, background, cursor, 16 ANSI colors) |
| `DirtyState` | Enum: `NONE`, `PARTIAL`, `FULL` |
| `SelectionState` | `{ anchor, focus }` cell coordinates |
| `SelectionRange` | `{ startRow, startCol, endRow, endCol }` |

The package also exports `extractText()` for pulling text from a `CellGrid` selection range, and `normalizeSelection()` for handling backwards selections.
