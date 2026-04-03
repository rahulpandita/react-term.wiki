The `@next_term/core` package provides the foundational data structures and VT parsing logic shared across all react-term platform targets. Source: [`packages/core/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/core/src).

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
    +getCodepoint(row, col)
    +setCell(row, col, ...)
    +clear()
    +clearRow(row)
    +copyRow(src, dst)
  }
  class Buffer {
    +scrollTop: number
    +scrollBottom: number
    +tabStops: Set
    +savedCursor: CursorState
    +scrollUp(n)
    +scrollDown(n)
    +saveCursor()
    +restoreCursor()
  }
  class BufferSet {
    +active: Buffer
    +alternate: Buffer
    +scrollback: Buffer[]
    +switchToAlternate()
    +switchToNormal()
  }
  class VTParser {
    +kittyFlags: number
    +syncedOutput: boolean
    +write(data)
    +setOsc52Callback(fn)
    +setOsc4Callback(fn)
    +setOsc7Callback(fn)
    +setOsc8Callback(fn)
    +setOsc10Callback(fn)
    +setOsc133Callback(fn)
    +setDcsCallback(fn)
    +setKittyFlagsCallback(fn)
  }
  BufferSet "1" --> "2" Buffer
  VTParser --> BufferSet : writes cells
  VTParser --> CellGrid : writes via BufferSet
```

## CellGrid

[`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is the shared memory cell buffer. Each terminal cell occupies 2 × `Uint32` words:

**Word 0** encodes the character and foreground color:
- Bits 0–20: Unicode codepoint
- Bit 21: foreground color is RGB (true-color)
- Bit 22: background color is RGB (true-color)
- Bits 23–30: foreground palette index (when not RGB)
- Bit 31: dirty flag

**Word 1** encodes text attributes and background:
- Bits 0–7: background palette index
- Bit 8: bold
- Bit 9: italic
- Bit 10: underline
- Bit 11: strikethrough
- Bits 12–13: underline style
- Bit 14: inverse video
- Bit 15: wide character (double-width)

`CellGrid` uses a circular row buffer: the `rowOffsetData[0]` integer tracks the logical-to-physical row mapping, making full-screen scrolls O(1) without copying cell data.

`CellGrid.isShared` is `true` when a `SharedArrayBuffer` was successfully allocated (cross-origin isolation is active). When `false`, an ordinary `ArrayBuffer` is used and the parser must run on the main thread.

## Buffer and BufferSet

[`Buffer`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) represents one terminal screen (normal or alternate) and tracks:

- **Scroll region** — `scrollTop` and `scrollBottom` row indices for `SU`/`SD` sequences
- **Tab stops** — set of column positions; reset and manipulated by `HTS`/`TBC`
- **Cursor save/restore** — `saveCursor()` / `restoreCursor()` for DECSC/DECRC
- **Scrollback** — lines that have scrolled off the top of the visible area

[`BufferSet`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) manages the normal and alternate screen buffers and the scrollback history. `switchToAlternate()` / `switchToNormal()` implement the `DECSET 1049` sequence used by full-screen applications such as vim and tmux.

## VTParser

[`VTParser`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/parser/index.ts) is the VT100/ANSI state machine. It processes raw bytes from the PTY and dispatches actions to update the `CellGrid` via `BufferSet`.

**Supported sequences:**
- SGR (Select Graphic Rendition) — 16-color, 256-color, and 24-bit RGB foreground/background; bold, italic, underline, strikethrough, inverse
- Cursor movement — CUU, CUD, CUF, CUB, CNL, CPL, CHA, CHT, CBT, VPA, VPR, HPA, HPR
- Line/character editing — IL, DL, ICH, DCH, ECH
- Buffer scroll — SU (scroll up), SD (scroll down)
- Character repeat — REP
- ESC sequences — IND, NEL, RI, HTS, RIS
- Scroll regions, alternate buffer (DECSET 1049)

### OSC Callbacks

`VTParser` exposes named setters for each OSC sequence:

| Callback | OSC | Description |
|----------|-----|-------------|
| `setOsc4Callback` | 4 | Color palette set/query (index 0–255) |
| `setOsc7Callback` | 7 | Shell current working directory (`(redacted) URI) |
| `setOsc8Callback` | 8 | Hyperlinks (open/close with URI and params) |
| `setOsc10Callback` | 10 | Dynamic foreground color query/set |
| `setOsc11Callback` | 11 | Dynamic background color query/set |
| `setOsc12Callback` | 12 | Dynamic cursor color query/set |
| `setOsc52Callback` | 52 | Clipboard read/write (base64 payload) |
| `setOsc104Callback` | 104 | Reset indexed color palette entries |
| `setOsc133Callback` | 133 | Shell integration / semantic prompts (FinalTerm) |

### DCS Callbacks

| Callback | Description |
|----------|-------------|
| `setDcsCallback` | Raw DCS handler — receives `finalByte`, `params`, `intermediate`, `data` |
| `setDcsTmuxCallback` | tmux passthrough — decoded inner sequence, re-processed through the VT state machine |
| `setSyncOutputCallback` | DEC mode 2026 — called with `true`/`false` when synchronized output activates/deactivates |

### Kitty Keyboard Protocol

`kittyFlags` is a bitmask tracking active keyboard enhancement flags:

| Bit | Value | Enhancement |
|-----|-------|-------------|
| 0 | 1 | Disambiguate escape codes |
| 1 | 2 | Report event types (down/repeat/up) |
| 2 | 4 | Report alternate keys |
| 3 | 8 | Report all keys as escape codes |
| 4 | 16 | Report associated text |

The push/pop stack (`CSI > u` / `CSI < u`), set/OR/AND/XOR mode (`CSI = flags ; mode u`), and query (`CSI ? u`) are all supported. Stack depth is capped at 99 entries.

`setKittyFlagsCallback(fn)` fires whenever the active flags change.

## Exported Types

```ts
// From `@next_term/core`

interface CursorState {
  row: number;
  col: number;
  visible: boolean;
  style: 'block' | 'underline' | 'bar';
}

interface TerminalOptions {
  cols: number;
  rows: number;
  scrollback: number;
  fontSize: number;
  fontFamily: string;
  theme: Theme;
}

interface Theme {
  background: string;
  foreground: string;
  cursor: string;
  black: string; red: string; green: string; yellow: string;
  blue: string; magenta: string; cyan: string; white: string;
  brightBlack: string; brightRed: string; brightGreen: string; brightYellow: string;
  brightBlue: string; brightMagenta: string; brightCyan: string; brightWhite: string;
}

type DirtyState = 'none' | 'partial' | 'full';
```
