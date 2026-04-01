react-term auto-detects the best rendering strategy at initialization time and falls back gracefully when capabilities are unavailable.

## Strategy Selection

The following decision tree shows how `WebTerminal` selects a strategy:

```mermaid
flowchart TD
  A["Initialize WebTerminal"] --> B{"crossOriginIsolated\n& OffscreenCanvas?"}
  B -- Yes --> C["Full Worker mode\nParser + Render in Workers"]
  B -- No --> D{"crossOriginIsolated\n(SAB available)?"}
  D -- Yes --> E["Parser Worker mode\nParser in Worker + WebGL2 on main thread"]
  D -- No --> F["Main Thread mode\nCanvas 2D fallback"]
```

| Strategy | Parser | Renderer | Main thread work |
|----------|--------|----------|------------------|
| Full Worker | Web Worker | OffscreenCanvas Worker (WebGL2) | DOM events only |
| Parser Worker | Web Worker | Main thread (WebGL2) | Render + DOM events |
| Main Thread | Main thread | Main thread (Canvas 2D) | Everything |

> **Note:** `renderMode` and `renderer` props on `Terminal` can override the auto-detected strategy.

## WebGL2 Renderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) achieves high throughput through:

**GlyphAtlas** — glyphs are rasterized into an alpha-only WebGL texture on demand. The atlas key is `(codepoint, bold, italic)`. Color is applied at render time by multiplying the alpha channel against the desired foreground color, so one atlas entry serves all color variants of a glyph.

**Instanced rendering** — each frame issues exactly two `drawArraysInstanced` calls:
1. Background pass — one instance per cell with a non-default background color; each instance carries `(x, y, width, height, r, g, b, a)`.
2. Glyph pass — one instance per visible glyph; each instance carries atlas UV coordinates, position, and foreground color.

This keeps draw call overhead constant regardless of terminal size or content density.

**Dirty row optimization** — only rows flagged dirty in the `CellGrid` are re-issued as instances. Unchanged rows reuse the previous frame's instance data.

## Canvas 2D Renderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback. It renders cells using the standard 2D canvas API (`fillRect` + `fillText` per cell). All terminals that do not have WebGL2 available use this renderer, including Safari versions prior to WebGL2 support.

`Canvas2DRenderer` also implements the full `IRenderer` interface including `setHighlights()` for search result rendering.

## OffscreenCanvas Render Worker

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) transfers an `OffscreenCanvas` to a render worker at startup:

```js
const offscreen = canvas.transferControlToOffscreen();
worker.postMessage({ type: 'init', canvas: offscreen }, [offscreen]);
```

Once transferred, no main-thread calls touch the canvas. The worker owns the WebGL2 context and drives the render loop independently, responding to dirty-row notifications from the parser worker via shared memory.

## SharedWebGLContext for Multi-Pane

[`SharedWebGLContext`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/shared-context.ts) allows multiple terminal panes to share one `WebGL2RenderingContext`, bypassing Chrome's per-page limit of 16 WebGL contexts:

- A single canvas is sized to the full pane container.
- Each terminal pane registers a viewport rectangle (CSS pixels relative to the canvas).
- Each frame, `SharedWebGLContext` iterates over registered panes, sets `gl.viewport` and `gl.scissor` per pane, and draws that pane's cell grid.
- `TerminalPane` in `@react-term/react` uses `SharedWebGLContext` automatically for all multi-pane layouts.
