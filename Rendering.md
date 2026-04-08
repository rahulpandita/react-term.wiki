react-term supports three rendering strategies, selected automatically based on browser capabilities. All strategies share the same cell grid data format; only the render path differs.

## Strategy Selection

```mermaid
flowchart TD
  A[WebTerminal constructor] --> B{SAB available?}
  B -->|No| C[Canvas 2D\nMain Thread]
  B -->|Yes| D{renderMode?}
  D -->|main| E[WebGL2\nMain Thread]
  D -->|offscreen| F[WebGL2\nRender Worker]
  D -->|auto| G{OffscreenCanvas\navailable?}
  G -->|Yes| F
  G -->|No| E
```

`SAB_AVAILABLE` is `true` when `typeof SharedArrayBuffer !== 'undefined' && crossOriginIsolated`. `canUseOffscreenCanvas()` checks `typeof OffscreenCanvas !== 'undefined'`.

## Canvas 2D Renderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback. It renders dirty rows only:

1. Calls `grid.isDirty(row)` for each row
2. `fillRect` for each non-default background cell
3. `fillText` for each visible glyph
4. Calls `grid.clearDirty(row)` after rendering

It supports `fontWeight` / `fontWeightBold` for bold rendering and all CSS color formats via `build256Palette()`.

**Interface:**

```ts
interface IRenderer {
  attach(container: HTMLElement): void;
  render(grid: CellGrid, cursor: CursorState, scrollback?: Uint32Array[]): void;
  resize(cols: number, rows: number, fontSize: number): void;
  setTheme(theme: Theme): void;
  setSelection(range: SelectionRange | null): void;
  setHighlights(ranges: HighlightRange[]): void;
  getCellSize(): { width: number; height: number };
  dispose(): void;
}
```

## WebGL2 Renderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) renders with exactly **2 instanced draw calls per frame**:

| Pass | Draw call | Data per instance |
|------|-----------|------------------|
| Background | 1 call for all non-default background cells | `[cellCol, cellRow, r, g, b, a]` (6 floats) |
| Glyphs | 1 call for all visible characters | `[cellCol, cellRow, r, g, b, a, u, v, texW, texH, glyphW, glyphH]` (12 floats) |

### Glyph Atlas

`GlyphAtlas` rasterizes glyphs on demand into an alpha-only `OffscreenCanvas`. The cache key is `{codepoint, bold, italic}`. Color is applied at render time in the fragment shader:

```glsl
void main() {
  float alpha = texture(u_atlas, v_texCoord).a;
  fragColor = v_color * alpha;
}
```

This means one atlas entry serves every color variant of the same glyph. The atlas grows dynamically and is re-uploaded to the GPU only when a new glyph is added.

### Color Parsing

`hexToFloat4` handles all CSS color formats:

- **Fast path**: `#rrggbb` and `#rgb` hex strings — parsed with bit operations, no canvas needed
- **Universal path**: `rgb()`, `rgba()`, `hsl()`, `oklch()`, `color(srgb ...)`, named colors — rendered into a 1×1 `OffscreenCanvas` (in workers) or `HTMLCanvasElement` (on main thread) and the pixel value is read back
- **Fallback**: Returns `[0, 0, 0, 1]` (opaque black) on parse failure

This ensures CSS variables and modern color functions work correctly in themes.

## OffscreenCanvas Render Worker

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) transfers a `(canvas)` element off the main thread via `canvas.transferControlToOffscreen()`. The render worker ([`render-worker.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-worker.ts)) runs a `WebGLRenderer` instance with its own `requestAnimationFrame` loop.

Messages to the render worker:

| Message type | Purpose |
|-------------|--------|
| `init` | Initialize with SAB, dimensions, font, theme |
| `update` | Update cursor and selection |
| `resize` | Handle terminal resize |
| `theme` | Apply new color theme |
| `font` | Update font settings (size, family, weight) |
| `dispose` | Tear down the worker |

The worker posts `frame` messages back for FPS monitoring.

## SharedWebGLContext

[`SharedWebGLContext`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/shared-context.ts) renders multiple terminal panes through a single WebGL2 context.

### Render Skip Optimization

On every `render()` call, `SharedWebGLContext` checks all registered terminals for dirty rows **before** issuing any GL operations:

```ts
let anyTerminalDirty = false;
for (const [id, entry] of this.terminals) {
  for (let row = 0; row < grid.rows; row++) {
    if (grid.isDirty(row)) { anyTerminalDirty = true; break; }
  }
}
if (!anyTerminalDirty) return; // skip everything, reuse last frame
```

The context is created with `preserveDrawingBuffer: true` so that skipped frames retain the previous content. This optimization is responsible for 16-pane layouts reaching 120 FPS — without it, rebuilding instance buffers and issuing draw calls every frame regardless of dirty state capped throughput at ~30 FPS.

### Per-Pane Dirty Tracking

In addition to row-level dirty flags, `SharedWebGLContext` maintains per-terminal caches of instance counts and packed instance data. On each render, only rows flagged dirty since the last frame are re-packed. Clean rows reuse cached instance data, minimizing CPU work per frame.

### Batched Instance Data

All panes share a single instance buffer. Each instance includes a `[offsetX, offsetY]` field (2 extra floats) for the pane's viewport position in device pixels. The vertex shader applies these offsets:

```glsl
vec2 cellPixelPos = a_cellPos * u_cellSize + a_offset;
```

Background instances use 8 floats; glyph instances use 14 floats.
