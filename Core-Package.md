The `@react-term/core` package provides the terminal's data model: cell storage, VT parsing, and buffer management. It has no DOM dependencies and can run in any JS environment including Web Workers.

**Source:** [`packages/core/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/core/src)

## Component Relationships

```mermaid
classDiagram
  class CellGrid {
    +Uint32Array data
    +Int32Array dirtyRows
    +Uint32Array rgbColors
    +Int32Array cursorData
    +setCell()
    +markDirty()
    +clearRow()
    +rotateUp() / rotateDown()
  }
  class Buffer {
    +CellGrid grid
    +CursorState cursor
    +scrollTop / scrollBottom
    +tabStops
    +saveCursor() / restoreCursor()
    +scrollUp() / scrollDown()
  }
  class BufferSet {
    +Buffer normal
    +Buffer alternate
    +Buffer active
    +Uint32Array[] scrollback
    +activateAlternate()
    +activateNormal()
    +scrollUpWithHistory()
  }
  class VTParser {
    +write(data: Uint8Array)
    +setTitleChangeCallback()
    +setOsc52Callback()
    +setOsc4Callback()
    +setOsc7Callback()
    +cursor: CursorState
  }

  BufferSet o-- Buffer : normal / alternate
  Buffer o-- CellGrid : grid
  VTParser --> BufferSet : writes to
```

## CellGrid

[`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is the SharedArrayBuffer-backed grid of terminal cells.

### Cell packing format

Each cell is 2 × `Uint32` (8 bytes):

| Word | Bits | Content |
|------|------|---------|
| Word 0 | 0–20 | Unicode codepoint |
| Word 0 | 21 | fg-is-RGB flag |
| Word 0 | 22 | bg-is-RGB flag |
| Word 0 | 23–30 | fg palette index (0–255) |
| Word 1 | 0–7 | bg palette index (0–255) |
| Word 1 | 8 | bold |
| Word 1 | 9 | italic |
| Word 1 | 10 | underline |
| Word 1 | 11 | strikethrough |
| Word 1 | 14 | inverse |
| Word 1 | 15 | wide (double-width) |

RGB colors (when the fg/bg-is-RGB flag is set) are stored in a parallel `rgbColors` array at `index * 2` and `index * 2 + 1`.

### Dirty row tracking

A parallel `Int32Array dirtyRows` flags which rows need repainting. `Atomics.store` / `Atomics.load` provide lock-free signaling between the parser worker and render worker. `markDirtyRange(from, to)` uses `fill()` followed by an `Atomics.store` fence for efficient batch marking.

### Circular row buffer

`CellGrid` uses a circular buffer for O(1) full-screen scrolling. `rotateUp(n)` / `rotateDown(n)` advance a `rowOffsetData` pointer; no cell data is copied. `physicalRow(logicalRow)` maps logical to physical indices.

### Cursor storage in SAB

Cursor state (row, col, visible, style) is stored as `Int32Array cursorData` inside the same `SharedArrayBuffer`, letting render workers read cursor position atomically without a separate message.

## Buffer and BufferSet

[`Buffer`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) wraps a `CellGrid` with terminal buffer semantics:

- **Scroll region** — `scrollTop` / `scrollBottom` define the active scroll area
- **Tab stops** — `tabStops: Set(number)` with `nextTabStop()` / `prevTabStop()`
- **Cursor save/restore** — `saveCursor()` / `restoreCursor()` for DECSC/DECRC
- **Scroll** — `scrollUp()` / `scrollDown()` handle both full-screen (O(1) rotation) and partial scroll regions (O(rows) `copyWithin`)

`BufferSet` manages the normal/alternate buffer pair:

- `activateAlternate()` — switches to the alternate screen (clears it on entry)
- `activateNormal()` — returns to the normal screen
- `scrollUpWithHistory()` — pushes lines into `scrollback` (up to `maxScrollback`, default 5000) before scrolling

## VTParser

[`VTParser`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/parser/index.ts) is the VT100/ANSI terminal state machine. It implements the Paul Williams state machine with a pre-computed 14×256 dispatch table.

### Usage

```ts
import { BufferSet, VTParser } from '`@react-term/core`';

const bufferSet = new BufferSet(80, 24);
const parser = new VTParser(bufferSet);

parser.write(new TextEncoder().encode('Hello, \x1b[1mworld\x1b[m!\r\n'));
```

### Protocol callbacks

`VTParser` exposes hooks for terminal protocol extensions. Register callbacks before calling `write()`.

#### OSC 0/1/2 — Title change

```ts
parser.setTitleChangeCallback((title: string) => {
  document.title = title;
});
```

#### OSC 7 — Current working directory

Shells such as bash, zsh, and fish emit OSC 7 to report the shell's current working directory. Supported terminators: BEL (`\x07`) and ST (`\x1b\\`).

```ts
parser.setOsc7Callback((uri: string) => {
  // uri is e.g. "(redacted)  console.log('Shell CWD:', uri);
});
```

Protocol:
```
OSC 7 ; (redacted) BEL
OSC 7 ; (redacted) ST
```

#### OSC 52 — Clipboard

```ts
parser.setOsc52Callback((selection: string, data: string | null) => {
  if (data === null) {
    // Query: respond with current clipboard (base64-encoded)
  } else {
    // Write: decode base64 and write to clipboard
    navigator.clipboard.writeText(atob(data));
  }
});
```

`selection` is the target (`'c'` for clipboard, `'p'` for primary). `data` is the raw base64 payload or `null` for a query.

#### OSC 4 — Color palette

```ts
parser.setOsc4Callback((index: number, spec: string | null) => {
  if (spec === null) {
    // Query: respond with current palette color for `index`
  } else {
    // Set: apply color spec (e.g. 'rgb:ff/00/00') at palette index
    updatePaletteColor(index, spec);
  }
});
```

Supports multiple `index;spec` pairs in a single OSC 4 sequence. Indices range 0–255.

### Supported sequences

- **SGR** — 16/256/RGB foreground and background colors, bold, italic, underline, strikethrough, inverse, hidden
- **Cursor movement** — CUU, CUD, CUF, CUB, CNL, CPL, CHA, CHT, CBT, VPA, VPR, HPA, HPR, HVP, CUP
- **Line/char editing** — IL, DL, ICH, DCH, ECH
- **Buffer scroll** — SU (scroll up), SD (scroll down)
- **Character repeat** — REP (CSI b)
- **ESC sequences** — IND, NEL, RI, HTS, RIS, DECSC/DECRC, DECALN, DECSTBM
- **Mouse tracking** — X10, VT200, button-drag, any-event; default and SGR encoding
- **Mode flags** — DECAWM, DECOM, LNM, DECCKM, DECKPAM, bracketed paste, focus events
- **Alternate buffer** — DECSET 1049 / DECRST 1049
- **Scrollback** — up to `maxScrollback` lines (default 5000)

## Exported Types

[`packages/core/src/types.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/types.ts)

| Type | Description |
|------|-------------|
| `CursorState` | `{ row, col, visible, style, wrapPending }` |
| `TerminalOptions` | `{ cols, rows, scrollback, theme? }` |
| `Theme` | 20-key color theme (foreground, background, cursor, 16 ANSI colors) |
| `DEFAULT_THEME` | VS Code Dark+ palette |
| `DirtyState` | `NONE = 0 \| PARTIAL = 1 \| FULL = 2` |
| `SelectionState` | `{ anchor, focus }` — both nullable |
| `SelectionRange` | `{ startRow, startCol, endRow, endCol }` |
