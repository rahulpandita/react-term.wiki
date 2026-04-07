react-term supports three rendering strategies that are selected automatically at construction time based on browser capabilities. All strategies share the same VT parser and cell grid from `@next_term/core`.

## Strategy Auto-Detection

```mermaid
flowchart TD
  A[WebTerminal constructor] --> B{SharedArrayBuffer\navailable?}
  B -- No --> MT[Main Thread\nCanvas 2D]
  B -- Yes --> C{OffscreenCanvas\navailable?}
  C -- No --> PW[Parser Worker +\nMain Thread WebGL2 or Canvas2D]
  C -- Yes --> FW[Full Worker:\nParser Worker +\nRender Worker WebGL2]
  PW --> D{renderer option}
  D -- webgl --> WGL1[WebGLRenderer]
  D -- canvas2d --> C2D1[Canvas2DRenderer]
  D -- auto --> E{Software GPU?}
  E -- Yes --> C2D2[Canvas2DRenderer]
  E -- No --> WGL2[WebGLRenderer]
```

Software renderers (SwiftShader, llvmpipe) are detected via the `WEBGL_debug_renderer_info` extension and automatically downgraded to Canvas 2D, which is significantly faster on software rasterizers.

## Full Worker Mode

Activated when `SharedArrayBuffer` is available **and** `HTMLCanvasElement.prototype.transferControlToOffscreen` is present.

- [`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) transfers the canvas to the render worker via `transferControlToOffscreen()`
- [`render-worker.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-worker.ts) runs a WebGL2 render loop at display refresh rate using `requestAnimationFrame`
- The worker reads dirty rows directly from the SAB `CellGrid` — no copy needed
- The main thread only sends lightweight messages for cursor position, selection, theme, font, and resize
- A main-thread `Canvas2DRenderer` instance is kept solely to answer `getCellSize()` queries for layout purposes

**Message types between main thread and render worker:**

| Message | Direction | Content |
|---------|-----------|----------|
| `init` | → worker | OffscreenCanvas, SAB, cols, rows, theme, fontSize, fontFamily, fontWeight, fontWeightBold, dpr |
| `update` | → worker | cursor state, selection range |
| `resize` | → worker | new cols/rows, new SAB |
| `theme` | → worker | updated Theme object |
| `font` | → worker | fontSize, fontFamily, fontWeight, fontWeightBold |
| `dispose` | → worker | teardown signal |
| `frame` | ← worker | FPS reading |
| `error` | ← worker | error message (triggers fallback) |

## Parser Worker Mode

Activated when `SharedArrayBuffer` is available but `OffscreenCanvas` is not.

- VT parsing runs in `parser-worker.ts` via `WorkerBridge`
- Rendering runs on the main thread using `WebGLRenderer` or `Canvas2DRenderer`
- The main thread renderer reads dirty rows from the SAB on each `requestAnimationFrame`

## Main Thread Mode

Universal fallback — works in all environments including those without cross-origin isolation.

- VT parsing runs inline in `WebTerminal` on the main thread
- `Canvas2DRenderer` renders directly onto the `HTMLCanvasElement`
- No Web Workers are created

## WebGL2 Renderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) and the render worker's inner renderer use identical WebGL2 techniques:

- **Two draw calls per frame**: background rectangles (instanced quads) then foreground glyphs (instanced sprites)
- **Alpha-only glyph atlas** — glyphs are rasterized once at monochrome alpha; foreground color is applied as a multiplier at render time, eliminating atlas rebuilds on color changes
- **Instance data layout**:
  - Background: `(cellCol, cellRow, R, G, B, A)` — 6 floats per cell
  - Glyph: `(cellCol, cellRow, R, G, B, A, u, v, texW, texH, glyphW, glyphH)` — 12 floats per glyph
- **`GlyphAtlas`** — caches rasterized glyphs keyed by codepoint, bold flag, and italic flag; uses `OffscreenCanvas` in the render worker context, `HTMLCanvasElement` on the main thread
- **Font weight** — `fontWeight` and `fontWeightBold` control the CSS `font-weight` passed to the atlas rasterizer
- **Color resolution** — `hexToFloat4()` handles `#rrggbb`/`#rgb` with direct bit math; all other CSS color formats (rgb(), hsl(), oklch(), named colors) use a 1×1 canvas for CSS engine parsing

## Canvas 2D Renderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) implements `IRenderer` using the 2D canvas API:

- Renders only dirty rows each frame
- Tracks the previous cursor position to redraw only the cells affected by cursor movement
- Applies `fontWeight` and `fontWeightBold` as the CSS `font` property weight
- No GPU required — works in all environments

## OffscreenCanvas Render Worker

[`render-worker.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-worker.ts) is the dedicated Web Worker entry point for off-thread WebGL2 rendering:

- Owns all GL resources — the WebGL2 context, glyph atlas, shader programs, and instance buffers
- Runs `requestAnimationFrame` inside the worker context for display-synchronized frames
- Reads cell data directly from the SAB without any IPC on each frame — only cursor/selection/theme/font changes require messages
- Errors are caught and reported back to the main thread, which triggers a fallback to main-thread rendering

## SharedWebGLContext for Multi-Pane

[`SharedWebGLContext`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/shared-context.ts) renders N terminal panes through a single WebGL2 context:

- Packs all pane instance data into one buffer per draw pass
- Uses `gl.scissor()` to clip rendering to each pane's viewport
- The shared canvas is positioned as an absolute overlay by `TerminalPane`
- Each pane provides its `CellGrid` and `CursorState` plus a viewport rectangle computed by a `ResizeObserver`
- Falls back to per-pane Canvas 2D rendering if WebGL2 initialization fails (e.g., on software renderers or when the context limit is already reached)

## IRenderer Interface

All renderers implement:

```ts
interface IRenderer {
  attach(canvas: HTMLCanvasElement, grid: CellGrid, cursor: CursorState): void;
  render(): void;
  resize(cols: number, rows: number): void;
  setTheme(theme: Theme): void;
  setSelection(selection: SelectionRange | null): void;
  setHighlights(highlights: HighlightRange[]): void;
  getCellSize(): { width: number; height: number };
  dispose(): void;
}
```
