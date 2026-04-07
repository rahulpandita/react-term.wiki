The `@next_term/web` package provides the browser-side terminal orchestration layer, including worker management, rendering, input handling, and accessibility. Source: [packages/web/src/](https://github.com/rahulpandita/react-term/tree/main/packages/web/src)

## Overview

The central class is [`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts), which coordinates the parser worker, render worker, input handling, and accessibility into a single cohesive API.

The diagram below shows the write data flow from application code through the workers to the canvas:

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
    WorkerBridge->>ParserWorker: WriteMessage (transferable)
    ParserWorker->>SAB: Update cell grid + dirty bits
    ParserWorker->>WorkerBridge: FlushMessage
    WorkerBridge->>WebTerminal: onFlush(isAlternate)
    WebTerminal->>RenderWorker: Render signal
    RenderWorker->>SAB: Read dirty rows
    RenderWorker->>Canvas: drawElementsInstanced (WebGL2)
```

## WebTerminal

[`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) is the main orchestrator. It manages the terminal lifecycle and exposes the public API.

**Constructor options:**

| Option | Type | Description |
|--------|------|-------------|
| `cols` | `number` | Terminal column count |
| `rows` | `number` | Terminal row count |
| `theme` | `Theme` | Color scheme |
| `useWorker` | `boolean` | Enable off-main-thread parsing |
| `renderer` | `'auto' \| 'webgl' \| 'canvas2d'` | Rendering strategy |
| `renderMode` | `string` | Rendering mode override |
| `sharedContext` | `SharedWebGLContext` | Shared GL context for multi-pane |
| `paneId` | `string` | Pane identifier for shared context |
| `onData` | `(data: string) => void` | PTY data callback |
| `onResize` | `(cols, rows) => void` | Resize callback |
| `onTitleChange` | `(title: string) => void` | Title change callback |

**Key methods:**

- `write(data)` — Send data to the parser
- `resize(cols, rows)` — Resize the terminal grid
- `setTheme(theme)` — Update the color scheme
- `setFont(fontSize, fontFamily)` — Update font settings
- `loadAddon(addon)` — Attach an addon
- `focus()` / `blur()` — Manage focus state
- `getCellSize()` — Returns `{ width, height }` in pixels
- `dispose()` — Tear down the terminal and all workers

## WorkerBridge

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the VT parser Web Worker.

- Initializes the worker with a `SharedArrayBuffer` cell grid when available, or falls back to `Transferable` messages
- Implements **flow control**: pauses writes when pending bytes exceed `HIGH_WATERMARK` (2 MB) and resumes at `LOW_WATERMARK` (512 KB)
- Dispatches `FlushMessage` callbacks to `WebTerminal` after each parser batch
- Handles cursor and grid sync on resize via `updateGrid` / `updateCursor`

## RenderBridge

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) manages the OffscreenCanvas render worker.

- Detects `OffscreenCanvas` support via `canUseOffscreenCanvas()`
- Transfers canvas ownership to the worker via `start(SAB, cols, rows)`
- Exposes `updateCursor`, `setSelection`, `setTheme`, `setFont`, `resize`, and `dispose`

**`RenderBridgeOptions`:**

| Option | Type | Description |
|--------|------|-------------|
| `fontSize` | `number` | Font size in pixels |
| `fontFamily` | `string` | Font family string |
| `theme` | `Theme` | Initial color theme |
| `dpr` | `number` | Device pixel ratio |
| `onFps` | `(fps: number) => void` | Frame rate callback |
| `onError` | `(err: Error) => void` | Error callback |

## WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) is the high-performance WebGL2 backend.

### Draw Calls

Every frame uses exactly two instanced draw calls via `drawElementsInstanced`:

1. **Background pass** — fills cell background rectangles (6 floats per instance: `cellCol`, `cellRow`, `r`, `g`, `b`, `a`)
2. **Foreground pass** — renders glyphs from the atlas (12 floats per instance: position, UV coords, color, glyph size)

Only dirty rows tracked in the SharedArrayBuffer are processed per frame.

### Glyph Atlas

`GlyphAtlas` rasterizes glyphs to an `OffscreenCanvas` texture:

- Cache keyed by `glyphCacheKey(codepoint, bold, italic)`
- Starts at 512×512 and grows on demand, capped at 4096×4096
- Uploads to GPU as an RGBA texture only when dirty

### Color Parsing

`hexToFloat4(color)` converts any CSS color string to `[r, g, b, a]` in 0–1 range:

- **Fast path** — `#rrggbb` and `#rgb` hex strings are parsed directly with no canvas overhead. The default theme and 256-color ANSI palette use only hex values, so the fast path handles virtually all production traffic.
- **Universal path** — All other CSS color formats are resolved through the browser's native CSS engine via a singleton 1×1 canvas. In Web Workers the canvas is an `OffscreenCanvas`; on the main thread it is a `document.createElement('canvas')`. Invalid or fully transparent colors fall back to opaque black `[0, 0, 0, 1]`.

```typescript
hexToFloat4('#ff8000')           // fast path → [1.0, 0.502, 0.0, 1.0]
hexToFloat4('rgb(255 128 0)')    // canvas path → [1.0, 0.502, 0.0, 1.0]
hexToFloat4('rgba(255 128 0 / 0.5)') // canvas path → [1.0, 0.502, 0.0, 0.5]
hexToFloat4('hsl(30 100% 50%)')  // canvas path → [1.0, 0.502, 0.0, 1.0]
hexToFloat4('rebeccapurple')     // canvas path → [0.4, 0.2, 0.6, 1.0]
hexToFloat4('not-a-color')       // invalid → [0, 0, 0, 1.0]
```

## Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback renderer implementing the same `IRenderer` interface as `WebGLRenderer`. It renders dirty rows via the Canvas 2D API and builds a 256-color ANSI palette on initialization.

## SharedWebGLContext

[`SharedWebGLContext`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/shared-context.ts) enables multiple terminal panes to share a single WebGL2 context, bypassing Chrome's 16-context-per-page limit.

- Batches all pane instances into one buffer per frame
- Uses `gl.scissor` to confine rendering to each pane's viewport
- Detects software renderers (SwiftShader, LLVMpipe) via `WEBGL_debug_renderer_info` and falls back to per-pane Canvas2D automatically

**API:**

| Method | Description |
|--------|-------------|
| `constructor({ fontSize, fontFamily, theme })` | Create the shared context |
| `init()` | Initialize WebGL2, detect software renderer |
| `getCanvas()` | Return the shared canvas element |
| `addTerminal(id, grid, cursor)` | Register a terminal pane |
| `setViewport(id, x, y, w, h)` | Set a pane's viewport coordinates |
| `removeTerminal(id)` | Unregister a pane |
| `startRenderLoop()` / `stopRenderLoop()` | Control the animation loop |
| `syncCanvasSize(w, h)` | Sync canvas dimensions |
| `setTheme(partial)` | Update theme for all panes |
| `dispose()` | Release all GL resources |

## InputHandler

[`InputHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/input-handler.ts) processes all terminal input:

- **Kitty keyboard protocol** (levels 1/2/4/8/16): CSI-u encoding, event types, alt-key shifted+base encoding, all-keys mode, associated text
- **Mouse** events: click, drag, scroll
- **Touch** gestures
- **Paste** handling

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) maintains a parallel DOM for screen readers:

- Renders a visually hidden `role="grid"` element that mirrors terminal content
- Updates at ≤10 Hz (100 ms throttle) via `schedule()` / `flush()`
- Uses an `aria-live="polite"` live region for new output
- The accessibility DOM is positioned absolutely with `clip-rect`, `opacity: 0`, and `pointer-events: none`

## Addons

Addons are loaded via `WebTerminal.loadAddon(addon)`. All three ship in the `@next_term/web` package.

### SearchAddon

[`SearchAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/search.ts) provides regex text search with highlighted matches.

```typescript
import { SearchAddon } from '`@next_term/web`';

const search = new SearchAddon();
terminal.loadAddon(search);

search.findNext('error', { regex: true, caseSensitive: false });
search.findPrevious('error');
search.clearHighlights();
```

### WebLinksAddon

[`WebLinksAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/web-links.ts) automatically detects and highlights clickable URLs in terminal output.

```typescript
import { WebLinksAddon } from '`@next_term/web`';

terminal.loadAddon(new WebLinksAddon());
```

### FitAddon

[`FitAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/fit.ts) auto-sizes the terminal columns and rows to fill its container element.

```typescript
import { FitAddon } from '`@next_term/web`';

const fit = new FitAddon();
terminal.loadAddon(fit);
fit.fit(); // call after container resize or window resize
```
