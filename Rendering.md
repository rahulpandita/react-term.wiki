react-term supports three rendering strategies with automatic selection based on browser capabilities.

## Strategy Auto-Detection

```mermaid
flowchart TD
    A[WebTerminal init] --> B{typeof SharedArrayBuffer\n!== 'undefined'\nAND crossOriginIsolated?}
    B -- No --> C[Canvas2D\nMain Thread]
    B -- Yes --> D{OffscreenCanvas\navailable AND\nrenderMode ≠ 'main'?}
    D -- No --> E[Parser Worker\n+ WebGL2 Main Thread]
    D -- Yes --> F[Full Worker\nParser + Render Workers]
    style C fill:#f9a,stroke:#c55
    style E fill:#fa9,stroke:#c85
    style F fill:#9f9,stroke:#5a5
```

### Full Worker (Best)

**Requirements:** `SharedArrayBuffer`, `OffscreenCanvas`, cross-origin isolation

Both the parser and the renderer run off the main thread:

```
Main Thread:  DOM events only
Parser Worker: VTParser → writes SAB
Render Worker: reads SAB → WebGL2 → OffscreenCanvas
```

The main thread is never blocked by parsing or rendering. `RenderBridge` manages the render worker; `WorkerBridge` manages the parser worker.

### Parser Worker

**Requirements:** `SharedArrayBuffer`, cross-origin isolation

The parser runs off the main thread, but rendering happens on the main thread:

```
Main Thread:  DOM events + WebGL2 renderer
Parser Worker: VTParser → writes SAB
```

On flush, the main thread reads dirty rows from the SAB and calls `WebGLRenderer.render()`.

### Main Thread Fallback

**Requirements:** None

All work happens on the main thread:

```
Main Thread:  VTParser + Canvas2DRenderer
```

Compatible with every browser and environment including those without SAB support (no cross-origin isolation required).

## WebGLRenderer

**Source:** [`packages/web/src/webgl-renderer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts)

### Glyph Atlas

The WebGL renderer maintains an **alpha-only texture atlas** of pre-rasterized glyphs:

- Only the alpha channel is stored, reducing GPU memory by 4×
- Glyphs are rasterized lazily on first use using a hidden `(canvas)` 2D context
- Each unique `(character, bold, italic)` combination occupies one atlas slot
- The atlas grows as new glyphs are encountered; existing glyphs are never evicted

### Two Draw Calls Per Frame

Regardless of terminal dimensions, every frame uses exactly **2 draw calls**:

1. **Background pass** — one instanced draw for all background color quads  
   `gl.drawArraysInstanced(gl.TRIANGLES, 0, 6, cols * rows)`

2. **Glyph pass** — one instanced draw for all foreground character quads  
   `gl.drawArraysInstanced(gl.TRIANGLES, 0, 6, glyphCount)`

Each instance carries per-cell attributes (position, color, atlas UV coordinates) in instance buffers updated each frame.

### SharedWebGLContext (Multi-Pane)

Chrome enforces a hard limit of **16 simultaneous WebGL contexts**. For multi-pane layouts, all `WebGLRenderer` instances share a single `WebGLRenderingContext` via `SharedWebGLContext`.

The shared context renders each pane into its own region of the canvas (or its own `OffscreenCanvas` if in render-worker mode) by adjusting the viewport before each pane's draw calls.

```ts
// Coordination is automatic inside TerminalPane:
(TerminalPane layout={layout} /)
// All child terminals share one WebGL context.
```

## Canvas2DRenderer

**Source:** [`packages/web/src/renderer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts)

The universal fallback renderer uses the `Canvas2D` API. It is slower than WebGL2 for large terminals but works everywhere.

### Rendering Pipeline

1. For each dirty row, clear the row rectangle
2. Draw background color blocks per cell
3. Draw text with `fillText()` per glyph or consecutive run of same-style text
4. Draw cursor overlay
5. Draw selection overlay
6. Draw search highlight overlays (`setHighlights()`)

### 256-Color Palette

`build256Palette(theme)` constructs the complete palette:

```ts
// 0–15: ANSI colors from active Theme
// 16–231: 6×6×6 RGB cube  (index = 16 + 36r + 6g + b, each 0–5)
// 232–255: Grayscale ramp (index 232 = #080808, each step +10)
```

## OffscreenCanvas Render Worker

`RenderBridge` transfers an `OffscreenCanvas` to the render worker at initialization:

```ts
const offscreen = canvas.transferControlToOffscreen();
worker.postMessage({ type: 'init', canvas: offscreen, ... }, [offscreen]);
```

After transfer, the main thread no longer has access to the canvas; all drawing is done by the worker. The render worker reports back `fps` metrics via `postMessage`.

## Renderer Interface

All renderers implement `IRenderer`:

```ts
interface IRenderer {
  attach(canvas: HTMLCanvasElement | OffscreenCanvas): void;
  render(grid: CellGrid, cursor: CursorState, selection?: SelectionRange): void;
  resize(cols: number, rows: number, dpr: number): void;
  setTheme(theme: Theme): void;
  setSelection(range: SelectionRange | null): void;
  setHighlights(ranges: HighlightRange[]): void;
  getCellSize(): { width: number; height: number };
  dispose(): void;
}
```

This interface allows the `WebTerminal` orchestrator to swap renderers without changing higher-level code.
