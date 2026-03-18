react-term supports three rendering strategies that are selected automatically based on browser capabilities.

## Strategy Selection

```mermaid
flowchart TD
  start(["Terminal init"])
  sabQ{"SharedArrayBuffer\navailable?"}
  offQ{"OffscreenCanvas\navailable?"}
  FW["Full Worker\nParser Worker + Render Worker\n(OffscreenCanvas WebGL2)"]
  PW["Parser Worker\nParser Worker + Main Thread\n(Main Thread WebGL2)"]
  MT["Main Thread\nCanvas 2D on main thread"]

  start --> sabQ
  sabQ -->|yes| offQ
  sabQ -->|no| MT
  offQ -->|yes| FW
  offQ -->|no| PW
```

> **Note:** `renderMode: 'main'` forces Main Thread mode. `renderer: 'canvas2d'` forces Canvas 2D regardless of mode. `renderer: 'webgl'` throws if WebGL2 is unavailable.

## WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) is the primary high-performance backend.

### Architecture

- **Two draw calls per frame** — background rectangles (instanced quads) and foreground glyphs (instanced textured quads)
- **Alpha-only glyph atlas** — glyphs are rasterized in grayscale to a single-channel `R8` texture. Color is multiplied at shader time, so each unique (codepoint, bold, italic) glyph is stored once regardless of color (Warp/Zed pattern)
- **Instance data** — per-cell: grid position (col, row), background color, foreground color, atlas UV coordinates
- **Dirty row optimization** — only cells on rows flagged in `dirtyRows` are updated in instance buffers each frame

### Shared WebGL context (multi-pane)

When multiple `Terminal` components are rendered simultaneously, they share a single `WebGLRenderingContext` via `SharedWebGLContext`. Each pane renders into the same canvas using `gl.viewport()` + `gl.scissor()` to isolate its region. This bypasses Chrome's limit of 16 simultaneous WebGL contexts per page.

## Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback that works in every browser.

- Measures cell dimensions with a hidden `canvas.measureText()` call at construction
- On each `render()` call, iterates over all rows — draws only dirty rows
- Draws background fills, then character glyphs, then underline/strikethrough decorations, then the cursor
- Selection ranges and search highlights are rendered as semi-transparent overlay rectangles

## OffscreenCanvas Render Worker

In Full Worker mode, `RenderBridge` transfers canvas control to a dedicated render worker:

```ts
const offscreen = canvas.transferControlToOffscreen();
worker.postMessage({ type: 'init', canvas: offscreen, sharedBuffer, ... }, [offscreen]);
```

Once transferred, the main thread cannot touch the canvas. The worker runs its own `requestAnimationFrame` loop (via `self.requestAnimationFrame` on the worker). It reads dirty rows from the `SharedArrayBuffer` and draws frames independently.

Messages from main thread → render worker:

| Message type | Purpose |
|-------------|----------|
| `init` | Transfer canvas and SharedArrayBuffer, set dimensions/theme/font |
| `update` | Notify of cursor or selection change |
| `resize` | New cols/rows dimensions |
| `theme` | Color theme change |
| `font` | Font size/family change |
| `dispose` | Tear down the worker |

## 256-Color Palette

Both renderers use the same `build256Palette(theme)` function ([`renderer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts)) to construct the full 256-color table:

- **0–15** — 16 ANSI colors from the active `Theme`
- **16–231** — 6×6×6 color cube
- **232–255** — 24-step grayscale ramp
