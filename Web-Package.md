The `@next_term/web` package is the browser runtime for react-term. It wires together the core VT parser, Web Workers, WebGL2/Canvas 2D renderers, keyboard/mouse input, accessibility, and addon support.

**Source:** [`packages/web/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/web/src)

## WebTerminal

[`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) is the main orchestrator. It owns the `CellGrid`, `BufferSet`, `VTParser`, renderer, and worker bridges.

**Constructor options (`WebTerminalOptions`):**

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `cols` | `number` | `80` | Terminal width in columns |
| `rows` | `number` | `24` | Terminal height in rows |
| `fontSize` | `number` | `16` | Font size in px |
| `fontFamily` | `string` | `'Courier New', monospace` | Font stack |
| `theme` | `Partial(Theme)` | — | Color theme |
| `scrollback` | `number` | `1000` | Scrollback line count |
| `useWorker` | `boolean` | auto | Parse in Web Worker (auto-enabled when SAB available) |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Where the render loop runs |
| `onData` | `(data: Uint8Array) => void` | — | Called when user generates input |
| `onResize` | `(size) => void` | — | Called after resize |
| `onTitleChange` | `(title: string) => void` | — | Called on OSC 0/2 title change |

**Key methods:** `write(data)`, `resize(cols, rows)`, `focus()`, `blur()`, `fit()`, `getCellSize()`, `loadAddon(addon)`, `dispose()`.

After each `write()`, `WebTerminal` calls `syncParserModes()` to propagate parser state (Kitty flags, bracketed paste mode, etc.) to `InputHandler`.

## Data Flow

The following diagram shows the path from incoming PTY data to a rendered frame:

```mermaid
sequenceDiagram
  participant App
  participant WebTerminal
  participant WorkerBridge
  participant ParserWorker
  participant SAB as SharedArrayBuffer
  participant RenderWorker

  App->>WebTerminal: write(data)
  WebTerminal->>WorkerBridge: write(data)
  WorkerBridge->>ParserWorker: postMessage {type:'write', data}
  ParserWorker->>SAB: update cells + dirty rows
  ParserWorker->>WorkerBridge: postMessage {type:'flush', cursor}
  WorkerBridge->>WebTerminal: onFlush()
  WebTerminal->>RenderWorker: postMessage {type:'update', cursor}
  RenderWorker->>SAB: read dirty rows + cells
  RenderWorker->>RenderWorker: WebGL2 draw calls
```

## WorkerBridge

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the parser Web Worker lifecycle:

- Transfers the `SharedArrayBuffer` to the worker on startup (or falls back to `Transferable ArrayBuffer` when SAB is unavailable)
- **Flow control** — pauses new writes when pending bytes exceed the 500 KB high-watermark; resumes at the 100 KB low-watermark, draining the write queue in order
- Applies flush messages (cursor position, alternate buffer flag) to the main-thread `CellGrid` after each parse batch
- Gracefully falls back to main-thread parsing if the worker fails to start

## RenderBridge

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) manages the render Web Worker:

- Detects `OffscreenCanvas` availability via `canUseOffscreenCanvas()`
- Transfers the `OffscreenCanvas` to the render worker at initialization
- Relays cursor, selection, theme, font, and resize messages to the worker
- Calls an optional `onFps` callback when the worker reports frame rate

## Renderers

See [[Rendering]] for detailed renderer documentation.

- **`Canvas2DRenderer`** — universal fallback using the 2D Canvas API
- **`WebGLRenderer`** — high-performance instanced WebGL2 renderer (alpha-only glyph atlas, 2 draw calls/frame)
- **`SharedWebGLContext`** ([`shared-context.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/shared-context.ts)) — multiplexes one WebGL2 context across multiple terminal panes using `gl.viewport` + `gl.scissor`, avoiding Chrome's 16-context limit

## InputHandler

[`InputHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/input-handler.ts) translates browser keyboard/mouse events to VT escape sequences.

**Kitty keyboard protocol** — `InputHandler` supports all five enhancement flags, activated via `setKittyFlags(bitmask)`:

| Flag | Bit | Behavior |
|------|-----|----------|
| 1 — Disambiguate | bit 0 | Encodes ambiguous keys (Escape, Ctrl+letter, Alt+key, modified navigation) as `CSI u` sequences instead of legacy VT bytes |
| 2 — Event types | bit 1 | Appends `:event-type` sub-parameter (1=press, 2=repeat, 3=release) to all enhanced sequences; enables `keyUpToSequence()` for key-release events |
| 4 — Alternate keys | bit 2 | Appends `[:shifted[:base]]` codepoint sub-parameters to distinguish the physical key from its shifted/base variants |
| 8 — All keys as escape codes | bit 3 | Encodes all key presses as `CSI u` — including unmodified printable characters (`a` → `\x1b[97;1u`) and functional keys (`Enter` → `\x1b[13;1u`, `Tab` → `\x1b[9;1u`, `Backspace` → `\x1b[127;1u`) that would otherwise produce literal bytes. No-op without flag 1. |
| 16 — Associated text | bit 4 | Appends a third semicolon-delimited parameter group containing the Unicode codepoint(s) of the text that the key would insert (e.g., `a` → `\x1b[97;1;97u`). Non-text keys (arrows, F-keys, Escape) receive no third parameter. No-op without flag 1. |

Flags are independently composable via bitwise OR. Example: `setKittyFlags(1 | 8 | 16)` enables disambiguate + report all keys + associated text.

```ts
import { InputHandler } from '`@next_term/web`';

const input = new InputHandler({ onData: (seq) => socket.send(seq) });

// Enable all five flags:
input.setKittyFlags(1 | 2 | 4 | 8 | 16);
```

**Encoding comparison (flag 1+8+16 active):**

| Key | Legacy | Flag 1 | Flags 1+8 | Flags 1+8+16 |
|-----|--------|--------|-----------|-------------|
| `a` | `a` | `a` | `\x1b[97;1u` | `\x1b[97;1;97u` |
| Enter | `\r` | `\r` | `\x1b[13;1u` | `\x1b[13;1;13u` |
| Ctrl+a | `\x01` | `\x1b[97;5u` | `\x1b[97;5u` | `\x1b[97;5;97u` |

When using `WebTerminal`, Kitty flag changes received from the remote application are automatically propagated to `InputHandler` via `syncParserModes()` — no manual wiring is needed.

**Mouse and touch:** `InputHandler` translates mouse events to X10/normal/button/any-event tracking sequences and handles touch events for React Native compatibility. **Bracketed paste:** wraps pasted content in `ESC[200~` / `ESC[201~` markers and strips any nested markers from the pasted text to prevent injection attacks.

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) maintains a parallel DOM that mirrors the terminal's cell content for screen readers. See [[Accessibility]] for details.

## Addons

See the [[Web Package#Addons|Web-Package#Addons]] section below.

---

## Addons

Addons are loaded via `terminal.loadAddon(addon)` and implement the `ITerminalAddon` interface:

```ts
interface ITerminalAddon {
  activate(terminal: WebTerminal): void;
  dispose(): void;
}
```

**SearchAddon** ([`addons/search.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/search.ts)) — regex-capable text search across the visible grid:

```ts
import { SearchAddon } from '`@next_term/web`';

const search = new SearchAddon();
terminal.loadAddon(search);

// Find next match (returns SearchMatch or null)
const match = search.findNext('error', { caseSensitive: false, regex: true });
// Find previous match
const prev = search.findPrevious('error');
// Find all matches in the current view
const all = search.findAll('warning');
```

`SearchMatch` contains `{ row, startCol, endCol }`. Pass the result to `terminal.setHighlights()` to render highlighted ranges.

**WebLinksAddon** ([`addons/web-links.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/web-links.ts)) — auto-detects `(redacted) and `https://` URLs in terminal output and makes them clickable:

```ts
import { WebLinksAddon } from '`@next_term/web`';

const links = new WebLinksAddon();
terminal.loadAddon(links);
// Links are highlighted and open in a new tab on click
```

**FitAddon** ([`addons/fit.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/fit.ts)) — resizes the terminal to fill its container:

```ts
import { FitAddon } from '`@next_term/web`';

const fit = new FitAddon();
terminal.loadAddon(fit);

// Fit to container
fit.fit();

// Get dimensions without resizing
const { cols, rows } = fit.proposeDimensions() ?? {};

// Auto-fit on window resize
window.addEventListener('resize', () => fit.fit());
```

Alternatively, set `autoFit: true` on the `Terminal` React component to have fitting handled automatically.
