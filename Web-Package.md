The `@react-term/web` package provides the browser-side terminal engine: the [`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) orchestrator, off-main-thread parser and render workers, two renderer backends, input handling, accessibility support, and a composable addon system.

## WebTerminal

[`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) is the central class that wires together all subsystems. It creates the `(canvas)` element, owns the `BufferSet`, selects and initialises the appropriate worker bridges and renderer, and exposes the public API.

```ts
import { WebTerminal } from '`@react-term/web`';

const term = new WebTerminal(containerElement, {
  cols: 80,
  rows: 24,
  fontSize: 14,
  fontFamily: '"Cascadia Code", monospace',
  scrollback: 1000,
  useWorker: true,       // use parser worker (default: SAB_AVAILABLE)
  renderer: 'auto',      // 'auto' | 'webgl' | 'canvas2d'
  renderMode: 'auto',    // 'auto' | 'offscreen' | 'main'
  onData: (bytes) => pty.write(bytes),
  onResize: ({ cols, rows }) => pty.resize(cols, rows),
  onTitleChange: (title) => { document.title = title; },
});
```

### Key methods

| Method | Description |
|---|---|
| `write(data: string \| Uint8Array)` | Send VT data from the PTY to the terminal |
| `resize(cols, rows)` | Resize the terminal grid |
| `fit()` | Auto-size to the container element |
| `focus()` / `blur()` | Focus or blur the hidden input textarea |
| `setTheme(partial)` | Update the colour theme at runtime |
| `setFont(fontSize, fontFamily)` | Change the font without recreating the terminal |
| `getCellSize()` | Return `{ width, height }` in device pixels |
| `loadAddon(addon)` | Attach an addon (see [[Web-Package#Addons]]) |
| `dispose()` | Tear down all workers, canvas, and event listeners |

## Data-flow: write path

The following sequence shows how PTY bytes move from `WebTerminal.write()` through the worker boundary to the canvas.

```mermaid
sequenceDiagram
  participant App
  participant WebTerminal
  participant WorkerBridge
  participant ParserWorker
  participant SharedArrayBuffer
  participant RenderBridge
  participant RenderWorker

  App->>WebTerminal: write(bytes)
  WebTerminal->>WorkerBridge: write(bytes)
  WorkerBridge->>ParserWorker: postMessage(bytes) [flow-controlled]
  ParserWorker->>SharedArrayBuffer: VTParser mutates CellGrid
  ParserWorker-->>WorkerBridge: ack (watermark)
  SharedArrayBuffer-->>RenderWorker: dirty-row bits polled
  RenderWorker->>RenderBridge: frame rendered on OffscreenCanvas
```

When `SharedArrayBuffer` is unavailable, the parser worker transfers a cloned `Uint8Array` back to the main thread, which applies it to a main-thread `CellGrid` before the renderer reads it.

## WorkerBridge

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the lifecycle of the parser `Worker` and enforces flow control with a high/low watermark scheme to prevent unbounded memory growth when the PTY produces data faster than the parser can consume it.

- **SAB path** — the shared `CellGrid` buffer is passed to the worker at initialisation; the worker writes cells directly with no copy on the return path.
- **Transferable path** — when `SharedArrayBuffer` is unavailable, the worker transfers an `ArrayBuffer` snapshot back to the main thread after each parse batch.

## RenderBridge

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) owns the `OffscreenCanvas` render worker. On construction it calls `canUseOffscreenCanvas()` to detect browser support, then transfers the canvas to the worker and sends it a `SharedArrayBuffer`-backed `CellGrid` reference so the render loop runs entirely off the main thread.

## Renderers

### WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) uses WebGL2 instanced rendering to draw the terminal in two draw calls per frame:

1. **Background pass** — one instanced quad per cell encoding background colour.
2. **Glyph pass** — one instanced quad per cell sampling from an alpha-only glyph atlas.

The glyph atlas is built lazily: glyphs are rasterised into an `OffscreenCanvas` and uploaded to a `WebGLTexture` on first use.

`SharedWebGLContext` allows multiple `WebGLRenderer` instances to share a single GL context, working around the Chrome limit of 16 active WebGL contexts per page (relevant for multi-pane layouts).

### Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback. It uses the 2D Canvas API and requires no special browser capabilities. The renderer auto-detects support and is selected when WebGL2 or `OffscreenCanvas` are not available.

## InputHandler

[`InputHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/input-handler.ts) captures keyboard, mouse, touch, and clipboard events. It uses a hidden `(textarea)` as the focus target — essential for triggering the virtual keyboard on iOS Safari and Android Chrome.

### Configuration methods

| Method | Description |
|---|---|
| `attach(container, cellWidth, cellHeight)` | Mount the textarea and register event listeners |
| `setBracketedPasteMode(enabled)` | Wrap paste events in `ESC[200~` / `ESC[201~` |
| `setMouseProtocol(protocol)` | `'none'` \| `'x10'` \| `'normal'` \| `'button'` \| `'any'` |
| `setMouseEncoding(encoding)` | `'default'` \| `'utf8'` \| `'sgr'` \| `'urxvt'` |
| `setSendFocusEvents(enabled)` | Emit `ESC[I` / `ESC[O` on focus/blur |
| `setApplicationCursorKeys(enabled)` | Switch cursor-key sequences to SS3 form (`ESC O A`) |
| `setKittyFlags(flags)` | Set Kitty keyboard protocol flags (see below) |
| `updateCellSize(w, h)` | Keep touch-to-cell mapping in sync after resize |

### Kitty keyboard protocol

`InputHandler` implements the **Kitty keyboard protocol** ([`packages/web/src/input-handler.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/input-handler.ts)). The active flag set is mirrored from `VTParser.kittyFlags` and updated by calling `setKittyFlags(flags)`.

**Flag 1 — disambiguate escape codes**

When bit 1 is set (`kittyFlags & 1`), `keyToSequence()` delegates to the internal `_keyToSequenceKitty()` path, which uses CSI u encoding to make previously ambiguous keys uniquely identifiable:

| Key | Legacy sequence | Kitty disambiguate |
|---|---|---|
| Escape | `\x1b` | `\x1b[27u` |
| Ctrl+a | `\x01` | `\x1b[97;5u` |
| Alt+a | `\x1ba` | `\x1b[97;3u` |
| Ctrl+Alt+a | — | `\x1b[97;7u` |
| Shift+Tab | `\x1b[Z` | `\x1b[9;2u` |
| Ctrl+ArrowUp | — | `\x1b[1;5A` |
| Shift+Delete | — | `\x1b[3;2~` |
| Ctrl+F1 | — | `\x1b[1;5P` |

The modifier wire value is `1 + bitmask` where the bitmask is shift=1, alt=2, ctrl=4. Unmodified keys that are unambiguous in legacy encoding (plain arrow keys, Enter, Backspace) are passed through unchanged.

The flag can be toggled at runtime:

```ts
// Enable disambiguate mode
term.inputHandler.setKittyFlags(1);

// Restore legacy mode
term.inputHandler.setKittyFlags(0);
```

`VTParser` fires the registered `onKittyFlags` callback when it processes a CSI =/>/</?  u sequence, which the worker bridge forwards to `InputHandler.setKittyFlags()` so the flag stays in sync with the PTY-side state.

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) maintains a parallel ARIA DOM alongside the canvas so screen readers can announce terminal output. It throttles DOM updates to avoid layout thrashing and uses `role="log"` with `aria-live="polite"` on the output container. See [[Accessibility]] for full details.

## Addons

Addons implement `ITerminalAddon` and are registered via `WebTerminal.loadAddon(addon)`.

### SearchAddon

```ts
import { SearchAddon } from '`@react-term/web`/addons';

const search = new SearchAddon();
term.loadAddon(search);

// Find all matches
const matches = search.findAll('error', { caseSensitive: false, regex: false });
// Highlight them on the canvas
term.setHighlights(matches.map(m => ({ row: m.row, startCol: m.startCol, endCol: m.endCol })));
```

`SearchAddon` walks every row of the active `CellGrid` using `extractRowText`, builds a regex from the query, and returns an array of `SearchMatch` objects (`{ row, startCol, endCol }`). Options: `caseSensitive`, `wholeWord`, `regex`.

### WebLinksAddon

```ts
import { WebLinksAddon } from '`@react-term/web`/addons';

const links = new WebLinksAddon({
  handler: (url) => window.open(url, '_blank'),
});
term.loadAddon(links);
```

`WebLinksAddon` scans each row for `(redacted) and `https://` URLs using a built-in regex and calls the configured `handler` when the user clicks a detected link.

### FitAddon

```ts
import { FitAddon } from '`@react-term/web`/addons';

const fit = new FitAddon();
term.loadAddon(fit);

// Resize terminal to fill container
const dims = fit.proposeDimensions();
if (dims) term.resize(dims.cols, dims.rows);

// Re-fit on window resize
window.addEventListener('resize', () => {
  const d = fit.proposeDimensions();
  if (d) term.resize(d.cols, d.rows);
});
```

`FitAddon.proposeDimensions()` reads the container element's `clientWidth`/`clientHeight` and divides by the current cell size to compute the maximum integer column and row count that fits without overflow. Returns `null` if the terminal is not yet attached.
