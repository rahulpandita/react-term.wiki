The [`@react-term/core`](https://github.com/rahulpandita/react-term/tree/main/packages/core) package provides the terminal's data layer: the SharedArrayBuffer-backed cell grid, the VT100/ANSI parser, and the buffer management classes.

## CellGrid

[`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is the shared memory store for all terminal cell data. It uses a `SharedArrayBuffer` when `crossOriginIsolated` is true, falling back to a plain `ArrayBuffer`.

### Cell Layout

Each cell occupies 2 × `Uint32` (8 bytes):

| Word | Bits | Field |
|------|------|-------|
| Word 0 | 0–20 | Unicode codepoint |
| Word 0 | 21 | fg-is-RGB flag |
| Word 0 | 22 | bg-is-RGB flag |
| Word 0 | 23–30 | fg color index (0–255) |
| Word 1 | 0–7 | bg color index (0–255) |
| Word 1 | 8 | bold |
| Word 1 | 9 | italic |
| Word 1 | 10 | underline |
| Word 1 | 11 | strikethrough |
| Word 1 | 14 | inverse |
| Word 1 | 15 | wide character |

RGB colors are stored in a companion `rgbColors: Uint32Array` (512 entries — 256 fg, 256 bg). This avoids cell bloat while still supporting truecolor.

### Circular Row Buffer

Scrolling uses a circular buffer offset (`rowOffsetData`) so that full-screen scroll is O(1) — the offset rotates rather than copying all cell data.

### Dirty Row Signaling

`dirtyRows: Int32Array` tracks which rows need repainting. The parser marks rows dirty with `Atomics.store`; renderers read with `Atomics.load` for lock-free cross-worker coordination.

### Cursor Data

`cursorData: Int32Array` stores `[row, col, visible, style]` in the SAB so the render worker can read cursor state without a message round-trip.

## Buffer and BufferSet

[`Buffer`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) wraps a `CellGrid` with terminal state:

- `cursor: CursorState` — current position, visibility, and style
- `scrollTop` / `scrollBottom` — scroll region boundaries
- `tabStops: Set(number)` — custom tab stop positions (default: every 8 columns)
- `saveCursor()` / `restoreCursor()` — DECSC/DECRC cursor save and restore
- `scrollUp()` / `scrollDown()` — O(1) for full-screen scroll, O(rows) for partial scroll regions

[`BufferSet`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) manages two `Buffer` instances:

- `normal` — the main screen buffer with scrollback
- `alternate` — the alternate screen buffer (used by full-screen apps such as vim)
- `scrollback: Uint32Array[]` — ring buffer of scrolled-off lines (up to `maxScrollback`)
- `activateAlternate()` / `activateNormal()` — switch between buffers

## VTParser

[`VTParser`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/parser/index.ts) implements the VT100/ANSI state machine using a table-driven approach (Paul Williams state machine with a pre-computed 14×256 lookup table).

### SGR Support

- **Colors**: 16 named, 256-indexed (`\x1b[38;5;Nm`), and RGB truecolor (`\x1b[38;2;R;G;Bm`)
- **Attributes**: bold, dim, italic, underline, strikethrough, inverse, hidden
- **Reset**: `\x1b[0m` resets all attributes

### Cursor Control

CUU, CUD, CUF, CUB (cursor movement), CNL/CPL (next/previous line), CHA/VPA (absolute position), HPA/HPR/VPR (relative position), CHT/CBT (tab forward/backward), DECSC/DECRC (save/restore), DECSCUSR (cursor style), SM/RM (mode set/reset).

### Buffer Control

IL/DL (insert/delete lines), ICH/DCH (insert/delete characters), ECH (erase characters), SU/SD (scroll up/down), REP (repeat last codepoint), DECSTBM (scroll region), alternate buffer switching.

### OSC Callbacks

`VTParser` exposes callback hooks for OSC sequences. All callbacks are optional — the parser silently ignores sequences with no registered callback.

```ts
import { VTParser } from '`@react-term/core`';
const parser = new VTParser(bufferSet);
```

| Method | OSC Code | Trigger |
|--------|----------|---------|
| `setTitleChangeCallback(cb)` | 0, 1, 2 | Window title change |
| `setOsc4Callback(cb)` | 4 | Color palette set/query |
| `setOsc7Callback(cb)` | 7 | Shell working directory notification |
| `setOsc8Callback(cb)` | 8 | Hyperlink open/close |
| `setOsc10Callback(cb)` | 10 | Foreground color set/query |
| `setOsc11Callback(cb)` | 11 | Background color set/query |
| `setOsc12Callback(cb)` | 12 | Cursor color set/query |
| `setOsc52Callback(cb)` | 52 | Clipboard read/write |
| `setOsc104Callback(cb)` | 104 | Reset color palette |

#### OSC 8 — Hyperlinks

OSC 8 embeds clickable hyperlinks in terminal output. A hyperlink is opened with a URI and optional metadata; an empty URI closes the active link.

| Sequence | Meaning |
|----------|---------|
| `ESC ] 8 ; params ; uri BEL` | Open hyperlink to `uri` |
| `ESC ] 8 ; ; BEL` | Close the active hyperlink |

`params` is a colon-separated list of `key=value` pairs (e.g. `id=link1:type=nav`), or an empty string if not provided.

```ts
parser.setOsc8Callback((params: string, uri: string) => {
  if (uri === '') {
    clearActiveLink();
  } else {
    setActiveLink({ uri, params });
  }
});
```

#### OSC 52 — Clipboard

```ts
parser.setOsc52Callback((selection: string, data: string | null) => {
  if (data === null) {
    // Query: respond with base64-encoded clipboard contents
  } else {
    navigator.clipboard.writeText(atob(data));
  }
});
```

`selection` is the clipboard target (e.g. `'c'` for system clipboard). `data` is the raw base64 payload, or `null` for a query.

#### OSC 7 — Working Directory

```ts
parser.setOsc7Callback((uri: string) => {
  const path = new URL(uri).pathname;
  console.log('CWD:', path);
});
```

Emitted by modern shells (bash, zsh, fish) when the working directory changes. The payload is a `(redacted) URI.

#### OSC 4 / 104 — Color Palette

```ts
parser.setOsc4Callback((index: number, spec: string | null) => {
  if (spec === null) {
    // Query: respond with current palette color for `index`
  } else {
    updatePaletteColor(index, spec); // spec: 'rgb:ff/00/00'
  }
});

parser.setOsc104Callback((index: number) => {
  // index === -1: reset all; 0-255: reset specific entry
  resetPaletteColor(index);
});
```

### Parser Runtime API

```ts
parser.write(data: Uint8Array): void
parser.hasResponse(): boolean
parser.readResponse(): Uint8Array | null

// Mode flags (read by InputHandler)
parser.applicationCursorKeys: boolean
parser.applicationKeypad: boolean
parser.bracketedPasteMode: boolean
parser.mouseProtocol: MouseProtocol   // 'none' | 'x10' | 'vt200' | 'drag' | 'any'
parser.mouseEncoding: MouseEncoding   // 'default' | 'sgr'
parser.sendFocusEvents: boolean
```

## Component Relationships

```mermaid
classDiagram
  class BufferSet {
    +normal: Buffer
    +alternate: Buffer
    +active: Buffer
    +scrollback: Uint32Array[]
    +activateAlternate()
    +activateNormal()
  }
  class Buffer {
    +grid: CellGrid
    +cursor: CursorState
    +scrollTop: number
    +scrollBottom: number
    +tabStops: Set
    +saveCursor()
    +restoreCursor()
    +scrollUp()
    +scrollDown()
  }
  class CellGrid {
    +cols: number
    +rows: number
    +data: Uint32Array
    +dirtyRows: Int32Array
    +rgbColors: Uint32Array
    +cursorData: Int32Array
    +isShared: boolean
    +setCell()
    +markDirty()
    +isDirty()
  }
  class VTParser {
    +write(data: Uint8Array)
    +setOsc8Callback()
    +setOsc52Callback()
    +setOsc7Callback()
    +applicationCursorKeys: boolean
  }
  BufferSet "1" --> "2" Buffer : normal / alternate
  Buffer "1" --> "1" CellGrid : grid
  VTParser "1" --> "1" BufferSet : writes to
```

## Exported Types

| Type | Description |
|------|-------------|
| `CursorState` | `{ row, col, visible, style, wrapPending }` — cursor position and display state |
| `TerminalOptions` | `{ cols, rows, scrollback, theme? }` — terminal configuration |
| `Theme` | 22-color theme object (foreground, background, cursor, 8 ANSI + 8 bright colors) |
| `DirtyState` | Enum: `NONE = 0`, `PARTIAL = 1`, `FULL = 2` |
| `SelectionState` | `{ anchor, focus }` — text selection anchors |
| `MouseProtocol` | `'none' \| 'x10' \| 'vt200' \| 'drag' \| 'any'` |
| `MouseEncoding` | `'default' \| 'sgr'` |
