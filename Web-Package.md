`@react-term/web` provides the full browser-side rendering stack: the `WebTerminal` orchestrator, parser and render workers, WebGL2 and Canvas 2D renderers, input handling, accessibility, and the addon system.

Source: [`packages/web/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/web/src)

## WebTerminal

[`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) is the main entry point for the web layer. It coordinates the parser worker (via `WorkerBridge`), the render worker (via `RenderBridge`), input handling, accessibility, and the addon system.

```ts
import { WebTerminal } from '`@react-term/web`';

const terminal = new WebTerminal(containerElement, {
  cols: 80,
  rows: 24,
  fontSize: 14,
  fontFamily: 'monospace',
  onData: (data) => websocket.send(data),
  onResize: ({ cols, rows }) => websocket.resize(cols, rows),
});
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `cols` | `number` | `80` | Terminal columns |
| `rows` | `number` | `24` | Terminal rows |
| `fontSize` | `number` | `14` | Font size in pixels |
| `fontFamily` | `string` | `'monospace'` | Font family |
| `theme` | `Theme` | VS Code dark+ | Color theme |
| `scrollback` | `number` | `1000` | Scrollback lines |
| `useWorker` | `boolean` | `true` | Enable parser Web Worker |
| `renderer` | `'webgl2' \| 'canvas2d'` | `'webgl2'` | Renderer hint |
| `renderMode` | `'auto' \| 'offscreen' \| 'main'` | `'auto'` | Render thread strategy |
| `onData` | `(data: Uint8Array) => void` | — | PTY input callback |
| `onResize` | `({ cols, rows }) => void` | — | Resize callback |
| `onTitleChange` | `(title: string) => void` | — | OSC 0/1/2 title callback |

### Methods

| Method | Description |
|--------|-------------|
| `write(data)` | Write bytes to the terminal |
| `resize(cols, rows)` | Resize the terminal |
| `focus()` / `blur()` | Manage focus |
| `loadAddon(addon)` | Load an `ITerminalAddon` |
| `setHighlights(ranges)` | Set renderer highlight ranges (used by SearchAddon) |
| `dispose()` | Tear down workers, listeners, and canvas |

### Synchronized Output (DEC Mode 2026)

`WebTerminal` handles DEC mode 2026 automatically for main-thread Canvas 2D rendering. When the parser reports mode activation, `WebTerminal` calls `stopRenderLoop()` to pause the render loop; on deactivation it calls `startRenderLoop()` and flushes one immediate frame. This produces flicker-free rendering of batched terminal output.

The offscreen render worker manages its own render loop independently and is not affected by this gating. See [[Core-Package#DEC-Mode-2026--Synchronized-Output]] for the `setSyncOutputCallback` API.

## WorkerBridge

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the parser worker lifecycle:

- Spawns the parser Web Worker and transfers the `SharedArrayBuffer`
- Falls back to `Transferable` chunks when SAB is unavailable
- Implements flow control with HIGH=500 KB / LOW=100 KB watermarks to prevent unbounded memory growth
- Forwards `onData`, `onResize`, `onTitleChange`, and mode-change callbacks from the worker to the main thread

## RenderBridge

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) manages the render worker when `OffscreenCanvas` is available:

- Transfers the canvas via `transferControlToOffscreen()`
- Sends font, theme, and size configuration to the render worker
- Forwards dirty-row notifications from the SAB dirty flags
- Falls back gracefully when `OffscreenCanvas` is not supported

## Renderers

### Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback. It uses the 2D Canvas API and works in all environments.

### WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) uses WebGL2 for GPU-accelerated rendering:

- **Alpha-only glyph atlas** — glyphs are rendered as alpha-only textures; color is applied at render time via shader multiplication, avoiding per-color glyph duplication (same pattern as Warp/Zed)
- **Instanced rendering** — all cells drawn in 2 draw calls per frame (background quads + foreground glyphs)
- **SharedWebGLContext** — one `WebGLRenderingContext` shared across all panes via `gl.scissor()` + `gl.viewport()`, bypassing Chrome's 16-context limit

## InputHandler

[`InputHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/input-handler.ts) converts browser input events to VT sequences:

- Keyboard input — translates `KeyboardEvent` to PTY sequences
- Mouse input — handles mouse protocols (X10, normal, button, any)
- Touch input — gesture-based scroll and selection
- Clipboard — `sendPastedText()` handles bracketed paste mode

### Bracketed Paste Security

When bracketed paste mode (DEC mode 2004) is enabled, `sendPastedText()` strips any `ESC[200~` or `ESC[201~` sequences embedded in the pasted content before wrapping the text in bracket-paste markers. This prevents terminal injection attacks where a crafted clipboard payload could prematurely terminate the paste region or inject arbitrary sequences.

```ts
// Automatic — no user API change required
terminal.sendPastedText(text);
// Strips nested ESC[200~/ESC[201~ markers, then wraps:
// \x1b[200~ + sanitized_text + \x1b[201~
```

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) maintains a parallel DOM alongside the canvas element. See [[Accessibility]] for details.

## Data Flow

The following sequence diagram shows how data flows from `WebTerminal.write()` through the worker pipeline to the rendered canvas.

```mermaid
sequenceDiagram
  participant App
  participant WebTerminal
  participant WorkerBridge
  participant ParserWorker
  participant SAB as SharedArrayBuffer
  participant RenderWorker

  App->>WebTerminal: write(data)
  WebTerminal->>WorkerBridge: enqueue(data)
  WorkerBridge->>ParserWorker: postMessage(chunk)
  ParserWorker->>SAB: write cells + mark dirty rows
  ParserWorker->>WorkerBridge: postMessage(parsed)
  WorkerBridge->>WebTerminal: onDirty(rows)
  WebTerminal->>RenderWorker: render(dirtyRows)
  RenderWorker->>SAB: read cells
  RenderWorker-->>canvas: draw frame
```

## Addons

Addons are loaded via `WebTerminal.loadAddon(addon)`.

### SearchAddon

Provides regex-based text search with highlighted matches.

```ts
import { SearchAddon } from '`@react-term/web`';

const search = new SearchAddon();
terminal.loadAddon(search);

const match = search.findNext('error', { caseSensitive: false, regex: true });
search.findPrevious('error');
search.clearSearch();           // remove highlights
const current = search.getCurrentMatch();  // { row, col, length } | null
```

`SearchOptions`:

| Option | Type | Description |
|--------|------|-------------|
| `caseSensitive` | `boolean` | Case-sensitive match |
| `regex` | `boolean` | Treat query as a regular expression |
| `wholeWord` | `boolean` | Match whole words only |

### WebLinksAddon

Auto-detects URLs in terminal output and makes them clickable.

```ts
import { WebLinksAddon } from '`@react-term/web`';

const webLinks = new WebLinksAddon();
terminal.loadAddon(webLinks);
// URLs are now clickable; Ctrl+click (or Cmd+click on macOS) opens the link
```

### FitAddon

Auto-sizes the terminal's `cols`/`rows` to fill its container element.

```ts
import { FitAddon } from '`@react-term/web`';

const fit = new FitAddon();
terminal.loadAddon(fit);
fit.fit(); // call after container resize
```

Typically used with a `ResizeObserver` on the container, or via the `autoFit` prop on the React [[React-Package|Terminal]] component.
