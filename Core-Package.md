`@react-term/core` provides the foundational data structures and logic shared by all rendering targets: the SharedArrayBuffer-backed cell grid, the VT100/ANSI parser, and the dual-buffer (normal + alternate screen) management layer.

```mermaid
classDiagram
    class CellGrid {
        +cols: number
        +rows: number
        +buffer: SharedArrayBuffer
        +setCell(col, row, codepoint, attrs)
        +markDirty(row)
        +isDirty(row) bool
        +clearDirty(row)
        +rotateUp(top, bottom)
        +setCursor(state)
        +getCursor() CursorState
    }
    class Buffer {
        +grid: CellGrid
        +cursor: CursorState
        +scrollTop: number
        +scrollBottom: number
        +scrollUp(count)
        +scrollDown(count)
        +saveCursor()
        +restoreCursor()
    }
    class BufferSet {
        +normal: Buffer
        +alternate: Buffer
        +active: Buffer
        +activateAlternate()
        +activateNormal()
        +scrollUpWithHistory(count)
    }
    class VTParser {
        +process(data: Uint8Array)
        +setTitleChangeCallback(cb)
        +setOsc52Callback(cb)
        +setOsc4Callback(cb)
        +setOsc7Callback(cb)
    }
    CellGrid <-- Buffer : owns
    Buffer <-- BufferSet : owns pair
    VTParser --> BufferSet : writes to
```

## CellGrid

**Source:** [`packages/core/src/cell-grid.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts)

`CellGrid` is the central shared data structure. It is backed by a `SharedArrayBuffer` when available, allowing the parser worker and render worker to access the same memory without copying.

### Cell Packing Format

Each cell occupies two consecutive `Uint32` words:

**Word 0**

| Bits | Field |
|------|-------|
| `[0–20]` | Unicode codepoint |
| `[21]` | fg-is-rgb flag |
| `[22]` | bg-is-rgb flag |
| `[23–30]` | fg palette index |
| `[31]` | dirty flag |

**Word 1**

| Bits | Field |
|------|-------|
| `[0–7]` | bg palette index |
| `[8]` | bold |
| `[9]` | italic |
| `[10]` | underline |
| `[11]` | strikethrough |
| `[12–13]` | underline style |
| `[14]` | inverse |
| `[15]` | wide character |

### Construction

```ts
const grid = new CellGrid(cols, rows);
// Allocates a SharedArrayBuffer when available; falls back to ArrayBuffer.
```

### Circular Row Buffer

The cell data is organized as a circular row buffer. `rotateUp(top, bottom)` and `rotateDown(top, bottom)` shift the row pointer rather than copying cell data, giving O(1) full-screen scroll.

### Dirty Row Tracking

Each row has a corresponding slot in an `Int32Array`. This allows `Atomics.store` and `Atomics.load` for lock-free cross-worker dirty signaling. Methods: `markDirty(row)`, `markDirtyRange(top, bottom)`, `isDirty(row)`, `clearDirty(row)`, `markAllDirty()`.

### Cursor Storage

Cursor state (row, col, visible, style) is stored inside the SAB so both the parser worker and main thread can read it atomically without message passing.

### Key Methods

| Method | Description |
|--------|-------------|
| `setCell(col, row, cp, attrs)` | Write a cell |
| `markDirty(row)` | Mark a single row dirty |
| `markDirtyRange(top, bottom)` | Mark a row range dirty |
| `isDirty(row)` | Check dirty flag |
| `clearDirty(row)` | Clear dirty flag |
| `markAllDirty()` | Mark every row dirty |
| `rotateUp(top, bottom)` | O(1) upward scroll |
| `rotateDown(top, bottom)` | O(1) downward scroll |
| `setCursor(state)` | Atomically write cursor |
| `getCursor()` | Atomically read cursor |

### Helper Exports

- `extractText(grid, row)` — extract plain text from a row
- `normalizeSelection(a, b)` — canonicalize a selection range
- `SelectionRange` — `{ startRow, startCol, endRow, endCol }`

## Buffer & BufferSet

**Source:** [`packages/core/src/buffer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts)

### Buffer

`Buffer` wraps a `CellGrid` and adds terminal-level state: cursor position, scroll region (`scrollTop`/`scrollBottom`), tab stops, and DECSC/DECRC cursor save/restore.

- `scrollUp(count)` / `scrollDown(count)` — O(1) for full-screen operations (delegates to `rotateUp`/`rotateDown`); O(rows×cols) for partial scroll regions (uses `copyWithin`)
- `saveCursor()` / `restoreCursor()` — DECSC/DECRC implementation

### BufferSet

`BufferSet` holds a `normal` and `alternate` screen `Buffer` and exposes an `active` pointer.

- `activateAlternate()` / `activateNormal()` — switch the active buffer
- `scrollUpWithHistory(count)` — scrolls the normal buffer and appends evicted rows to the scrollback store
- Scrollback: up to 5000 lines, stored as `Uint32Array[]`

## VTParser

**Source:** [`packages/core/src/parser/index.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/parser/index.ts)

`VTParser` implements the Paul Williams VT state machine using a pre-computed 14×256 lookup table (14 states × 256 byte values → Action). Each byte is processed with a single array lookup — no branching in the hot path.

### Supported Sequences

- **SGR** — 16/256/RGB colors, bold, italic, underline, strikethrough, inverse, hidden
- **Cursor control** — CUU, CUD, CUF, CUB, CNL, CPL, CHA, CHT, CBT, VPA, VPR, HPA, HPR
- **Line/char editing** — IL, DL, ICH, DCH, ECH
- **Buffer scroll** — SU, SD
- **Character repeat** — REP
- **ESC sequences** — IND, NEL, RI, HTS, RIS
- **Scroll regions** — DECSTBM
- **Alternate buffer** — DECSET 1049 / DECRST 1049

### Mode Flags

| Flag | Description |
|------|-------------|
| `applicationCursorKeys` | DECCKM — arrow keys send `\x1bOA` etc. |
| `applicationKeypad` | DECNKM — keypad sends application sequences |
| `bracketedPasteMode` | Wraps paste in `\x1b[200~` / `\x1b[201~` |
| `mouseProtocol` | X10, normal, button, any |
| `mouseEncoding` | Default, UTF-8, SGR, URXVT |
| `sendFocusEvents` | Report focus in/out |

### OSC Callbacks

| Method | Trigger | Payload |
|--------|---------|--------|
| `setTitleChangeCallback(cb)` | OSC 0, 1, 2 | `(title: string) => void` |
| `setOsc52Callback(cb)` | OSC 52 | `(clipboard: string, write: boolean) => void` |
| `setOsc4Callback(cb)` | OSC 4 | `(index: number, color?: string) => void` |
| `setOsc7Callback(cb)` | OSC 7 | `(uri: string) => void` |

### OSC 7 — Current Working Directory

OSC 7 is emitted by bash, zsh, and fish when the shell changes directory. The payload is a `(redacted) URI of the form `(hostname/redacted) `OSC 7 ; (file-URI) BEL` or `OSC 7 ; (file-URI) ST`

```ts
parser.setOsc7Callback((uri: string) => {
  // uri is a (redacted) URI, e.g. "(hostname/redacted)  const path = new URL(uri).pathname;
  console.log('Shell CWD changed to:', path);
});
```

Typical uses: updating tab titles, opening new panes in the current working directory, or populating a file-picker with the shell's CWD.

## Types

**Source:** [`packages/core/src/types.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/types.ts)

### CursorState

```ts
interface CursorState {
  row: number;
  col: number;
  visible: boolean;
  style: 'block' | 'underline' | 'bar';
  wrapPending: boolean;
}
```

### TerminalOptions

```ts
interface TerminalOptions {
  cols: number;
  rows: number;
  scrollback: number;
  theme?: Partial(Theme);
}
```

### Theme

All 20 color fields:

```ts
interface Theme {
  foreground: string;
  background: string;
  cursor: string;
  cursorAccent: string;
  selectionBackground: string;
  // 8 standard ANSI colors: black, red, green, yellow, blue, magenta, cyan, white
  // 8 bright variants: brightBlack … brightWhite
}
```

`DEFAULT_THEME` ships VS Code Dark colors.

### DirtyState Enum

| Value | Meaning |
|-------|---------|
| `NONE = 0` | No dirty rows |
| `PARTIAL = 1` | Some rows dirty |
| `FULL = 2` | All rows dirty |
