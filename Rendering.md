react-term supports three rendering strategies and two renderer backends, selected automatically at initialization based on browser feature availability.

## Strategy Detection

```mermaid
flowchart TD
  A[Start] --> B{SAB available?}
  B -- No --> MT[Main Thread\nCanvas 2D]
  B -- Yes --> C{OffscreenCanvas\navailable?}
  C -- No --> PW[Parser Worker +\nMain Thread Renderer]
  C -- Yes --> FW[Full Worker Mode\nParser + Render Workers]
  PW --> D{renderer option?}
  D -- auto --> E{WebGL2 supported?}
  E -- Yes --> WGL[WebGLRenderer]
  E -- No --> C2D[Canvas2DRenderer]
  D -- webgl --> WGL
  D -- canvas2d --> C2D
```

| Mode | `renderMode` / `useWorker` | SAB | OffscreenCanvas | Parser location | Renderer location |
|------|--------------------------|-----|-----------------|-----------------|-------------------|
| Full Worker | `renderMode:'auto'` or `'offscreen'` | ✓ | ✓ | Worker | Worker |
| Parser Worker | `renderMode:'auto'` + no OffscreenCanvas | ✓ | ✗ | Worker | Main thread |
| Main Thread | `renderMode:'main'` or no SAB | — | — | Main thread | Main thread |

Force a specific strategy:

```ts
new WebTerminal(container, {
  renderMode: 'main',      // always render on main thread
  useWorker: false,        // always parse on main thread
  renderer: 'canvas2d',   // always use Canvas 2D
});
```

## WebGL2 Renderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) uses instanced rendering for maximum throughput:

**Two draw calls per frame:**
1. **Background pass** — one instanced quad per cell with `a_color` attribute. Covers the entire grid in a single `drawElementsInstanced` call.
2. **Foreground pass** — one instanced quad per non-space glyph, sampling the alpha-only glyph atlas and multiplying by `a_color` in the fragment shader.

**Alpha-only glyph atlas (`GlyphAtlas`):**
- Stores each unique glyph (keyed by `codepoint + bold + italic`) as an alpha channel texture region.
- Color is applied at render time by multiplying the sampled alpha with the per-instance foreground color.
- This avoids storing a separate glyph for each color combination (Warp/Zed pattern).
- The atlas grows dynamically; glyphs are rasterized on first use.

**Instance data layout** — each cell instance packs position, color, and glyph UV coordinates into vertex attributes for minimal per-draw overhead.

## Canvas 2D Renderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback. It uses the standard `CanvasRenderingContext2D` API:

- Clears the canvas each frame.
- Draws background fills per-cell using `fillRect`.
- Draws text per-cell using `fillText` with the full font string.
- Supports selection highlight, cursor rendering, and search result highlights.
- Works in all browsers, including inside `OffscreenCanvas` in a Worker.

## OffscreenCanvas Render Worker

In Full Worker mode, [`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) calls `canvas.transferControlToOffscreen()` and posts the `OffscreenCanvas` to the render worker. The render worker runs the WebGL2 render loop entirely off the main thread, reading dirty rows and cursor state directly from the `SharedArrayBuffer`.

The main thread sends cursor/selection updates as structured messages; the render worker drives the `requestAnimationFrame`-equivalent loop independently.

## Multi-Pane Shared Context

[`SharedWebGLContext`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/shared-context.ts) routes multiple terminal panes through a single `WebGL2RenderingContext`:

- Chrome enforces a hard limit of 16 active WebGL contexts per page; `SharedWebGLContext` bypasses this.
- Each pane registers a viewport rectangle (in CSS pixels relative to the shared canvas).
- On each frame, the renderer calls `gl.viewport()` and `gl.scissor()` for each pane's region before issuing draw calls.
- Panes can be added and removed dynamically.

## 256-Color Palette

Both `Canvas2DRenderer` and `WebGLRenderer` use `build256Palette(theme)` to construct the full 256-color palette:

| Index range | Content |
|-------------|--------|
| 0–15 | Theme ANSI colors (16 named colors) |
| 16–231 | 6×6×6 RGB color cube |
| 232–255 | Grayscale ramp (8, 18, 28, …, 238) |
