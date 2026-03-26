`@react-term/core` provides the cell grid, VT parser, and buffer management. It has no browser dependencies and can run in any JavaScript environment including Web Workers and Node.js.

Source: [`packages/core/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/core/src)

## CellGrid

[`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) backs the terminal display with a `SharedArrayBuffer`, enabling zero-copy sharing between the parser worker and the render worker.

### Cell Format

Each cell is two `Uint32` values:

| Word | Bits | Content |
|------|------|---------|
| 0 | 31–21 | Attributes (bold, italic, underline, inverse, blink, …) |
| 0 | 20–0 | Unicode codepoint |
| 1 | 31–16 | Foreground RGB (packed) |
| 1 | 15–0 | Background RGB (packed) |

### Dirty Row Tracking

An `Int32Array` segment of the same SAB holds one dirty flag per row. The parser sets flags atomically via `Atomics.store`; the renderer reads and clears them. `Int32Array` is required because the Web Atomics API only supports ≥32-bit integer typed arrays.

### Key Methods

| Method | Description |
|--------|-------------|
| `getCell(row, col)` | Returns a `CellData` view for a cell |
| `setCell(row, col, cp, attrs, fg, bg)` | Writes a cell |
| `clearRow(row)` | Clears a full row to the default cell |
| `clearRowRaw(row)` | Batched dirty-mark variant for bulk operations |
| `copyWithin(dest, src, count)` | O(H) zero-alloc row copy (used by `insertLines`/`deleteLines`) |
| `markDirty(row)` | Marks a single row dirty |
| `isDirty(row)` | Reads the dirty flag atomically |

## Buffer and BufferSet

[`Buffer`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) represents a single terminal screen (normal or alternate). [`BufferSet`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/buffer.ts) manages switching between the two.

### Buffer Features

- Scroll regions (top/bottom margins)
- Tab stops (set, clear, horizontal tab forward/backward)
- Cursor save/restore (`DECSC` / `DECRC`)
- Scrollback history
- Alternate screen buffer (`?1049h` / `?1049l`)

## VTParser

[`VTParser`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/parser/index.ts) is a table-driven VT100/ANSI state machine based on the Paul Williams state machine with a pre-computed 14×256 lookup table.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `syncedOutput` | `boolean` | Current state of DEC mode 2026 (synchronized output). Reset to `false` by soft reset (DECSTR, `ESC [ ! p`). |
| `bracketedPasteMode` | `boolean` | Current state of DEC mode 2004 (bracketed paste). |
| `appCursorKeys` | `boolean` | DEC mode 1 — application cursor keys. |
| `appKeypad` | `boolean` | DEC mode 66 — application keypad mode. |

### Supported Sequences

- **SGR** — 16/256/RGB colors, bold, italic, underline, inverse, blink, strikethrough
- **Cursor control** — CUU/CUD/CUF/CUB/CNL/CPL/CHA/CHT/CBT/VPA/VPR/HPA/HPR
- **Line/char editing** — IL/DL/ICH/DCH/ECH
- **Buffer scroll** — SU/SD
- **Character repeat** — REP
- **ESC sequences** — IND/NEL/RI/HTS/RIS
- **DEC modes** — 1 (app cursor), 7 (auto wrap), 25 (cursor visible), 1049 (alt buffer), 2004 (bracketed paste), 2026 (synchronized output)

### OSC Callbacks

All OSC callbacks are registered on the `VTParser` instance.

#### OSC 52 — Clipboard

```ts
parser.setOsc52Callback((selection: string, data: string | null) => {
  if (data === null) {
    // Query: respond with current clipboard contents (base64-encoded)
  } else {
    // Write: decode and write to clipboard
    navigator.clipboard.writeText(atob(data));
  }
});
```

`selection` is the clipboard target (e.g. `'c'` for system clipboard, `'p'` for primary). `data` is the base64 payload for writes, or `null` for a query.

#### OSC 4 / 104 — Color Palette

```ts
parser.setOsc4Callback((index: number, spec: string | null) => {
  if (spec === null) {
    // Query: respond with color for palette index
  } else {
    // Set: apply color spec at palette index (0–255)
    updatePaletteColor(index, spec);
  }
});

parser.setOsc104Callback((index: number) => {
  if (index === -1) resetEntirePalette();    // reset all 256 entries
  else resetPaletteEntry(index);            // reset single entry (0–255)
});
```

OSC 104 is the counterpart to OSC 4. `index === -1` means reset all 256 palette entries. OSC 4 supports multiple `index;spec` pairs in a single sequence.

#### OSC 7 — Working Directory

```ts
parser.setOsc7Callback((uri: string) => {
  const path = new URL(uri).pathname;
  console.log('Shell CWD:', path);
});
```

Emitted by modern shells (bash, zsh, fish) when the working directory changes. The payload is a `(redacted) URI containing the host and absolute path.

#### OSC 8 — Hyperlinks

```ts
parser.setOsc8Callback((params: string, uri: string) => {
  if (uri === '') closeHyperlink();
  else openHyperlink(uri, params);
});
```

An empty `uri` closes the active hyperlink. `params` is an optional colon-separated `key=value` string (e.g. `'id=link1:type=nav'`); it is an empty string when no metadata is provided.

Protocol sequences:

```
OSC 8 ; params ; uri BEL   (open: e.g. \x1b]8;id=link1;(example.com/redacted)\x07)
OSC 8 ; ; BEL              (close: \x1b]8;;\x07)
```

#### OSC 10 / 11 / 12 — Dynamic Colors

```ts
// OSC 10 — foreground color
parser.setOsc10Callback((spec: string | null) => {
  if (spec === null) { /* query: respond with current foreground color */ }
  else updateForegroundColor(spec);
});

// OSC 11 — background color
parser.setOsc11Callback((spec: string | null) => {
  if (spec === null) { /* query */ }
  else updateBackgroundColor(spec);
});

// OSC 12 — cursor color
parser.setOsc12Callback((spec: string | null) => {
  if (spec === null) { /* query */ }
  else updateCursorColor(spec);
});
```

`spec` is a color string such as `'rgb:ff/00/00'` or `'#ff0000'` for set operations, or `null` when the terminal sends a `?` query.

#### OSC 133 — Shell Integration

```ts
parser.setOsc133Callback((type: string, payload: string) => {
  switch (type) {
    case 'A': markPromptStart(); break;
    case 'B': markCommandStart(); break;
    case 'C': markOutputStart(); break;
    case 'D': markCommandEnd(payload ? parseInt(payload, 10) : null); break;
    case 'E': recordCommandText(payload); break;
    case 'P': applyProperty(payload); break;
  }
});
```

| Marker | Meaning | Payload |
|--------|---------|--------|
| `A` | Prompt start | — |
| `B` | Command start (shell ready for input) | — |
| `C` | Output start (Enter pressed) | — |
| `D` | Command end | exit-code string (empty = unknown) |
| `E` | Command text | command string |
| `P` | Property metadata | `key=value` pairs |

OSC 133 is the FinalTerm / shell integration protocol, supported by bash, zsh, fish, and most modern shells when `$TERM_PROGRAM` is set.

#### DEC Mode 2026 — Synchronized Output

```ts
parser.setSyncOutputCallback((active: boolean) => {
  if (active) {
    // Mode activated: pause rendering to avoid partial-frame flicker.
    renderer.stopRenderLoop();
  } else {
    // Mode deactivated: resume and flush one immediate frame.
    renderer.startRenderLoop();
    renderer.render();
  }
});
```

`active` is `true` when `DECSET ?2026h` enables the mode and `false` when `DECRST ?2026l` disables it. The `syncedOutput` property on `VTParser` reflects the current state and is reset to `false` by soft reset (DECSTR, `ESC [ ! p`).

`WebTerminal` handles this automatically for main-thread rendering — see [[Web-Package]] for details.

Protocol sequences:

```
ESC [ ? 2026 h   (activate synchronized output — pause rendering)
ESC [ ? 2026 l   (deactivate synchronized output — resume rendering)
```

## Types

Exported from [`packages/core/src/types.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/types.ts):

| Type | Description |
|------|-------------|
| `CursorState` | `{ row, col, visible, style, wrapPending }` |
| `TerminalOptions` | `{ cols, rows, scrollback, theme? }` |
| `Theme` | 20-color theme object (foreground, background, cursor, 16 ANSI colors) |
| `SelectionState` | `{ anchor, focus }` — selection endpoints |
| `DirtyState` | Enum: `NONE = 0`, `PARTIAL = 1`, `FULL = 2` |
| `DEFAULT_THEME` | VS Code dark+ color scheme |

## Component Relationships

```mermaid
classDiagram
  class VTParser {
    +syncedOutput boolean
    +bracketedPasteMode boolean
    +setSyncOutputCallback(cb)
    +setOsc52Callback(cb)
    +setOsc4Callback(cb)
    +setOsc7Callback(cb)
    +setOsc8Callback(cb)
    +setOsc133Callback(cb)
  }
  class CellGrid {
    +SharedArrayBuffer sab
    +getCell(row, col)
    +setCell(row, col, ...)
    +markDirty(row)
    +isDirty(row)
  }
  class BufferSet {
    +active Buffer
    +alternate Buffer
    +switchTo(alternate)
  }
  class Buffer {
    +cursor CursorState
    +scrollTop number
    +scrollBottom number
  }
  VTParser --> CellGrid : writes cells
  VTParser --> BufferSet : manages
  BufferSet --> Buffer : contains 2
```
