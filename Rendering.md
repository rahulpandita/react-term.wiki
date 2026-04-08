The rendering subsystem of `@next_term/web` supports three backends and selects among them automatically based on available browser capabilities.

## Strategy Auto-Detection

At construction time, `WebTerminal` evaluates two feature flags:

- **`SAB_AVAILABLE`** — `SharedArrayBuffer` is defined and (if `crossOriginIsolated` is defined) `crossOriginIsolated` is `true`.
- **`OFFSCREEN_CANVAS_AVAILABLE`** — `canUseOffscreenCanvas()` returns `true` (OffscreenCanvas + `transferControlToOffscreen` exist).

The `renderMode` option (`'auto'` | `'offscreen'` | `'main'`) then gates strategy selection:

```mermaid
flowchart TD
  A["renderMode=auto"] --> B{"SAB + OffscreenCanvas?"}  
  B -->|yes| C["Full Worker\nWebGL2 in Render Worker\nvia RenderBridge"]
  B -->|no| D{"SAB only?"}
  D -->|yes| E["Parser Worker +\nWebGL2 on main thread"]
  D -->|no| F["Main Thread\nCanvas 2D"]
  G["renderer='canvas2d'"] --> F
  H["renderMode='offscreen'"] --> C
  I["renderMode='main'"] --> E
```

If the render worker fails to initialize (e.g., on VMs with software WebGL), `RenderBridge` reports the error and `WebTerminal` falls back to a main-thread `Canvas2DRenderer`.

## WebGL2 Renderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) achieves high throughput with instanced rendering:

- **Background pass** — one instanced draw call renders all cell background rectangles. Each instance is 6 floats: position (x, y, w, h) + background color (r, g, b).
- **Foreground pass** — one instanced draw call renders all visible glyphs. Each instance is 12 floats: position, UV coordinates, glyph pixel size, and foreground color.
- **Alpha-only atlas** — the glyph texture stores only the alpha channel. Color is multiplied at render time in the fragment shader, so a single atlas entry works for any foreground color.

### GlyphAtlas

`GlyphAtlas` rasterizes glyphs on demand into an `OffscreenCanvas` texture, packing them into a 2D shelf-bin layout.

| Method | Description |
|--------|-------------|
| `getGlyph(codepoint, bold, italic)` | Returns cached `GlyphInfo` or rasterizes immediately. Returns `null` if atlas is full. |
| `clearCache()` | Resets all state: clears the glyph map, resets shelf position (`nextX`, `nextY`, `rowHeight`) to zero, sets `dirty = true`, and clears the atlas canvas. Use when the underlying font changes (e.g., after a web font loads via the CSS Font Loading API). |
| `upload(gl)` | Uploads the dirty atlas texture to GPU as a `LUMINANCE` texture. |
| `dispose(gl)` | Releases the WebGL texture. |

The atlas starts at 512 × 512 pixels and doubles its height (up to 4096 px) when the shelf runs out of vertical space.

When `WebGLRenderer.setFont()` is called, the old atlas is disposed and a new `GlyphAtlas` is created with the updated font parameters, triggering a full re-rasterization. This is the mechanism behind FOUT resolution: `WebTerminal.ensureFont` loads the web font, then calls `setFont`, which replaces the atlas.

### Color Handling

`hexToFloat4` converts any CSS color to a `[r, g, b, a]` float4:

- **Fast path** — `#rrggbb` and `#rgb` hex strings are parsed with integer arithmetic.
- **Universal path** — all other formats (`rgb()`, `rgba()`, `hsl()`, `oklch()`, named colors) are resolved by the browser's CSS engine via a 1 × 1 canvas (`OffscreenCanvas` in workers, `HTMLCanvasElement` on the main thread).

## Canvas 2D Renderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback. It implements the same `IRenderer` interface as `WebGLRenderer`.

- Renders only dirty rows per frame (same dirty-row tracking from the SAB `CellGrid`).
- Draws backgrounds and text with `fillRect` / `fillText`.
- Supports all cell attributes: bold, italic, inverse, underline, strikethrough.
- `build256Palette()` pre-computes the full xterm-256 color table on first call.

## OffscreenCanvas Render Worker

When OffscreenCanvas is available, [`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) transfers canvas control to a dedicated worker ([`render-worker.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-worker.ts)).

The worker runs its own WebGL2 `requestAnimationFrame` loop inside `DedicatedWorkerGlobalScope`. The main thread sends lightweight control messages:

| Message type | Payload |
|--------------|---------|
| `init` | SAB grid, cols, rows, font, theme, DPR |
| `update` | Cursor state |
| `resize` | New cols/rows |
| `theme` | Partial theme override |
| `font` | `fontSize`, `fontFamily`, `fontWeight`, `fontWeightBold` |
| `dispose` | Shutdown signal |

The worker replies with `frame` (FPS counter) and `error` messages.

## SharedWebGLContext

For multi-pane layouts, [`SharedWebGLContext`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/shared-context.ts) provides a single WebGL2 context shared across all `WebTerminal` panes, avoiding Chrome's 16-context limit.

```mermaid
flowchart LR
  P1["Pane 1\nWebTerminal"] --> SC["SharedWebGLContext"]
  P2["Pane 2\nWebTerminal"] --> SC
  P3["Pane N\nWebTerminal"] --> SC
  SC -->|"batched instances +\ngl.scissor per pane"| CV["Single WebGL2 Canvas"]
```

- `addTerminal(id, grid, cursor)` registers a pane.
- `setViewport(id, x, y, w, h)` positions the pane's scissor rect.
- `startRenderLoop()` / `stopRenderLoop()` control the shared rAF loop.
- On construction, software renderers (SwiftShader / llvmpipe) are detected via `WEBGL_debug_renderer_info`; if found, initialization throws so callers can fall back to per-pane Canvas 2D.
