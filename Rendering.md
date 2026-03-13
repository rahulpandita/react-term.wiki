react-term implements three rendering strategies that are selected automatically at startup based on browser capabilities. All three share the same `IRenderer` interface and produce identical visual output.

## Strategy Selection

The following flowchart shows the auto-detection logic:

```mermaid
flowchart TD
  Start(["WebTerminal init"]) --> CheckSAB{"SharedArrayBuffer\navailable?"}
  CheckSAB -- No --> MainThread["Main Thread\nCanvas 2D"]
  CheckSAB -- Yes --> CheckOC{"OffscreenCanvas\navailable?"}
  CheckOC -- No --> ParserWorker["Parser Worker\n+ Main Thread WebGL2"]
  CheckOC -- Yes --> CheckMode{"renderMode option"}
  CheckMode -- main --> ParserWorker
  CheckMode -- auto/offscreen --> FullWorker["Full Worker\nParser + Render Workers"]
```

The `renderer` option independently selects the rendering backend:
- `'auto'` (default): try WebGL2, fall back to Canvas 2D
- `'webgl'`: require WebGL2 (throws `Error` if unavailable)
- `'canvas2d'`: always use Canvas 2D

## WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) is the GPU-accelerated renderer, inspired by Alacritty, Warp, and xterm.js's WebGL addon.

### Two Draw Calls Per Frame

Each frame consists of exactly two `drawElementsInstanced` calls:

1. **Backgrounds** — one instanced quad per cell, colored by the cell's background color
2. **Foreground glyphs** — one instanced quad per non-space cell, textured from the glyph atlas

This batching eliminates per-cell draw call overhead regardless of terminal size.

### Alpha-Only Glyph Atlas

The glyph atlas stores only the alpha channel (single-channel texture). Text color is applied at render time in the fragment shader by multiplying the atlas alpha against the cell's foreground color. This means each glyph variant (codepoint × bold × italic) needs only one atlas entry, regardless of color — the Warp/Zed pattern.

Glyph cache keys encode `codepoint_bold_italic` (e.g. `65_1_0` for bold 'A'). Cache misses rasterize the glyph onto a 2D canvas, copy the alpha channel into the atlas texture at the next available slot, and record UV coordinates.

### Instanced Rendering

Per-instance data (cell position, character, colors, attributes) is packed into `Float32Array` instance buffers and uploaded to the GPU via `gl.bufferSubData` each frame. Only dirty rows are re-packed.

### Color Pipeline

- **Indexed colors (0–255)**: looked up in a 256-entry `Float32Array` palette built from the `Theme`; first 16 from theme ANSI colors, 16–231 from the 6×6×6 cube, 232–255 from grayscale ramp
- **RGB colors**: stored in `CellGrid.rgbColors`; referenced by `fgIsRGB`/`bgIsRGB` flags in the cell packing
- **Inverse video**: foreground and background colors are swapped in the shader

## Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback renderer using the 2D Canvas API. It:

- Renders only dirty rows each frame
- Renders cell backgrounds with `fillRect`, foreground text with `fillText`
- Groups consecutive cells with identical foreground color and style into a single `fillText` call to minimize draw operations
- Supports the full SGR attribute set: bold, italic, underline, strikethrough, inverse
- Draws selection highlights and search match highlights as semi-transparent `fillRect` overlays

## OffscreenCanvas Render Worker

When the Full Worker strategy is active, [`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) transfers the `HTMLCanvasElement`'s control to an `OffscreenCanvas` in the render worker via `canvas.transferControlToOffscreen()`. This is a one-time transfer — the main thread can no longer draw to the canvas directly.

The render worker runs an `requestAnimationFrame`-equivalent loop reading dirty rows from the SAB, rendering them, and clearing the dirty flags. The main thread only sends lightweight cursor/selection update messages.

## SharedWebGLContext

For multi-pane layouts, `SharedWebGLContext` provides a single `WebGLRenderingContext` shared across all `WebTerminal` instances in a `TerminalPane`. Each pane sets its scissor rectangle and viewport before issuing draw calls:

```
gl.scissor(pane.x, pane.y, pane.width, pane.height);
gl.viewport(pane.x, pane.y, pane.width, pane.height);
// ... draw calls for this pane
```

This stays within Chrome's hard limit of 16 concurrent `WebGLRenderingContext` instances.

## IRenderer Interface

All renderers implement the same interface:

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
