The [`@next_term/web`](https://github.com/rahulpandita/react-term/tree/main/packages/web) package provides the browser-side terminal: the `WebTerminal` orchestrator, Web Worker bridges, WebGL2 and Canvas 2D renderers, input handling, accessibility, and the addon system.

## Write Data Flow

The sequence below shows how terminal data flows from `WebTerminal.write()` to pixels on screen in Full Worker mode:

```mermaid
sequenceDiagram
  participant App
  participant WebTerminal
  participant WorkerBridge
  participant ParserWorker
  participant SAB as SharedArrayBuffer
  participant RenderWorker
  participant Canvas

  App->>WebTerminal: write(data)
  WebTerminal->>WorkerBridge: write(data)
  WorkerBridge->>ParserWorker: postMessage {type:'write', data}
  ParserWorker->>SAB: VTParser writes cells + dirty bits
  ParserWorker->>WorkerBridge: postMessage {type:'flush'}
  WorkerBridge->>WebTerminal: onFlush()
  WebTerminal->>RenderWorker: updateCursor(cursor)
  RenderWorker->>SAB: read dirty rows
  RenderWorker->>Canvas: WebGL2 draw calls
```

## WebTerminal

[`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) is the main entry point. It:

- Creates a `BufferSet` and `VTParser` (on main thread or in a worker)
- Starts the `WorkerBridge` and/or `RenderBridge` based on feature detection
- Manages the scrollback viewport and scrollbar overlay
- Coordinates theme and font updates across renderers
- Implements the addon lifecycle (`loadAddon()` / `disposeAddon()`)

**Constructor options (`WebTerminalOptions`):**

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `cols` | `number` | `80` | Terminal columns |
| `rows` | `number` | `24` | Terminal rows |
| `fontSize` | `number` | `14` | Font size in px |
| `fontFamily` | `string` | Menlo/DejaVu/Consolas | Font family |
| `theme` | `Partial(Theme)` | VS Code Dark | Color theme |
| `scrollback` | `number` | `1000` | Scrollback lines |
| `useWorker` | `boolean` | auto | Enable parser Web Worker |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Render thread mode |
| `onData` | `(data: Uint8Array) => void` | — | Input callback |
| `onResize` | `(size) => void` | — | Resize callback |
| `onTitleChange` | `(title: string) => void` | — | Title change callback |

## WorkerBridge

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the parser `Worker` lifecycle:

- Sends the `SharedArrayBuffer` to the worker at init time (when SAB is available)
- Implements watermark-based flow control: **pauses writes** at 500 KB pending, **resumes** at 100 KB
- Buffers writes in `writeQueue` while paused
- Falls back to `Transferable ArrayBuffer` flushes when SAB is not available

## RenderBridge

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) manages the render `Worker`:

- Transfers the `HTMLCanvasElement` to the worker via `transferControlToOffscreen()`
- Relays cursor and selection state via lightweight `postMessage` calls
- Forwards theme, font, and resize commands to the render worker

## Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback renderer. It draws cell backgrounds and glyphs using the 2D Canvas API. It builds a full 256-color palette at construction time and re-renders only dirty rows on each animation frame.

## WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) is the high-performance backend:

- **Two draw calls per frame**: one instanced pass for backgrounds, one for foreground glyphs
- **Alpha-only glyph atlas** (`GlyphAtlas`) — glyphs are rasterized in grayscale to an `OffscreenCanvas` texture; foreground color is applied in the shader via multiplication, so one glyph atlas entry covers all colors
- **Instance buffers** — pre-allocated `Float32Array` buffers hold per-cell position, color, and UV data; only dirty rows trigger buffer updates
- Falls back to `Canvas2DRenderer` when WebGL2 context creation fails

## SharedWebGLContext

[`SharedWebGLContext`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/shared-context.ts) solves Chrome's 16-WebGL-context-per-page limit for multi-pane layouts:

- Maintains a single `WebGL2RenderingContext` on a shared overlay canvas
- Each registered terminal provides its `CellGrid`, cursor, and a viewport rectangle
- Uses `gl.viewport()` and `gl.scissor()` to partition the canvas into per-pane regions
- All panes are rendered in a single `requestAnimationFrame` callback

## InputHandler

[`InputHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/input-handler.ts) captures keyboard, mouse, and touch input:

- Uses a hidden `(textarea)` to capture keyboard input — required for virtual keyboard support on iOS/Android
- Translates key events to VT sequences including application cursor key mode, modifier encoding, and the full Kitty keyboard protocol
- Delegates touch gestures to `GestureHandler` (from `@next_term/core`) for tap-to-focus, pan-to-scroll, long-press selection, and pinch-to-zoom
- Implements mouse tracking protocols (`x10`, `vt200`, `drag`, `any`) with both default and SGR encoding

## Addons

### SearchAddon

[`SearchAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/search.ts) provides regex text search over the visible terminal grid.

```ts
import { SearchAddon } from '`@next_term/web`';

const search = new SearchAddon();
terminal.loadAddon(search);

// Find next match
search.findNext('error', { caseSensitive: false, regex: true });
// Find previous match
search.findPrevious('error');
// Clear all highlights
search.clearHighlights();
```

`findNext()` / `findPrevious()` return a `SearchMatch | null` (`{ row, startCol, endCol }`).

### WebLinksAddon

[`WebLinksAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/web-links.ts) detects `(redacted) and `https://` URLs in the terminal output and exposes them as `LinkMatch[]` (`{ row, startCol, endCol, url }`).

```ts
import { WebLinksAddon } from '`@next_term/web`';

const links = new WebLinksAddon();
terminal.loadAddon(links);

// Get all detected links
const matches = links.getLinks();
```

### FitAddon

[`FitAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/fit.ts) resizes the terminal to fill its container element.

```ts
import { FitAddon } from '`@next_term/web`';

const fit = new FitAddon();
terminal.loadAddon(fit);

// Resize terminal to container
fit.fit();

// Or just calculate dimensions without resizing
const dims = fit.proposeDimensions(); // { cols, rows } | null
```

All three addons implement the `ITerminalAddon` interface (`activate(terminal)` / `dispose()`) and are registered via `terminal.loadAddon(addon)`.
