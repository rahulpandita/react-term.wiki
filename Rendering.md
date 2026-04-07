The rendering subsystem auto-selects the best available strategy based on browser capabilities and falls back gracefully to simpler renderers.

## Strategy Selection

The following flowchart shows how the rendering strategy is determined at terminal initialization:

```mermaid
flowchart TD
    A[Terminal init] --> B{SharedArrayBuffer\navailable?}
    B -- No --> E[Canvas2D on main thread]
    B -- Yes --> C{OffscreenCanvas\navailable?}
    C -- No --> D[Parser Worker +\nWebGL2 on main thread]
    C -- Yes --> F{Software renderer\ndetected?}
    F -- Yes --> G[Parser Worker +\nCanvas2D on main thread]
    F -- No --> H[Full Worker mode:\nParser + WebGL2 in workers]
```

| Strategy | Condition | Parser | Renderer |
|----------|-----------|--------|----------|
| **Full Worker** | SAB + OffscreenCanvas + hardware GPU | Web Worker | OffscreenCanvas WebGL2 Worker |
| **Parser Worker** | SAB only, or software GPU detected | Web Worker | Main thread WebGL2 or Canvas2D |
| **Main Thread** | No SAB | Main thread | Canvas2D |

Software renderer detection reads `WEBGL_debug_renderer_info` and matches against `/swiftshader|llvmpipe|software/i`. A match forces Canvas2D to avoid poor GPU performance.

## WebGL2 Renderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) is the primary high-performance renderer.

### Draw Calls

Every frame issues exactly two instanced draw calls via `gl.drawElementsInstanced`:

1. **Background pass** — fills cell background rectangles. Each instance packs 6 floats: `cellCol`, `cellRow`, `r`, `g`, `b`, `a`.
2. **Foreground pass** — renders glyphs from the atlas. Each instance packs 12 floats: position, UV coordinates, foreground color, and glyph pixel size.

Only dirty rows (tracked via bit flags in the SharedArrayBuffer) are submitted each frame, keeping the instance buffer small for typical terminal workloads.

### Glyph Atlas

`GlyphAtlas` rasterizes characters to an `OffscreenCanvas` texture atlas:

- Cache keyed by `glyphCacheKey(codepoint, bold, italic)`
- Starts at 512×512 pixels and doubles vertically as needed, capped at 4096×4096
- Uploaded to the GPU as an RGBA texture only when the atlas is dirty
- UV coordinates are recalculated on resize to keep cached entries valid

### Color Parsing

[`hexToFloat4(color)`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) converts any CSS color string to `[r, g, b, a]` in 0–1 range.

**Fast path** — `#rrggbb` and `#rgb` hex strings are parsed with integer arithmetic and no canvas overhead. The default theme and 256-color ANSI palette are all hex values, so the fast path handles virtually all production traffic.

**Universal path** — All other CSS color formats are resolved through the browser's native CSS engine via a singleton 1×1 canvas:

- In Web Workers: `OffscreenCanvas(1, 1).getContext('2d')`
- On the main thread: `document.createElement('canvas').getContext('2d')`
- Falls back to opaque black `[0, 0, 0, 1]` when canvas is unavailable (SSR, test environments) or the color string is invalid
- Handles premultiplied-alpha by unpremultiplying RGB for semi-transparent colors

Supported formats via the universal path:

| Format | Example |
|--------|---------|
| `rgb()` — space-separated (CSS Color 4) | `rgb(255 128 0)` |
| `rgb()` — comma-separated | `rgb(255, 128, 0)` |
| `rgba()` with alpha | `rgba(255 128 0 / 0.5)` |
| `hsl()` | `hsl(30 100% 50%)` |
| `oklch()` | `oklch(60% 0.2 30)` |
| Named colors | `rebeccapurple`, `cornflowerblue` |

```typescript
hexToFloat4('#ff8000')              // fast path  → [1.0, 0.502, 0.0, 1.0]
hexToFloat4('rgb(255 128 0)')       // canvas path → [1.0, 0.502, 0.0, 1.0]
hexToFloat4('hsl(30 100% 50%)')     // canvas path → [1.0, 0.502, 0.0, 1.0]
hexToFloat4('rebeccapurple')        // canvas path → [0.4, 0.2, 0.6, 1.0]
hexToFloat4('rgba(255 128 0 / 0.5)')// canvas path → [1.0, 0.502, 0.0, 0.5]
hexToFloat4('not-a-color')          // fallback    → [0, 0, 0, 1.0]
```

## Canvas2D Renderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback. It implements the same `IRenderer` interface as `WebGLRenderer` and renders via the Canvas 2D API.

- Builds a 256-color ANSI palette on initialization via `build256Palette()`
- Renders only dirty rows per frame
- Used when WebGL2 is unavailable or a software renderer is detected

### IRenderer Interface

Both renderers implement `IRenderer`:

```typescript
interface IRenderer {
  attach(canvas: HTMLCanvasElement | OffscreenCanvas): void;
  render(grid: CellGrid, cursor: CursorState): void;
  resize(cols: number, rows: number): void;
  setTheme(theme: Theme): void;
  setSelection(selection: SelectionRange | null): void;
  setHighlights(highlights: HighlightRange[]): void;
  getCellSize(): { width: number; height: number };
  dispose(): void;
}
```

The `createRenderer(mode, options)` factory accepts `'auto'`, `'webgl'`, or `'canvas2d'`.

## OffscreenCanvas Worker

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) transfers an `OffscreenCanvas` to a dedicated render worker when full worker mode is active. The render worker hosts the WebGL2 renderer entirely off the main thread, keeping frame rendering isolated from JavaScript execution.

Feature detection via `canUseOffscreenCanvas()` gates this path. When unavailable, the renderer runs on the main thread.

## Multi-Terminal Rendering

[`SharedWebGLContext`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/shared-context.ts) allows multiple terminal panes to share a single WebGL2 context, working around Chrome's 16-context-per-page limit.

- All panes are batched into a single draw call buffer per frame
- `gl.scissor` isolates each pane's viewport
- Auto-detects software renderers and falls back to per-pane Canvas2D

See [[Web-Package]] for the full `SharedWebGLContext` API.
