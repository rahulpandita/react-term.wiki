react-term auto-detects the best rendering strategy at construction time. The decision is based on whether `SharedArrayBuffer` and `OffscreenCanvas` are available in the current browser context.

## Strategy Selection

```mermaid
flowchart TD
  A[WebTerminal constructor] --> B{SAB available?}
  B -- No --> C[Main Thread Strategy]
  C --> D[Canvas2DRenderer on main thread]
  B -- Yes --> E{OffscreenCanvas available?}
  E -- No --> F[Parser Worker Strategy]
  F --> G[WorkerBridge + WorkerParser]
  F --> H[WebGL2Renderer or Canvas2D on main thread]
  E -- Yes --> I[Full Worker Strategy]
  I --> J[WorkerBridge + WorkerParser]
  I --> K[RenderBridge + render-worker\nOffscreenCanvas + WebGL2]
```

| Strategy | `renderMode` | SAB | OffscreenCanvas | Parser | Renderer |
|----------|-------------|-----|-----------------|--------|----------|
| Full Worker | `'offscreen'` or `'auto'` | ✓ | ✓ | Worker | Worker (WebGL2) |
| Parser Worker | `'main'` or `'auto'` | ✓ | ✗ | Worker | Main (WebGL2) |
| Main Thread | any | ✗ | ✗ | Main | Main (Canvas 2D) |

Force a specific strategy via `WebTerminalOptions`:

```ts
new WebTerminal(container, {
  renderMode: 'main',       // Disable OffscreenCanvas worker
  renderer: 'canvas2d',     // Force Canvas 2D backend
  useWorker: false,         // Disable parser worker
});
```

## WebGL2 Renderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) provides maximum throughput with exactly two draw calls per frame.

### Glyph Atlas

The `GlyphAtlas` rasterizes glyphs to an `OffscreenCanvas` using `fillText()` and uploads them to a WebGL texture as alpha-only data. Each glyph is keyed by `(codepoint, bold, italic)`. Atlas space is managed with a shelf-packing algorithm.

**Alpha-only pattern** (Warp/Zed/Alacritty): the atlas stores only the alpha channel. The fragment shader multiplies the sampled alpha by the cell's foreground color at render time. This means each unique glyph shape is stored once regardless of how many colors it is rendered in.

### Draw Calls

1. **Background pass** — one `drawElementsInstanced` call for all cell background rectangles (skip default-background cells)
2. **Glyph pass** — one `drawElementsInstanced` call for all non-space characters, sampling the glyph atlas

Selection highlights and the cursor are rendered as additional instanced rect draws within the background pass.

### Fallback

If `getContext('webgl2')` fails, `WebGLRenderer` automatically falls back to `Canvas2DRenderer`.

## Canvas 2D Renderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) renders using the standard 2D canvas API and works in all environments.

- Skips rows that are not dirty — only redraws changed content
- Tracks the previous cursor row to erase the cursor ghost before drawing the new position
- Measures cell dimensions at construction using `measureText()` on an off-screen canvas
- Supports selection ranges and search highlight ranges
- Uses a `requestAnimationFrame` loop when running on the main thread

### 256-Color Palette

Built at construction time via `build256Palette(theme)`:
- Indices 0–15: mapped from the `Theme` object (ANSI named colors)
- Indices 16–231: 6×6×6 RGB color cube (`cubeLevels = [0, 0x5f, 0x87, 0xaf, 0xd7, 0xff]`)
- Indices 232–255: grayscale ramp (8, 18, 28, … 238)

## OffscreenCanvas Render Worker

When the Full Worker strategy is active, [`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) transfers `OffscreenCanvas` ownership to a dedicated render worker (`render-worker.ts`). The render worker:

1. Receives the `SharedArrayBuffer` and reads cell data directly via `Uint32Array`
2. Runs its own `requestAnimationFrame`-equivalent loop
3. Polls dirty rows via `Atomics.load` to determine which rows need redrawing
4. Reports frame rate back to the main thread via `postMessage`

This leaves the main thread free for React reconciliation and DOM event handling.

## Multi-Pane Shared Context

When multiple `Terminal` components are rendered (e.g. via `TerminalPane`), they share a single `WebGLRenderingContext`. Each pane sets `gl.viewport()` and `gl.scissor()` to its own bounds before drawing. This bypasses Chrome's limit of 16 active WebGL contexts per page.
