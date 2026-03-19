**Package:** `@react-term/core`  
**Source:** [`packages/core/src/`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/)

Pure TypeScript, no DOM dependency. Provides the cell grid, buffer management, and VT parser consumed by all other packages.

## Class Diagram

```mermaid
classDiagram
    class CellGrid {
        +SharedArrayBuffer buffer
        +Int32Array dirtyRows
        +Uint32Array rgbColors
        +Int32Array cursorData
        +Int32Array rowOffsetData
        +boolean isShared
        +setCell(row, col, w0, w1)
        +markDirty(row)
        +markDirtyRange(start, end)
        +isDirty(row) bool
        +clearDirty(row)
        +markAllDirty()
        +setCursor(row, col, visible, style)
        +getCursor() CursorState
        +rotateUp(top, bottom)
        +rotateDown(top, bottom)
        +copyRow(src, dst)
        +pasteRow(src, dst)
        +clearRow(row)
        +getBuffer() ArrayBuffer
    }
    class Buffer {
        +CellGrid grid
        +CursorState cursor
        +number scrollTop
        +number scrollBottom
        +Set~number~ tabStops
        +saveCursor()
        +restoreCursor()
        +scrollUp(n)
        +scrollDown(n)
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
        +BufferSet bufferSet
        +parse(data: Uint8Array)
        +resize(cols, rows)
        +setTitleCallback(cb)
        +setOsc4Callback(cb)
        +setOsc7Callback(cb)
        +setOsc10Callback(cb)
        +setOsc11Callback(cb)
        +setOsc12Callback(cb)
        +setOsc52Callback(cb)
        +setOsc104Callback(cb)
    }
    BufferSet "1" o-- "2" Buffer
    Buffer "1" o-- "1" CellGrid
    VTParser "1" o-- "1" BufferSet
```

## CellGrid

**Source:** [`packages/core/src/cell-grid.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts)

`CellGrid` is the core shared data structure — a flat `SharedArrayBuffer` (or `ArrayBuffer` fallback) that holds every cell of the terminal screen.

### Cell Format

Each cell occupies `CELL_SIZE = 2` `Uint32` words (8 bytes):

**Word 0**

| Bits | Field |
|---|---|
| 0–20 | Unicode codepoint |
| 21 | `fg-is-rgb` — fg color is 24-bit RGB |
| 22 | `bg-is-rgb` — bg color is 24-bit RGB |
| 23–30 | `fg-index` — palette index when not RGB |
| 31 | `dirty` — cell changed since last render |

**Word 1**

| Bits | Field |
|---|---|
| 0–7 | `bg-index` — palette index when not RGB |
| 8 | `bold` |
| 9 | `italic` |
| 10 | `underline` |
| 11 | `strikethrough` |
| 12–13 | `underline-style` |
| 14 | `inverse` |
| 15 | `wide` — occupies two columns |

Default values are provided by `DEFAULT_CELL_W0` and `DEFAULT_CELL_W1` constants.

### Dirty Row Tracking

```ts
dirtyRows: Int32Array  // one Int32 per row; updated via Atomics
```

The parser worker writes cell data and then atomically sets the dirty flag for the affected row. The renderer worker reads these flags and only redraws rows that changed, then clears them. This coordination requires no mutex because the two workers only write/read the dirty flags in opposite directions.

### RGB Color Storage

```ts
rgbColors: Uint32Array  // 512 entries: [0..255] fg RGB, [256..511] bg RGB
```

When `fg-is-rgb` or `bg-is-rgb` is set, the actual 24-bit color is looked up by the cell's index in this array. This avoids packing RGB into the cell words themselves.

### Cursor and Row Offset

```ts
cursorData: Int32Array[4]  // [cursorRow, cursorCol, cursorVisible, cursorStyle]
rowOffsetData: Int32Array[1]  // circular buffer row offset
```

Both live in the SAB, so the render worker can read the latest cursor position without an IPC message. `rowOffsetData` enables **O(1) full-screen scroll** by incrementing the offset rather than copying rows.

### Key Methods

```ts
setCell(row: number, col: number, w0: number, w1: number): void
markDirty(row: number): void
markDirtyRange(startRow: number, endRow: number): void
isDirty(row: number): boolean
clearDirty(row: number): void
markAllDirty(): void
setCursor(row: number, col: number, visible: boolean, style: CursorStyle): void
getCursor(): CursorState
rotateUp(top: number, bottom: number): void   // O(1) via rowOffset
rotateDown(top: number, bottom: number): void
copyRow(src: number, dst: number): void
paste Row(src: number, dst: number): void
clearRow(row: number): void
getBuffer(): ArrayBuffer
```

Additional exports: `SelectionRange`, `normalizeSelection()`, `extractText()`.

## Buffer and BufferSet

**Source:** [`packages/core/src/buffer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts)

### Buffer

`Buffer` wraps a `CellGrid` with cursor state and scroll region meta(redacted) Buffer {
  grid: CellGrid;
  cursor: CursorState;
  scrollTop: number;     // inclusive, 0-based
  scrollBottom: number;  // inclusive, 0-based
  tabStops: Set(number); // default every 8 columns
}
```

**Cursor save/restore** (DECSC / DECRC):

```ts
buffer.saveCursor()    // saves cursor position + SGR state
buffer.restoreCursor() // restores saved state
```

**Scrolling:**

- `scrollUp(n)` — full-screen scroll uses O(1) circular rotation; partial-region scroll uses `copyWithin`
- `scrollDown(n)` — same strategy in reverse

### BufferSet

`BufferSet` manages the normal screen, alternate screen, and scrollback history:

```ts
interface BufferSet {
  normal: Buffer;
  alternate: Buffer;
  active: Buffer;          // points to normal or alternate
  scrollback: Uint32Array[]; // up to maxScrollback rows (default 5000)
}
```

```ts
bufferSet.activateAlternate()  // switch to alternate buffer (e.g. for vim/less)
bufferSet.activateNormal()     // return to normal buffer
bufferSet.scrollUpWithHistory() // push evicted row into scrollback
```

Scrollback rows are stored as plain `Uint32Array` snapshots, keeping memory compact and avoiding object overhead.

## VTParser

**Source:** [`packages/core/src/parser/index.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/parser/index.ts)

`VTParser` is a full VT100/ANSI state machine. It writes decoded cells directly into the `BufferSet`'s active `CellGrid`.

### Supported Sequences

| Category | Sequences |
|---|---|
| SGR colors | 16-color, 256-color (`38;5;n`), 24-bit RGB (`38;2;r;g;b`) |
| SGR attributes | bold, italic, underline, strikethrough, inverse, underline-style |
| Cursor movement | CUU/CUD/CUF/CUB, CNL/CPL, CHA/CHT/CBT, VPA/VPR, HPA/HPR |
| Line/char editing | IL, DL, ICH, DCH, ECH |
| Scroll | SU (scroll up), SD (scroll down) |
| Buffers | Alternate buffer switch, DECSC/DECRC |
| Misc | REP (character repeat) |

### Performance Optimizations

- Pre-allocated `Uint8Array(4096)` for OSC string collection — avoids GC pressure
- Read-ahead loops in hot path for `PARAM`, `OSC_PUT`, `DCS PUT` states

### OSC Sequence Callbacks

All callbacks are registered via setter methods and called when the parser completes the respective OSC sequence.

#### OSC 0 / 1 / 2 — Window Title

```ts
parser.setTitleCallback((title: string) => void)
```

Triggered by `\e]0;My Title\x07`, `\e]1;...`, `\e]2;...`.

#### OSC 4 — Indexed Color Palette

```ts
parser.setOsc4Callback((index: number, spec: string | null) => void)
```

- `spec === null` — query: report current color for `index`
- `spec` is a color string — set color `index` to `spec` (e.g. `"rgb:ff/00/00"`)

#### OSC 7 — Shell Working Directory

```ts
parser.setOsc7Callback((uri: string) => void)
```

Shells emit `\e]7;(host/redacted) to notify the terminal of the current directory. Useful for opening new tabs in the same directory.

#### OSC 10 — Foreground Color

```ts
parser.setOsc10Callback((spec: string | null) => void)
```

- `spec === null` — query current foreground color
- `spec` string — set foreground color

#### OSC 11 — Background Color

```ts
parser.setOsc11Callback((spec: string | null) => void)
```

Same signature as OSC 10 but for background color.

#### OSC 12 — Cursor Color

```ts
parser.setOsc12Callback((spec: string | null) => void)
```

Same signature; controls the cursor color independently of foreground.

#### OSC 52 — Clipboard

```ts
parser.setOsc52Callback((selection: string, data: string | null) => void)
```

- `data === null` — read (query) clipboard; terminal should respond with the current clipboard contents encoded as base64
- `data` is a base64 string — write the decoded content to the clipboard
- `selection` identifies the clipboard target (e.g. `"c"` for primary clipboard)

#### OSC 104 — Reset Color Palette

```ts
parser.setOsc104Callback((index: number) => void)
```

- `index === -1` — reset all 256 palette entries to defaults
- `index` in 0–255 — reset that specific palette entry

## Exported Types

**Source:** [`packages/core/src/types.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/types.ts)

```ts
enum DirtyState {
  NONE    = 0,
  PARTIAL = 1,
  FULL    = 2,
}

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
  // 16 ANSI colors:
  black: string;   red: string;     green: string;   yellow: string;
  blue: string;    magenta: string; cyan: string;    white: string;
  brightBlack: string;   brightRed: string;   brightGreen: string;
  brightYellow: string;  brightBlue: string;  brightMagenta: string;
  brightCyan: string;    brightWhite: string;
}

const DEFAULT_THEME: Theme; // exported constant

interface SelectionState {
  anchor: { row: number; col: number };
  focus:  { row: number; col: number };
}
```
