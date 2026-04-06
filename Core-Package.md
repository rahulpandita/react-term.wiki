The `@next_term/core` package provides the fundamental data structures for the terminal: the SharedArrayBuffer-backed cell grid, buffer management, VT parser, and shared types. It has no browser or React dependencies and runs in any JavaScript environment including Web Workers.

Source: [`packages/core/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/core/src)

## CellGrid

[`packages/core/src/cell-grid.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts)

`CellGrid` is the central data structure. It stores terminal cells in a flat `Uint32Array` backed by either a `SharedArrayBuffer` (when cross-origin isolation is active) or a plain `ArrayBuffer`.

**Cell packing — 2 × Uint32 per cell:**

| Word | Contents |
|------|----------|
| Word 0 | Attribute flags in bits 0–7; color index in bits 8–23; RGB flag in bit 24 |
| Word 1 | Unicode codepoint |

**Key properties and methods:**

| Member | Description |
|--------|-------------|
| `cols`, `rows` | Grid dimensions |
| `data` | `Uint32Array` view of the cell buffer |
| `dirtyRows` | `Int32Array` dirty-row bitmap; non-zero means the row needs repainting |
| `rgbColors` | Packed RGB storage for 256 foreground + 256 background true-color values |
| `cursorData` | SAB-shared cursor position and state |
| `isShared` | `true` when backed by `SharedArrayBuffer` |
| `setCell(row, col, cp, attrs, colorIdx, isRGB)` | Write one cell |
| `markDirty(row)` | Mark a logical row as modified |
| `rotateUp(n)` | Circular-scroll `n` rows in O(1) (advances the row-offset pointer) |
| `extractText(row)` | Read the visible text of a row as a string |
| `normalizeSelection(sel)` | Normalize a selection range to start ≤ end order |

The grid uses a **circular buffer** layout. `rotateUp` advances an internal row-offset without copying data; renderers map logical row numbers to physical buffer positions using this offset.

## Buffer and BufferSet

[`packages/core/src/buffer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts)

`Buffer` wraps a `CellGrid` with scroll region, tab stops, and cursor save/restore state.

| Method | Description |
|--------|-------------|
| `scrollUp(n)` / `scrollDown(n)` | Scroll content within the scroll region (O(1) via `rotateUp` or `copyWithin`) |
| `saveCursor()` / `restoreCursor()` | Save and restore cursor position and attributes |

`BufferSet` manages two `Buffer` instances — normal and alternate — plus scrollback history:

| Property / Method | Description |
|-------------------|-------------|
| `active` | Currently active buffer (normal or alternate) |
| `activateAlternate()` | Switch to the alternate screen (cleared before activation) |
| `activateNormal()` | Restore the normal screen |
| `pushScrollback(row)` | Append a row to the scrollback ring buffer |

## VTParser

[`packages/core/src/parser/index.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/parser/index.ts)

`VTParser` implements the VT100/ANSI state machine. It writes parsed output directly into the active `Buffer`.

**Supported escape sequences:**

- **SGR** — 16-color, 256-color (CSI 38;5;n), and 24-bit RGB (CSI 38;2;r;g;b) fore/background
- **Cursor control** — CUP, CUF, CUB, CUU, CUD, HVP, SCP/RCP, DECSC/DECRC
- **Scroll regions** — DECSTBM
- **Alternate screen** — DECSET/DECRST 1049
- **Synchronized output** — DEC mode 2026
- **Kitty keyboard protocol** — disambiguation flags 1/2/4/8/16
- **Bracketed paste** — injection-safe marker stripping

**OSC callbacks:**

| OSC | Description |
|-----|-------------|
| OSC 4 / 104 | Indexed-colour palette set / reset |
| OSC 7 | Working-directory reporting |
| OSC 8 | Hyperlinks |
| OSC 10 / 11 / 12 | Dynamic fg/bg/cursor color query and set |
| OSC 52 | Clipboard read/write |
| OSC 133 | Shell integration (prompt / command markers) |

**DCS** — device control strings with tmux passthrough support.

## Types

[`packages/core/src/types.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/types.ts)

| Type | Fields |
|------|--------|
| `CursorState` | `row`, `col`, `visible`, `style` (`block`/`bar`/`underline`), `wrapPending` |
| `TerminalOptions` | `cols`, `rows`, `scrollback`, `theme?` |
| `Theme` | 20 color slots: `fg`, `bg`, `cursor`, `cursorAccent`, `selection`, plus 16 ANSI colors |
| `SelectionRange` | `startRow`, `startCol`, `endRow`, `endCol` |
| `DirtyState` | `NONE` / `PARTIAL` / `FULL` |

`DEFAULT_THEME` ships with VS Code Dark colors.

## Component Relationships

```mermaid
classDiagram
  VTParser --> Buffer : writes cells
  Buffer --> CellGrid : owns
  BufferSet --> Buffer : normal + alternate
  BufferSet --> CellGrid : scrollback
  class CellGrid {
    +SharedArrayBuffer data
    +Int32Array dirtyRows
    +markDirty(row)
    +rotateUp(n)
  }
  class Buffer {
    +scrollUp(n)
    +saveCursor()
    +restoreCursor()
  }
  class BufferSet {
    +active Buffer
    +activateAlternate()
    +activateNormal()
  }
  class VTParser {
    +write(data)
    +resize(cols, rows)
  }
```
