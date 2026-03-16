The `@react-term/core` package ([`packages/core/`](https://github.com/rahulpandita/react-term/blob/main/packages/core/)) provides the foundational data structures and VT parser that power all rendering strategies. It has no DOM or browser dependencies and runs in any JavaScript environment — main thread, Web Worker, or Node.js.

The diagram below shows how the four major components relate:

```mermaid
flowchart LR
  subgraph core ["`@react-term/core`"]
    VTP["VTParser"] -->|writes cells| CG["CellGrid (SAB)"]
    VTP -->|manages| BS["BufferSet"]
    BS -->|holds| B1["Buffer (normal)"]
    BS -->|holds| B2["Buffer (alternate)"]
    B1 & B2 -->|wrap| CG
  end
  PTY["PTY / WebSocket"] -->|raw bytes| VTP
  CG -->|shared memory| RW["Render Worker"]
```

## CellGrid

[`packages/core/src/cell-grid.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts)

`CellGrid` is the central shared data structure. When `SharedArrayBuffer` is available (cross-origin isolation enabled), the backing buffer is a `SharedArrayBuffer` that both the parser worker and the render worker map into their address spaces — no serialisation, no copying.

### Cell Packing Format

Each cell occupies exactly 2 × `Uint32` (`CELL_SIZE = 2`):

| Word | Bits | Field |
|------|------|-------|
| Word 0 | 0–20 | Unicode codepoint |
| Word 0 | 21 | fg is RGB |
| Word 0 | 22 | bg is RGB |
| Word 0 | 23–30 | fg palette index |
| Word 1 | 0–7 | bg palette index |
| Word 1 | 8 | bold |
| Word 1 | 9 | italic |
| Word 1 | 10 | underline |
| Word 1 | 11 | strikethrough |
| Word 1 | 12–13 | underline style |
| Word 1 | 14 | inverse |
| Word 1 | 15 | wide character |

Two exported constants represent the default blank cell, useful when writing cells directly without going through `setCell()`:

```ts
export const DEFAULT_CELL_W0 = 0x20 | (7 << 23); // space + default fg index 7
export const DEFAULT_CELL_W1 = 0;                 // bg index 0, no attributes
```

### Circular Row Buffer

Scrolling is O(1). Instead of copying rows, `CellGrid` maintains a single integer offset (`rowOffsetData[0]`) and maps every logical row through:

```ts
physicalRow(row: number): number {
  const sum = row + this.rowOffsetData[0];
  return sum >= this.rows ? sum - this.rows : sum;
}
```

The branch replaces a modulo operation and is measurably faster on V8 because `sum` is always in `[0, 2×rows)`. `rotateUp(n)` and `rotateDown(n)` apply the same branch-based arithmetic.

### Dirty Row Tracking

`dirtyRows` is a per-row `Int32Array` (backed by the SAB in shared mode). A render worker polls this array on each animation frame and redraws only the rows flagged `1`.

| Method | Description |
|--------|-------------|
| `markDirty(row)` | Mark a single row dirty; uses `Atomics.store` in shared mode |
| `markDirtyRange(from, to)` | `fill(1)` the range, then `Atomics.store` on the last row as a release fence |
| `clearDirty(row)` | Clear the flag after rendering |
| `markAllDirty()` | Mark every row dirty (used after resize or clear) |

### Row Operations

| Method | Description |
|--------|-------------|
| `clearRow(row)` | Fill with default cells **and** call `markDirty(row)` |
| `clearRowRaw(row)` | Fill with default cells **without** marking dirty — caller is responsible for a subsequent batch `markDirtyRange` call |
| `copyRow(row)` | Return a `Uint32Array` snapshot of the row |
| `pasteRow(row, src)` | Overwrite a row from a snapshot and mark dirty |

`clearRowRaw` is the hot-path variant. Scroll operations and `insertLines`/`deleteLines` call it inside a loop and defer all dirty notification to a single `markDirtyRange` at the end, reducing atomic traffic on the SAB.

### Cursor in Shared Memory

Cursor state is stored in `cursorData` (4 × `Int32` in the SAB) so the render worker can read it lock-free without any message passing:

```ts
cursorData layout: [row, col, visible (0/1), style (0=block, 1=underline, 2=bar)]
```

`setCursor()` uses `Atomics.store` for each field in shared mode; `getCursor()` uses `Atomics.load`.

### RGB Color Storage

`rgbColors` is a `Uint32Array` of 512 slots (256 fg + 256 bg) in the SAB. RGB colours are packed as `0x00RRGGBB`.

## Buffer

[`packages/core/src/buffer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts)

`Buffer` wraps a `CellGrid` and adds the state a VT parser needs for one screen: cursor position, scroll region, and tab stops.

| Member | Type | Description |
|--------|------|-------------|
| `grid` | `CellGrid` | The underlying cell data |
| `cursor` | `CursorState` | Current cursor (row, col, visible, style, wrapPending) |
| `scrollTop` | `number` | Top of the scroll region (default: 0) |
| `scrollBottom` | `number` | Bottom of the scroll region (default: rows − 1) |
| `tabStops` | `Set(number)` | Active tab stop column indices |

### Scroll Operations

Both `scrollUp()` and `scrollDown()` use a two-path strategy:

- **Full-screen region** (`scrollTop === 0` and `scrollBottom === rows − 1`): O(1) via `rotateUp`/`rotateDown` — only the circular-buffer offset changes.
- **Partial scroll region**: O(rows) `copyWithin` on physical offsets, then `clearRowRaw` + `markDirtyRange`.

Both paths batch all dirty marking into a single `markDirtyRange` call after all row moves, minimising atomic operations on the SAB.

### Cursor Save / Restore

`saveCursor()` / `restoreCursor()` implement DECSC / DECRC by cloning the `CursorState` object.

## BufferSet

[`packages/core/src/buffer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts)

`BufferSet` owns both the normal and alternate `Buffer` instances and routes scrollback storage.

| Member | Description |
|--------|-------------|
| `normal` | Primary buffer used by most shell programs |
| `alternate` | Full-screen alternate buffer (used by `vim`, `less`, etc.) |
| `active` | Reference to whichever buffer is currently displayed |
| `scrollback` | `Uint32Array[]` ring of saved rows |
| `maxScrollback` | Maximum number of saved rows (default: 5 000) |

`activateAlternate()` switches to the alternate buffer and clears it; `activateNormal()` switches back without clearing. `scrollUpWithHistory()` calls `active.scrollUp()` and pushes the evicted row into `scrollback` when on the normal buffer.

## VTParser

[`packages/core/src/parser/index.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/parser/index.ts)

`VTParser` is the VT100 / ANSI state machine. It processes raw bytes from a PTY or WebSocket and translates escape sequences into `CellGrid` writes and mode-flag updates.

### State Machine

The parser uses a pre-computed transition table (`TABLE` from `./states`) to avoid branching on every byte. CSI parameters are collected into a pre-allocated `Int32Array(16)` to avoid garbage collection pressure.

### Performance-Critical Operations

**`insertLines(n)` and `deleteLines(n)`** were rewritten from O(n × H) allocating (repeated `copyRow`/`pasteRow`) to O(H) zero-allocation:

```ts
// Single O(H) pass with copyWithin
for (let r = scrollBottom; r >= cursor.row + n; r--) {
  const src = grid.rowStart(r - n);
  const dst = grid.rowStart(r);
  grid.data.copyWithin(dst, src, src + rowSize);
}
for (let r = cursor.row; r < cursor.row + n; r++) grid.clearRowRaw(r);
grid.markDirtyRange(cursor.row, scrollBottom);
```

**`eraseCells` and `eraseChars`** write `DEFAULT_CELL_W0`/`DEFAULT_CELL_W1` directly into `grid.data` rather than calling `setCell()` per cell, eliminating per-cell `markDirty` overhead. One `markDirty(row)` call is issued at the end.

**`eraseInDisplay`** batches all `clearRowRaw` calls and issues a single `markDirtyRange` for the affected row range instead of marking each row individually.

**CSI REP (repeat preceding character, `0x62`)** is clamped to `cols × rows` to prevent a DoS attack from a sequence commanding a repeat count in the millions.

### Terminal Modes

| Flag | Escape / Mode | Description |
|------|---------------|-------------|
| `applicationCursorKeys` | DECCKM (mode 1) | Application vs. normal cursor keys |
| `applicationKeypad` | DECKPAM/DECKPNM | Application keypad mode |
| `bracketedPasteMode` | Mode 2004 | Wrap pasted text in `ESC[200~` / `ESC[201~` |
| `mouseProtocol` | Modes 9/1000/1002/1003 | Mouse tracking protocol |
| `mouseEncoding` | Mode 1006 | Mouse encoding (default or SGR) |
| `sendFocusEvents` | Mode 1004 | Send focus-in/focus-out events |

### Callbacks

| Method | Signature | Description |
|--------|-----------|-------------|
| `setTitleChangeCallback` | `(cb: (title: string) => void) => void` | OSC 0/1/2 title changes |
| `setOsc52Callback` | `(cb: (sel: string, data: string \| null) => void) => void` | OSC 52 clipboard read/write |
| `setOsc4Callback` | `(cb: (index: number, spec: string \| null) => void) => void` | OSC 4 palette colour queries/sets |

## Exported Types

[`packages/core/src/types.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/types.ts)

### `CursorState`

```ts
interface CursorState {
  row: number;
  col: number;
  visible: boolean;
  style: 'block' | 'underline' | 'bar';
  wrapPending: boolean; // true after printing to last column; wrap deferred
}
```

### `TerminalOptions`

```ts
interface TerminalOptions {
  cols: number;
  rows: number;
  scrollback: number;
  theme?: Theme;
}
```

### `Theme`

A full 16-colour palette plus cursor and selection colours. All values are CSS colour strings. The exported `DEFAULT_THEME` provides VS Code Dark+ colours.

### `DirtyState`

```ts
enum DirtyState { NONE = 0, PARTIAL = 1, FULL = 2 }
```

Used by render workers to communicate how much of the grid has changed since the last frame.
