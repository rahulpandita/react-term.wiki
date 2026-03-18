react-term supports three rendering strategies with automatic selection based on browser capabilities. All strategies share the same `IRenderer` interface and produce identical visual output.

## Strategy Auto-Detection

```mermaid
flowchart TD
    A{SharedArrayBuffer\navailable?} -->|No| B[Canvas 2D\nMain Thread]
    A -->|Yes| C{OffscreenCanvas\navailable?}
    C -->|Yes| D[Full Worker\nParser + OffscreenCanvas\nrender worker]
    C -->|No| E[Parser Worker\nParser in worker\nWebGL2 on main thread]
```

Override auto-detection with the `renderMode` and `renderer` options on `WebTerminal` or the `Terminal` React component:

| Option | Values | Description |
|--------|--------|-------------|
| `renderMode` | `'auto'\|'offscreen'\|'main'` | Thread mode for rendering |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | Renderer backend |

Example — force Canvas 2D on the main thread:

```ts
new WebTerminal(container, { renderer: 'canvas2d', renderMode: 'main' });
```

## WebGL2 Renderer

**Source:** [`packages/web/src/webgl-renderer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts)

The WebGL2 renderer is the highest-performance option. It uses `drawElementsInstanced` for both draw passes:

1. **Backgrounds** — one instanced rect per cell, driven by bg-color instance attributes
2. **Foreground glyphs** — one instanced textured quad per cell, driven by glyph atlas UV and fg-color instance attributes

### Alpha-Only Glyph Atlas

The `GlyphAtlas` class rasterizes glyphs onto an `OffscreenCanvas` in the alpha channel only. The fragment shader multiplies the sampled alpha by the foreground color at runtime:

```glsl
fragColor = vec4(u_fgColor.rgb, texture(u_atlas, v_uv).a) * u_fgColor.a;
```

This means each unique glyph shape is stored exactly once regardless of how many colors it is rendered in, keeping the atlas texture compact and cache-friendly.

**Atlas key:** `codepoint + bold + italic` — two glyphs that differ only by color share the same atlas entry.

The atlas grows dynamically (new glyphs appended) and the full texture is re-uploaded to the GPU on each atlas expansion.

## Canvas 2D Renderer

**Source:** [`packages/web/src/renderer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts)

Universal fallback using the standard HTML5 Canvas 2D API. Compatible with all browsers and environments, including those where WebGL2 or SharedArrayBuffer are unavailable.

Each dirty row is redrawn by:
1. Filling cell backgrounds
2. Rendering text with `fillText()` using the appropriate font style and color

## OffscreenCanvas Render Worker

**Source:** [`packages/web/src/render-bridge.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts)

When both SharedArrayBuffer and OffscreenCanvas are available, `RenderBridge` transfers canvas ownership to a dedicated Web Worker:

```ts
const offscreen = canvas.transferControlToOffscreen();
worker.postMessage({ type: 'init', canvas: offscreen }, [offscreen]);
```

The render loop then runs entirely off the main thread. The main thread communicates cursor, selection, theme, and font changes via `postMessage`; the worker reads cell data directly from the shared buffer.

## SharedWebGLContext (Multi-Pane)

When using `TerminalPane`, all panes share a single `WebGLRenderingContext`. Before drawing each pane, the renderer sets:

```ts
gl.viewport(pane.x, pane.y, pane.width, pane.height);
gl.scissor(pane.x, pane.y, pane.width, pane.height);
```

This keeps each pane's draw calls isolated while sharing shaders, the glyph atlas texture, and instance buffers. The approach bypasses Chrome's limit of 16 active WebGL contexts per page.
