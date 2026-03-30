The `@react-term/core` package provides the terminal emulation primitives shared across all rendering targets: the cell grid, the VT parser, and buffer management. Source: [`packages/core/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/core/src).

## Component Relationships

```mermaid
classDiagram
  class CellGrid {
    +Uint32Array data
    +Int32Array dirtyRows
    +Int32Array cursorData
    +rowStart(row) number
    +markDirty(row)
    +setCell(...)
    +rotateUp(n)
  }
  class Buffer {
    +CellGrid grid
    +CursorState cursor
    +scrollTop / scrollBottom
    +saveCursor() / restoreCursor()
    +scrollUp() / scrollDown()
  }
  class BufferSet {
    +Buffer normal
    +Buffer alternate
    +Buffer active
    +Uint32Array[] scrollback
    +activateAlternate()
    +scrollUpWithHistory()
  }
  class VTParser {
    +write(data)
    +resize(cols, rows)
    +setOsc52Callback()
    +setOsc4Callback()
    +setOsc7Callback()
    +setOsc8Callback()
    +setOsc133Callback()
    +setDcsCallback()
    +setDcsTmuxCallback()
  }
  BufferSet "1" *-- "2" Buffer
  Buffer "1" *-- "1" CellGrid
  VTParser --> BufferSet : writes to
```

## CellGrid

[`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is the SharedArrayBuffer-backed display surface. It stores all terminal cells in a single contiguous buffer that can be shared zero-copy between the parser worker and renderer worker.

**Cell packing** — each cell is 2 × `Uint32` (8 bytes):

| Bits | Field |
|------|-------|
| Word 0 [0–20] | Unicode codepoint |
| Word 0 [21] | Foreground is RGB flag |
| Word 0 [22] | Background is RGB flag |
| Word 0 [23–30] | Foreground palette index (0–255) |
| Word 1 [0–7] | Background palette index (0–255) |
| Word 1 [8–15] | Attribute bits: bold, italic, underline, strikethrough, underline-style, inverse, wide |

**Circular row buffer** — scrolling rotates a single `rowOffsetData[0]` integer rather than copying rows. `physicalRow(r)` maps logical rows to physical storage positions.

**Dirty tracking** — a parallel `Int32Array` (one element per row) holds dirty flags. When SAB is available, `Atomics.store` / `Atomics.load` provide lock-free signaling between the parser and renderer workers.

**Cursor data** — cursor position, visibility, and style are stored in a 4-element `Int32Array` within the same SAB, readable by render workers without messaging overhead.

**Key exports**: `CellGrid`, `CELL_SIZE`, `DEFAULT_CELL_W0`, `DEFAULT_CELL_W1`, `extractText`, `SelectionRange`, `normalizeSelection`.

## Buffer and BufferSet

[`Buffer`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) wraps a `CellGrid` and adds cursor state, scroll region boundaries, and tab stops.

- **Scroll region** — `scrollTop` / `scrollBottom` define the active scroll region. Full-screen scrolls use O(1) circular buffer rotation; partial scroll regions use `copyWithin` for minimal allocations.
- **Tab stops** — default interval of 8 columns; custom stops can be set/cleared via HTS/TBC sequences.
- **Cursor save/restore** — `saveCursor()` / `restoreCursor()` implement DECSC/DECRC.

`BufferSet` manages the **normal** and **alternate** screen buffers and the scrollback history:

- `activateAlternate()` / `activateNormal()` — switch screens (clears alternate on activation)
- `scrollUpWithHistory()` — pushes the top row into scrollback before scrolling (normal buffer only)
- `maxScrollback` — configurable; default 5000 lines

## VTParser

[`VTParser`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/parser/index.ts) implements a Paul Williams VT100/ANSI state machine with a pre-computed 14×256 lookup table. It writes decoded characters directly into the `BufferSet`'s active `CellGrid`.

**Supported sequences**:

| Category | Sequences |
|----------|-----------|
| SGR | 16/256/RGB colors, bold, italic, underline, strikethrough, inverse, dim, hidden |
| Cursor motion | CUU/CUD/CUF/CUB/CNL/CPL/CHA/CHT/CBT/VPA/VPR/HPA/HPR |
| Line/char editing | IL/DL/ICH/DCH/ECH |
| Buffer scroll | SU/SD |
| Character repeat | REP (CSI b) |
| ESC sequences | IND/NEL/RI/HTS/RIS |
| Modes | DECAWM, DECOM, LNM, DECCKM, DECKPAM/DECKPNM, bracketedPaste (2004), syncedOutput (2026), mouse (9/1000/1002/1003/1006), focusEvents (1004) |
| Kitty keyboard | CSI = / > / < / ? u — flags push/pop |

**Performance optimizations**: CSI sequences with parameters (`ESC [` followed by digits) use a read-ahead path that parses all parameters inline, bypassing the state-machine round-trip. The print batch loop uses a running cell index (`cellIdx`) to eliminate per-character multiply, and conditionally skips the final `markDirty` call when no characters were written.

**Callback API**:

```ts
const parser = new VTParser(bufferSet);

// OSC 52 — clipboard read/write
parser.setOsc52Callback((selection, data) => {
  if (data === null) { /* query */ } else { /* write: atob(data) */ }
});

// OSC 4 — color palette set/query
parser.setOsc4Callback((index, spec) => {
  if (spec === null) { /* query palette index */ } else { /* set color */ }
});

// OSC 7 — current working directory
parser.setOsc7Callback((uri) => {
  const path = new URL(uri).pathname; // (redacted) URI
});

// OSC 8 — hyperlinks
parser.setOsc8Callback((params, uri) => {
  // uri is empty string to close the link
});

// OSC 10/11/12 — dynamic foreground/background/cursor colors
parser.setOsc10Callback((spec) => { /* query (null) or set */ });
parser.setOsc11Callback((spec) => { /* query (null) or set */ });
parser.setOsc12Callback((spec) => { /* query (null) or set */ });

// OSC 133 — shell integration (FinalTerm protocol)
parser.setOsc133Callback((type, payload) => {
  // type: 'A' prompt start, 'B' command start, 'C' output start,
  //       'D' command end (payload = exit code), 'P' property
});

// DEC mode 2026 — synchronized output
parser.setSyncOutputCallback((active) => {
  if (active) pauseRenderLoop(); else resumeRenderLoop();
});

// DCS — general handler
parser.setDcsCallback((finalByte, params, intermediate, data) => {});

// DCS tmux passthrough
parser.setDcsTmuxCallback((innerSeq) => {
  // inner sequence already re-processed; callback receives decoded string
});
```

## Types

[`packages/core/src/types.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/types.ts) exports the shared type definitions:

| Type | Description |
|------|-------------|
| `CursorState` | `{ row, col, visible, style, wrapPending }` |
| `TerminalOptions` | `{ cols, rows, scrollback, theme? }` |
| `Theme` | 21-color theme object (foreground, background, cursor, 16 ANSI colors) |
| `DirtyState` | `NONE = 0`, `PARTIAL = 1`, `FULL = 2` |
| `SelectionState` | `{ anchor, focus }` anchor/focus cell positions |
| `DEFAULT_THEME` | VS Code Dark+ palette |
