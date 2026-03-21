react-term selects a rendering strategy at initialization based on browser capabilities, then runs the renderer in the most capable environment available.

## Strategy Selection

The following flowchart shows the decision tree used by [`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts):

```mermaid
flowchart TD
  Start([Initialize]) --> CheckSAB{SharedArrayBuffer\navailable?}
  CheckSAB -->|No| MainCanvas[Canvas2D on main thread]
  CheckSAB -->|Yes| CheckRenderMode{renderMode?}
  CheckRenderMode -->|main| CheckRenderer{renderer?}
  CheckRenderMode -->|offscreen| OffscreenForce[OffscreenCanvas render worker]
  CheckRenderMode -->|auto| CheckOC{OffscreenCanvas\navailable?}
  CheckOC -->|Yes| OffscreenAuto[OffscreenCanvas render worker]
  CheckOC -->|No| CheckRenderer
  CheckRenderer -->|canvas2d| Canvas2D[Canvas2D on main thread]
  CheckRenderer -->|webgl or auto| TryWebGL{WebGL2\navailable?}
  TryWebGL -->|Yes| WebGL[WebGL2 on main thread]
  TryWebGL -->|No| Canvas2D
```

## WebGL2 Renderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) is the high-performance renderer for desktop browsers with WebGL2 support.

### Glyph Atlas

The glyph texture is alpha-only (single channel). Glyphs are rasterized on demand using a 2D canvas, then uploaded to the GPU. Color is applied at render time by multiplying the atlas alpha value with the cell's foreground color in the vertex shader. This means each glyph variant (bold, italic, regular) is stored once regardless of color.

Atlas entries are cached with a key of `codepoint_bold_italic`.

### Two Draw Calls Per Frame

1. **Background pass** — an instanced draw renders one colored rectangle per cell using `drawElementsInstanced`. Cells with the default background color are skipped.
2. **Glyph pass** — an instanced draw renders visible glyphs from the atlas. Spaces and zero codepoints are skipped.

This budget of 2 draw calls per frame is constant regardless of terminal size.

### Instance Attributes

Per-instance vertex data (cell position, atlas UV, color) is packed into instance buffers updated each frame from the `CellGrid`. Only dirty rows are re-packed when partial dirty tracking is available.

## Canvas2D Renderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) uses the standard 2D Canvas API and serves as the universal fallback.

Each frame it:
1. Clears the canvas
2. Draws background rectangles for non-default cells using `fillRect`
3. Draws text glyphs using `fillText` with CSS font strings
4. Draws the cursor overlay

No GPU shader compilation or atlas management is required, making it suitable for environments where WebGL2 is unavailable.

## OffscreenCanvas Render Worker

When `renderMode` is `'auto'` or `'offscreen'` and the browser supports `transferControlToOffscreen`, [`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) moves the renderer into a dedicated worker:

1. `canvas.transferControlToOffscreen()` creates an `OffscreenCanvas`
2. The `OffscreenCanvas` is transferred to the render worker
3. The WebGL2 (or Canvas2D) render loop runs entirely off the main thread
4. The main thread sends cursor and selection updates via `postMessage`

This keeps the main thread free for React re-renders and DOM event processing.

## SharedWebGLContext

For multi-pane layouts via [[React-Package|TerminalPane]], all panes share a single `WebGL2RenderingContext`. Chrome limits pages to 16 concurrent WebGL contexts; sharing one context bypasses this limit.

Each pane is rendered by calling `gl.viewport()` and `gl.scissor()` before drawing, directing output to the correct portion of the shared canvas.

## 256-Color Palette

The 256-color palette is built from the active `Theme` at construction time:

| Range | Source |
|-------|--------|
| 0–15 | 16 named ANSI colors from the `Theme` object |
| 16–231 | 6×6×6 color cube |
| 232–255 | Grayscale ramp (values 8–238 in steps of 10) |
