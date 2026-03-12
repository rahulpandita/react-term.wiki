The `@react-term/core` package contains the platform-agnostic terminal engine: the SharedArrayBuffer-backed cell grid, scroll buffer management, and the VT100/ANSI state machine. All other packages depend on it.

Source: [`packages/core/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/core/src)

## Component Relationships

```mermaid
flowchart LR
  VTParser -->|writes cells| CG["CellGrid"]
  VTParser -->|manages| BS["BufferSet"]
  BS -->|normal buffer| B1["Buffer (normal)"]
  BS -->|alternate buffer| B2["Buffer (alternate)"]
  B1 --> CG
  B2 --> CG2["CellGrid"]
```

## CellGrid

[`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is the low-level terminal display buffer. It allocates a single contiguous `SharedArrayBuffer` (or plain `ArrayBuffer` when SAB is unavailable) with a compact 2×Uint32 layout per cell:

| Word | Bits | Field |
|------|------|-------|
| Word 0 | 0–20 | Unicode codepoint |
| Word 0 | 21 | `fg-is-rgb` flag |
| Word 0 | 22 | `bg-is-rgb` flag |
| Word 0 | 23–30 | fg palette index |
| Word 1 | 0–7 | bg palette index |
| Word 1 | 8 | bold |
| Word 1 | 9 | italic |
| Word 1 | 10 | underline |
| Word 1 | 11 | strikethrough |
| Word 1 | 12–13 | underline style |
| Word 1 | 14 | inverse |
| Word 1 | 15 | wide character |

The same buffer also holds:
- **`dirtyRows`** — `Int32Array` of `rows` elements; set atomically by the parser, cleared by the renderer after each frame.
- **`rgbColors`** — `Uint32Array[512]` for storing truecolor (RGB) values.
- **`cursorData`** — `Int32Array[4]` holding `[row, col, visible, style]`, written atomically so render workers can read cursor state without message passing.

**Key methods:**

| Method | Description |
|--------|-------------|
| `setCell(row, col, codepoint, fgIndex, bgIndex, attrs, fgIsRGB?, bgIsRGB?)` | Write a cell |
| `getCodepoint(row, col)` | Read the Unicode codepoint |
| `markDirty(row)` / `clearDirty(row)` / `isDirty(row)` | Dirty row tracking with `Atomics` |
| `setCursor(row, col, visible, style)` | Write cursor state atomically |
| `getCursor()` | Read cursor state |
| `copyRow(row)` / `pasteRow(row, src)` | Bulk row copy for scroll operations |
| `clearRow(row)` | Fill a row with spaces and default attributes |
| `extractText(grid, startRow, startCol, endRow, endCol)` | Extract selected text |

## Buffer and BufferSet

[`Buffer`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) wraps a `CellGrid` and adds cursor state, scroll region boundaries (`scrollTop`/`scrollBottom`), and tab stop management.

[`BufferSet`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) manages the two-buffer model:

| Member | Description |
|--------|-------------|
| `normal` | Primary screen buffer |
| `alternate` | Alternate screen (activated by `\x1b[?1049h`) |
| `active` | Reference to whichever buffer is currently active |
| `scrollback` | Array of `Uint32Array` rows pushed when the normal buffer scrolls up |
| `maxScrollback` | Maximum scrollback lines (default: 5000) |
| `activateAlternate()` | Switch to alternate buffer and clear it |
| `activateNormal()` | Switch back to normal buffer |
| `scrollUpWithHistory()` | Scroll up, pushing the top line into scrollback |

## VTParser

[`VTParser`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/parser/index.ts) implements the Paul Williams VT100/ANSI state machine using a pre-computed 14×256 lookup table (`TABLE` in [`states.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/parser/states.ts)).

**Supported sequences:**
- SGR attributes: bold, dim, italic, underline, strikethrough, inverse, hidden; 16-color, 256-color, and RGB (`38;2;r;g;b`) fg/bg
- Cursor movement: CUP, CUF, CUB, CUD, CUU, CNL, CPL, CHA, VPA, HPA
- Erase: ED, EL
- Scroll: SU, SD, DCH, ICH, DL, IL
- Alternate buffer: DECSET/DECRST 1049
- Cursor visibility/style: DECTCEM, cursor shape OSC
- Mouse tracking: modes 9, 1000, 1002, 1003 with SGR encoding (mode 1006)
- OSC 0/1/2: window title changes
- Application cursor keys (DECCKM), application keypad mode
- Bracketed paste mode (mode 2004)
- DECSC / DECRC cursor save/restore
- UTF-8 multi-byte decoding

**Key API:**

```ts
const parser = new VTParser(bufferSet);
parser.setTitleChangeCallback((title) => console.log('Title:', title));
parser.write(bytes); // Feed raw bytes from PTY/WebSocket
```

## Exported Types

From [`packages/core/src/types.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/types.ts):

| Type | Description |
|------|-------------|
| `CursorState` | `{ row, col, visible, style, wrapPending }` |
| `TerminalOptions` | `{ cols, rows, scrollback, theme? }` |
| `Theme` | Full 16-color ANSI palette + cursor/selection colors |
| `SelectionState` | `{ anchor, focus }` for text selection |
| `DirtyState` | `NONE \| PARTIAL \| FULL` enum |
| `DEFAULT_THEME` | VS Code Dark+ inspired default theme |
