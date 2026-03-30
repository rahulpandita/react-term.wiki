The `@react-term/web` package provides the browser rendering stack: `WebTerminal` as the main entry point, Web Worker bridges for off-main-thread parsing and rendering, two renderer backends, an input handler, accessibility support, and the addon system. Source: [`packages/web/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/web/src).

## Component Overview

```mermaid
flowchart LR
  WT["WebTerminal"] --> WB["WorkerBridge\n(parser worker)"] & RB["RenderBridge\n(render worker)"] & IH["InputHandler"] & AM["AccessibilityManager"]
  WT -->|fallback| CR["Canvas2DRenderer"]
  WT -->|main-thread WebGL| WR["WebGLRenderer"]
  WB -->|SAB| SAB[("SharedArrayBuffer")]
  RB -->|SAB| SAB
  RB --> OC["OffscreenCanvas"]
```

## WebTerminal

[`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) is the top-level class for the web package. It orchestrates all sub-systems and is the object wrapped by `@react-term/react`'s `Terminal` component.

```ts
import { WebTerminal } from '`@react-term/web`';

const terminal = new WebTerminal(container, {
  cols: 80,
  rows: 24,
  fontSize: 14,
  fontFamily: "'Menlo', monospace",
  theme: { background: '#1e1e1e', foreground: '#d4d4d4' },
  scrollback: 1000,
  renderer: 'auto',   // 'auto' | 'webgl' | 'canvas2d'
  renderMode: 'auto', // 'auto' | 'offscreen' | 'main'
  useWorker: true,    // false forces main-thread parsing
  onData: (data) => socket.send(data),
  onResize: ({ cols, rows }) => pty.resize(cols, rows),
  onTitleChange: (title) => (document.title = title),
});

terminal.write(data);      // Uint8Array or string
terminal.resize(120, 40);
terminal.setTheme(theme);
terminal.setFont(16, 'monospace');
terminal.loadAddon(addon);
terminal.dispose();
```

## WorkerBridge

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the parser Web Worker lifecycle and provides flow control:

- **Initialization** — sends `init` message with `cols`, `rows`, `scrollback`, and optionally the `SharedArrayBuffer`
- **SAB path** — worker writes directly into the shared buffer; flush messages carry only cursor deltas
- **Transferable path** — worker transfers a full `ArrayBuffer` snapshot on each flush (SAB unavailable)
- **Flow control** — pauses forwarding new chunks when pending bytes > 500 KB HIGH watermark; resumes at < 100 KB LOW watermark; queued chunks are flushed in order

## RenderBridge

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) manages the render Web Worker:

- Transfers `OffscreenCanvas` control to the worker on start
- Relays cursor state, selection ranges, theme changes, font changes, and resize events via `postMessage`
- Feature detection via `canUseOffscreenCanvas()` — checks for `transferControlToOffscreen` support

## Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback renderer. It implements the `IRenderer` interface using the 2D Canvas API:

- Measures cell dimensions from font metrics
- Renders backgrounds and glyphs in a single pass per dirty row
- Supports selection highlighting, search highlights, and cursor rendering
- Builds a full 256-color palette (0–15 from theme, 16–231 6×6×6 cube, 232–255 grayscale ramp)

## WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) is the high-performance backend, inspired by Alacritty and Warp:

- **2 draw calls per frame** — one instanced pass for cell backgrounds, one for foreground glyphs
- **Alpha-only glyph atlas** — each glyph is stored as a grayscale alpha texture; color is applied at render time via shader multiplication, eliminating per-color glyph duplication
- **Instanced rendering** — `drawElementsInstanced` renders all visible cells in a single GPU command per pass
- **`SharedWebGLContext`** — a single `WebGL2RenderingContext` shared across multiple `WebGLRenderer` instances, using `gl.scissor()` and `gl.viewport()` per pane to bypass Chrome's 16-context limit

## InputHandler

[`InputHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/input-handler.ts) translates DOM keyboard, mouse, and touch events into VT escape sequences. It reads mode flags (`applicationCursorKeys`, `applicationKeypad`, `bracketedPasteMode`, `mouseProtocol`, `mouseEncoding`) from the parser state to select the correct encoding.

## Addons

Addons are loaded via `terminal.loadAddon(addon)` and implement the `ITerminalAddon` interface (`activate(terminal)` / `dispose()`).

### SearchAddon

[`SearchAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/search.ts) provides regex text search across all visible rows.

```ts
import { SearchAddon } from '`@react-term/web`';

const search = new SearchAddon();
terminal.loadAddon(search);

const matches = search.findAll('error', { caseSensitive: false, regex: true });
// matches: Array<{ row, startCol, endCol }>

search.findNext('error', { wholeWord: true });
search.findPrevious('error');
search.clearHighlights();
```

### WebLinksAddon

[`WebLinksAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/web-links.ts) auto-detects `(redacted) and `https://` URLs in terminal output and exposes them as `LinkMatch` objects.

```ts
import { WebLinksAddon } from '`@react-term/web`';

const links = new WebLinksAddon();
terminal.loadAddon(links);

const found = links.findLinks();
// found: Array<{ row, startCol, endCol, url }>
```

### FitAddon

[`FitAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/fit.ts) calculates and applies dimensions that fill the terminal's container element.

```ts
import { FitAddon } from '`@react-term/web`';

const fit = new FitAddon();
terminal.loadAddon(fit);

fit.fit();                     // resize terminal to container
fit.proposeDimensions();       // { cols, rows } without resizing
```
