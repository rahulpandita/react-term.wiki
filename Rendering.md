react-term uses a layered rendering architecture that auto-detects the best strategy based on browser capabilities.

## Strategy Selection

The rendering strategy is determined at `WebTerminal` construction time in [`web-terminal.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts):

```mermaid
flowchart TD
  A["WebTerminal constructor"] --> B{SAB available?}
  B -->|Yes| C{OffscreenCanvas\navailable?}
  B -->|No| G["Canvas 2D\nMain Thread"]
  C -->|Yes| D{renderMode?}
  C -->|No| E{renderer?}
  D -->|'offscreen' or 'auto'| F["WebGL2\nRender Worker"]
  D -->|'main'| E
  E -->|'webgl' or 'auto'| H["WebGL2\nMain Thread"]
  E -->|'canvas2d'| G
```

| Strategy | SAB | OffscreenCanvas | Parser location | Renderer location |
|----------|-----|-----------------|-----------------|-------------------|
| Full Worker | ✓ | ✓ | Web Worker | Render Worker |
| Parser Worker | ✓ | ✗ | Web Worker | Main thread |
| Main Thread | ✗ | — | Main thread | Main thread |

## WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) is the high-performance renderer, used when WebGL2 is available.

**Architecture:**

- **Two draw calls per frame** — backgrounds (instanced quads) followed by glyphs (instanced textured quads)
- **Alpha-only glyph texture atlas** — glyphs are rasterized to a single-channel atlas using `Canvas 2D`. At render time, the atlas texel is multiplied by the desired foreground color via a GLSL uniform, eliminating per-glyph color texture copies
- **Instance-based rendering** — `drawElementsInstanced` with per-cell attribute buffers (position, texture UV, color, attributes)
- **256-color palette** — built once at initialization from the theme's 16 ANSI colors + 216 RGB cube + 24 grayscale entries

**GlyphAtlas** — manages glyph rasterization and atlas packing. Cache keys include the Unicode codepoint, bold, and italic flags. Glyphs are rendered to a 2D canvas and copied into a WebGL texture via `texSubImage2D`.

## Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback renderer, used when WebGL2 is unavailable or when `renderer: 'canvas2d'` is specified.

- Uses the `CanvasRenderingContext2D` API
- Renders each dirty row by iterating cells and calling `fillText` + `fillRect`
- Supports all SGR attributes: bold, italic, underline, strikethrough, inverse, selection highlighting
- Runs on the main thread only (no OffscreenCanvas in this mode)

## OffscreenCanvas Render Worker

When SAB and OffscreenCanvas are both available, [`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) transfers the canvas to a dedicated render worker:

1. Main thread transfers `OffscreenCanvas` via `canvas.transferControlToOffscreen()`
2. The render worker runs the WebGL2 render loop independently, reading dirty rows from the shared `CellGrid`
3. The main thread sends update messages (cursor position, selection, theme changes) via `postMessage`
4. The main thread is never blocked by rendering

## SharedWebGLContext

[`SharedWebGLContext`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/shared-context.ts) allows multiple terminal panes to share a single WebGL2 context, working around Chrome's 16-context-per-page limit:

- One `SharedWebGLContext` instance owns a single `(canvas)` overlay sized to cover all panes
- Each registered pane provides a viewport rectangle (CSS pixels relative to the overlay canvas)
- `SharedWebGLContext.render()` iterates registered panes, calling `gl.viewport` + `gl.scissor` before each pane's draw calls
- The [[React Package|React-Package]]'s `TerminalPane` component uses this automatically

## Performance Notes

- The circular row buffer in `CellGrid` makes full-screen scrolling O(1) — no cell data is copied
- Dirty row bits (`dirtyRows` Int32Array) ensure only changed rows are re-rendered each frame
- The `WebGLRenderer` glyph atlas avoids re-rasterizing glyphs across frames
- Benchmarks show react-term outperforming xterm.js by 1.6×–30.3× across all 13 E2E scenarios
