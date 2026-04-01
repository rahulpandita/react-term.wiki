`@react-term/core` is the platform-agnostic foundation of react-term. It provides the SharedArrayBuffer-backed cell grid, the VT100/ANSI state machine, and the buffer and cursor management layer shared by all rendering targets.

**Source:** [`packages/core/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/core/src)

## CellGrid

[`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) holds the terminal display as a flat typed array. Each cell occupies exactly 2 × `Uint32` (8 bytes):

| Bits | Word 0 | Word 1 |
|------|--------|--------|
| [20:0] | Unicode codepoint | — |
| [22:21] | Column width (1 or 2) | — |
| [26:23] | SGR flags: bold, italic, underline, inverse | — |
| [31] | Foreground is 24-bit RGB (marker) | — |
| [23:0] | — | Foreground RGB (when marker set) or background color index |

Dirty row tracking (`markDirty`, `isDirty`, `clearDirty`) lets the renderer skip unchanged rows every frame.

When `crossOriginIsolated` is true, the backing buffer is a `SharedArrayBuffer` accessible from both parser and render workers with no copying.

## Buffer and BufferSet

[`Buffer`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) manages a single screen buffer including:

- Cursor position and saved cursor state (DECSC/DECRC)
- Scroll region (top/bottom margins set by DECSTBM)
- Tab stops
- Scrollback history

[`BufferSet`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) holds the normal and alternate screen buffers. Switching between them (triggered by DECSET 1047/1049) is handled transparently — the active buffer pointer updates and the renderer always reads from it.

## VTParser

[`VTParser`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/parser/index.ts) is a streaming VT100/ANSI state machine. It processes raw bytes from the PTY and drives the `Buffer` and `CellGrid`.

Application-level escape sequences are dispatched through registered callbacks:

| Method | OSC Code | Trigger |
|--------|----------|---------|
| `setTitleCallback` | 0/1/2 | Window/icon title change |
| `setOsc52Callback` | 52 | Clipboard read/write |
| `setOsc4Callback` | 4 | Color palette set/query |
| `setOsc7Callback` | 7 | Shell working directory notification |
| `setOsc8Callback` | 8 | Clickable hyperlink |
| `setOsc10Callback` | 10 | Foreground color query/set |
| `setOsc11Callback` | 11 | Background color query/set |
| `setOsc12Callback` | 12 | Cursor color query/set |
| `setOsc104Callback` | 104 | Reset indexed palette entry |
| `setOsc133Callback` | 133 | Shell integration / semantic prompts (FinalTerm) |

**Kitty keyboard protocol** — `setKittyFlagsCallback` tracks the active enhancement bitmask. The full stack protocol is supported: push (`CSI > u`), pop (`CSI < u`), set/OR/AND/XOR modes (`CSI = flags ; mode u`), and query (`CSI ? u`).

**Synchronized output** — DEC mode 2026 invokes `setSyncOutputCallback` to pause/resume the render loop, enabling flicker-free batch updates.

**DCS handler framework** — `setDcsCallback` dispatches fully-parsed DCS sequences; `setDcsTmuxCallback` handles tmux passthrough with automatic double-escape unescaping and re-processing through the VT state machine.

## Exported Types

From [`packages/core/src/types.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/types.ts):

| Type | Description |
|------|-------------|
| `DirtyState` | Enum: `Clean`, `Dirty`, `Scrolled` |
| `CursorState` | Row, col, style, visibility, blink flag |
| `TerminalOptions` | cols, rows, scrollback count, theme |
| `Theme` | Color definitions: 16 ANSI colors + background, foreground, cursor, selection |
| `SelectionState` | startRow/Col, endRow/Col for text selection |
