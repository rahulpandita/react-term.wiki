The `@next_term/core` package provides the foundational data structures and VT parsing logic used by all platform-specific packages. It has no browser or React Native dependencies and can run in any JavaScript environment.

**Source:** [`packages/core/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/core/src)

## CellGrid

[`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is the central cell storage. It allocates a single `SharedArrayBuffer` (or `ArrayBuffer` when `crossOriginIsolated` is not available) and exposes typed array views:

```mermaid
classDiagram
  class CellGrid {
    +cols: number
    +rows: number
    +data: Uint32Array
    +dirtyRows: Int32Array
    +rgbColors: Uint32Array
    +cursorData: Int32Array
    +rowOffsetData: Int32Array
    +isShared: boolean
    +getCodepoint(row, col)
    +setCell(row, col, cp, attrs)
    +clear()
    +resize(cols, rows)
  }
```

**Cell packing** — each cell occupies 2 × `Uint32`:

| Word | Bits | Content |
|------|------|--------|
| Word 0 | 0–20 | Unicode codepoint |
| Word 0 | 21 | FG is RGB flag |
| Word 0 | 22 | BG is RGB flag |
| Word 0 | 23–30 | FG palette index |
| Word 0 | 31 | Dirty bit |
| Word 1 | 0–7 | BG palette index |
| Word 1 | 8–15 | SGR flags (bold, italic, underline, strikethrough, underline style, inverse, wide) |

**RGB colors** — 256-entry foreground and 256-entry background values are stored in `rgbColors` (512 total `Uint32` entries). This avoids repeated palette lookups in the render hot path.

**Circular row buffer** — `rowOffsetData[0]` is incremented on scroll instead of copying row data, making full-screen scrolling O(1). The renderer uses `(row + offset) % rows` to find the physical row.

## Buffer and BufferSet

[`Buffer`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) represents one terminal screen (normal or alternate) and holds:

- Scroll region (top/bottom margins)
- Tab stops
- Cursor save/restore state (DECSC/DECRC)
- Scrollback line storage

[`BufferSet`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) owns two `Buffer` instances — the normal screen and the alternate screen — and delegates cursor operations and buffer switching to them. The active `CellGrid` is shared with the VT parser and all workers.

## VTParser

[`VTParser`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/parser/index.ts) implements a VT100/ANSI state machine. It accepts raw bytes via `write(data)` and modifies the `CellGrid` and `BufferSet` in place.

**Supported sequences:**

- **SGR** — 16/256/RGB foreground and background colors, bold, italic, underline styles, strikethrough, inverse
- **Cursor control** — CUU/CUD/CUF/CUB/CNL/CPL/CHA/CHT/CBT/VPA/VPR/HPA/HPR
- **Line/char editing** — IL/DL/ICH/DCH/ECH, character repeat (REP)
- **Buffer control** — SU/SD scroll, alternate buffer (DECSET/DECRST 1049), scroll regions
- **ESC sequences** — IND, NEL, RI, HTS, RIS, soft reset (DECSTR)

**OSC callbacks** — registered via setter methods on `VTParser`:

| Method | Sequence | Use |
|--------|----------|-----|
| `setOsc52Callback` | OSC 52 | Clipboard read/write |
| `setOsc4Callback` | OSC 4 | Palette color set/query |
| `setOsc7Callback` | OSC 7 | Working directory notification |
| `setOsc8Callback` | OSC 8 | Clickable hyperlinks |
| `setOsc10Callback` | OSC 10 | Foreground color query/set |
| `setOsc11Callback` | OSC 11 | Background color query/set |
| `setOsc12Callback` | OSC 12 | Cursor color query/set |
| `setOsc104Callback` | OSC 104 | Reset palette entries |
| `setOsc133Callback` | OSC 133 | Shell integration (FinalTerm) |

**DCS callbacks:**

| Method | Use |
|--------|-----|
| `setDcsCallback` | General DCS handler (finalByte, params, intermediate, data) |
| `setDcsTmuxCallback` | tmux passthrough — decodes and re-processes inner sequences |

**Kitty keyboard protocol:**

| Method/Property | Description |
|-----------------|-------------|
| `kittyFlags` | Current bitmask (read-only) |
| `setKittyFlagsCallback(fn)` | Called whenever flags change via CSI = / > / < u |

Supported sequences: push (`CSI > flags u`), pop (`CSI < n u`), set/OR/AND/XOR (`CSI = flags ; mode u`), query (`CSI ? u`).

**DEC mode 2026:**

```ts
parser.setSyncOutputCallback((active: boolean) => {
  if (active) renderer.stopRenderLoop();
  else { renderer.startRenderLoop(); renderer.render(); }
});
```

## Types

Key types exported from [`packages/core/src/types.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/types.ts):

```ts
interface CursorState {
  row: number;
  col: number;
  visible: boolean;
  style: 'block' | 'underline' | 'bar';
  wrapPending: boolean;
}

interface Theme {
  foreground: string; background: string; cursor: string;
  // ... 16 ANSI color slots
}

interface TerminalOptions {
  cols: number; rows: number; scrollback: number; theme?: Theme;
}

enum DirtyState { NONE = 0, PARTIAL = 1, FULL = 2 }
```
