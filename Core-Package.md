`@next_term/core` provides the foundational data structures and VT state machine shared by all rendering targets. It has no browser or React Native dependencies.

Source: [`packages/core/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/core/src)

## CellGrid

[`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is the central terminal display buffer.

**Cell packing format** — each cell occupies two `Uint32` words (8 bytes total):

| Word | Bits | Content |
|------|------|---------|
| Word 0 | 21 bits | Unicode codepoint |
| Word 0 | 7 bits | Attribute flags (bold, italic, underline, strikethrough, inverse, …) |
| Word 0 | 4 bits | Color mode (default, 16-color, 256-color, 24-bit RGB) |
| Word 1 | 12 bits each | Foreground R/G/B |
| Word 1 | 4 bits + 12 bits | Background color index or R/G/B |

**Key APIs:**

```ts
grid.setCell(row, col, codepoint, attrs, fgColor, bgColor);
grid.markDirty(row);
grid.markAllDirty();
grid.rotateUp(top, bottom);   // O(1) circular scroll
grid.extractText(row): string;
grid.copyRow(row): Uint32Array;
grid.pasteRow(row, data);     // used by scrollback viewport
grid.clearRow(row);
```

When `SharedArrayBuffer` is available and cross-origin isolation is active, the grid's backing buffer is a SAB, allowing zero-copy sharing between the parser worker and render worker via `Atomics` operations.

## Buffer and BufferSet

[`Buffer`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) wraps a `CellGrid` with terminal state:

- Cursor position, visibility, style, and wrap-pending flag
- Scroll region (top/bottom row)
- Tab stops
- `saveCursor()` / `restoreCursor()` — DEC save/restore (DECSC/DECRC)
- `scrollUp(n)` / `scrollDown(n)` — O(1) rotation within the scroll region

`BufferSet` manages the two screen buffers:

| Property | Description |
|----------|-------------|
| `normal` | Primary screen buffer |
| `alternate` | Alternate screen buffer (activated by DECSET 1049) |
| `active` | Points to the currently displayed buffer |
| `scrollback` | Array of `Uint32Array` rows saved when lines scroll off the top |

`activateAlternate()` and `activateNormal()` switch between buffers, with the alternate buffer always cleared on activation.

## VTParser

[`VTParser`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/parser/index.ts) implements a VT100/ANSI state machine with:

- **SGR** (Select Graphic Rendition) — 16-color, 256-color, and 24-bit RGB via `38;2;r;g;b` and `38;5;n`
- **Cursor control** — absolute/relative positioning, save/restore
- **Scroll regions** — DECSTBM
- **Alternate screen** — DECSET/DECRST 1049
- **DCS** — device control strings, tmux passthrough (`\ePtmux;`)
- **Kitty keyboard protocol** — flags 1 (CSI-u disambiguation), 2 (event types), 4 (alternate shifted keys), 8 (all keys), 16 (associated text)
- **Bracketed paste** — mode 2004
- **Synchronized output** — DEC mode 2026 render gating

**OSC sequence support:**

| OSC | Function |
|-----|----------|
| 4 | Set indexed palette color |
| 7 | Set working directory (CWD reporting) |
| 8 | Hyperlink (open/close) |
| 10/11/12 | Dynamic color query/set (foreground, background, cursor) |
| 52 | Clipboard access |
| 104 | Reset indexed palette color |
| 133 | Shell integration markers |

## Types

[`packages/core/src/types.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/types.ts) exports the public type contract:

```ts
interface CursorState {
  row: number;
  col: number;
  visible: boolean;
  style: 'block' | 'underline' | 'bar';
  wrapPending: boolean;
}

interface Theme {
  foreground: string;  background: string;
  cursor: string;      cursorAccent: string;
  selection: string;
  black: string;       red: string;       green: string;  yellow: string;
  blue: string;        magenta: string;   cyan: string;   white: string;
  brightBlack: string; brightRed: string; /* ... */
}

type DirtyState = 'NONE' | 'PARTIAL' | 'FULL';
```

The default theme is VS Code Dark.

## Component Relationships

```mermaid
flowchart LR
  BS[BufferSet] --> BN[Buffer normal]
  BS --> BA[Buffer alternate]
  BS --> SB[scrollback: Uint32Array\[\]]
  BN --> CG[CellGrid\nSharedArrayBuffer]
  VTP[VTParser] --> BS
  VTP --> OSC[OSC callbacks\n4/7/8/10-12/52/104/133]
  VTP --> DCS[DCS / tmux]
  VTP --> Kitty[Kitty keyboard]
```
