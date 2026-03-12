The `@react-term/web` package is the browser-side terminal implementation. It orchestrates `@react-term/core`'s parser and buffers with WebGL2/Canvas 2D rendering, Web Worker communication, input handling, accessibility, and addons.

Source: [`packages/web/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/web/src)

## WebTerminal

[`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) is the main entry point. It is a plain class (not a React component) that takes an `HTMLElement` container and wires together the renderer, worker bridges, input handler, and accessibility manager.

```ts
const terminal = new WebTerminal(containerElement, {
  cols: 80,
  rows: 24,
  fontSize: 14,
  fontFamily: "'Menlo', monospace",
  renderer: 'auto',      // 'auto' | 'webgl' | 'canvas2d'
  renderMode: 'auto',    // 'auto' | 'offscreen' | 'main'
  useWorker: true,
  onData: (bytes) => ws.send(bytes),
  onResize: ({ cols, rows }) => ws.send(`resize:${cols}x${rows}`),
  onTitleChange: (title) => document.title = title,
});

terminal.write('Hello, World!\r\n');
terminal.resize(120, 40);
terminal.dispose();
```

**`WebTerminalOptions` reference:**

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `cols` | `number` | `80` | Initial column count |
| `rows` | `number` | `24` | Initial row count |
| `fontSize` | `number` | `14` | Font size in pixels |
| `fontFamily` | `string` | Menlo/DejaVu/Consolas | CSS font family |
| `theme` | `Partial(Theme)` | VS Code Dark+ | Color theme |
| `scrollback` | `number` | `1000` | Max scrollback lines |
| `devicePixelRatio` | `number` | `window.devicePixelRatio` | DPR for HiDPI |
| `useWorker` | `boolean` | `true` when SAB available | Run VT parser in a Worker |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Where the render loop runs |
| `onData` | `(data: Uint8Array) => void` | — | User input callback |
| `onResize` | `(size) => void` | — | Resize callback |
| `onTitleChange` | `(title: string) => void` | — | OSC title change callback |

## WorkerBridge

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the lifecycle of the parser Web Worker and routes data between the main thread and worker.

When SAB is available, the worker writes parsed cells directly into the shared buffer. When SAB is unavailable, the worker serializes dirty rows and transfers them back as `ArrayBuffer` via structured clone.

**Flow control** prevents unbounded memory growth when the PTY produces data faster than the worker can parse:

```mermaid
sequenceDiagram
  participant MT as Main Thread
  participant WB as WorkerBridge
  participant PW as Parser Worker
  MT->>WB: write(bytes)
  WB->>PW: postMessage({type:'write'}, [buffer])
  Note over WB: pendingBytes += len
  Note over WB: pause if > 500 KB
  PW-->>WB: {type:'flush', bytesProcessed, cursor}
  Note over WB: pendingBytes -= bytesProcessed
  Note over WB: resume if < 100 KB
  WB->>MT: onFlush(isAlternate)
```

| Constant | Value | Description |
|----------|-------|-------------|
| `HIGH_WATERMARK` | 500 KB | Pause writes above this threshold |
| `LOW_WATERMARK` | 100 KB | Resume writes below this threshold |

## RenderBridge

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) manages the render Web Worker. It transfers an `OffscreenCanvas` to the worker via `transferControlToOffscreen()`, then relays cursor, selection, theme, font, and resize updates as structured messages.

Requires both SAB and `OffscreenCanvas` support. Falls back gracefully when unavailable.

**Messages sent to the render worker:**

| Type | Payload | Purpose |
|------|---------|--------|
| `init` | canvas, sharedBuffer, cols, rows, theme, font | Start the render loop |
| `update` | cursor, selection | Sync cursor/selection state |
| `resize` | cols, rows, sharedBuffer | Handle terminal resize |
| `theme` | theme | Update color theme |
| `font` | fontSize, fontFamily | Update font settings |
| `dispose` | — | Shut down the worker |

## Renderers

Both renderers implement the [`IRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) interface: `attach`, `render`, `resize`, `setTheme`, `setSelection`, `setHighlights`, `getCellSize`, `dispose`.

**Canvas2DRenderer** — universal fallback using the 2D canvas API. Draws backgrounds and glyphs row by row on each frame. Works in all browsers and in Workers via OffscreenCanvas.

**WebGLRenderer** — high-performance backend using WebGL2 instanced rendering:
- Two draw calls per frame: one for background quads, one for foreground glyphs
- Alpha-only glyph texture atlas (`GlyphAtlas`) — color applied per-instance via shader multiplication
- Cache key: `codepoint + bold + italic` — no duplication across colors
- `drawElementsInstanced` for both passes

## SharedWebGLContext

[`SharedWebGLContext`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/shared-context.ts) allows multiple terminal panes to share a single WebGL2 context, bypassing Chrome's 16-context-per-page limit. Each registered pane provides its `CellGrid`, `CursorState`, and a viewport rectangle; the shared context uses `gl.viewport()` and `gl.scissor()` to render into the correct region of the canvas.

## Addons

Addons extend `WebTerminal` functionality. Load them via `terminal.loadAddon(addon)`.

```ts
import { SearchAddon, WebLinksAddon, FitAddon } from '`@react-term/web`';

const searchAddon = new SearchAddon();
terminal.loadAddon(searchAddon);

// Find next occurrence (supports regex, case-sensitive, whole-word)
const match = searchAddon.findNext('error', { regex: true });
// → { row: 5, startCol: 12, endCol: 16 } or null

searchAddon.findPrevious('error');
searchAddon.clearSearch();

const webLinksAddon = new WebLinksAddon((url) => window.open(url));
terminal.loadAddon(webLinksAddon);
// Links are highlighted on hover and opened on click

const fitAddon = new FitAddon();
terminal.loadAddon(fitAddon);
fitAddon.fit();                     // Resize to container
const dims = fitAddon.proposeDimensions(); // → { cols, rows } or null
```

**SearchAddon** ([`packages/web/src/addons/search.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/search.ts)) — searches all visible rows using a `RegExp`. Matches are highlighted via `terminal.setHighlights()`. The current match is distinguished from all other matches.

**WebLinksAddon** ([`packages/web/src/addons/web-links.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/web-links.ts)) — detects `(redacted) and `https://` URLs in terminal output, highlights them on hover, and invokes a configurable handler on click (defaults to `window.open`).

**FitAddon** ([`packages/web/src/addons/fit.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/fit.ts)) — calculates the largest `cols × rows` that fits inside the terminal's container element and resizes the terminal accordingly.
