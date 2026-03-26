react-term selects a rendering strategy at startup based on browser capabilities. All strategies share the same terminal output — they differ only in which thread performs the draw calls.

## Strategy Selection

```mermaid
flowchart TD
  A[Start] --> B{SAB available?}
  B -->|No| C[Canvas 2D\nMain Thread]
  B -->|Yes| D{OffscreenCanvas\navailable?}
  D -->|No| E[WebGL2 or Canvas 2D\nMain Thread\nwith Parser Worker]
  D -->|Yes| F[WebGL2\nOffscreen Render Worker\n+ Parser Worker]
```

| Strategy | Requirements | Thread model |
|----------|-------------|-------------|
| **Full Worker** | SAB + OffscreenCanvas | Parser worker + render worker; main thread idle |
| **Parser Worker** | SAB only | Parser worker; renderer on main thread |
| **Main Thread** | None | Everything on main thread |

Force a specific strategy with the `renderMode` prop:

```tsx
(Terminal renderMode="auto" /)      // default
(Terminal renderMode="offscreen" /) // Full Worker
(Terminal renderMode="main" /)      // Main Thread
```

## WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) provides GPU-accelerated rendering using WebGL2.

### Glyph Atlas

Glyphs are rendered into an alpha-only texture atlas. Color is applied per-cell at render time by the shader (multiplied against the atlas alpha). This avoids duplicating glyphs for each foreground color — the same atlas works for all color combinations. This is the same approach used by Warp and Zed.

### Draw Calls

All cells are drawn in exactly 2 draw calls per frame:

1. **Background quads** — one instanced draw for all cell backgrounds
2. **Foreground glyphs** — one instanced draw for all glyph instances

### SharedWebGLContext

When multiple terminals share a page (e.g. via `TerminalPane`), a single `WebGLRenderingContext` is shared across all renderers. Each pane draws into a scissored viewport to isolate its area of the canvas. This bypasses Chrome's hard limit of 16 WebGL contexts per page.

## Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback. It uses the browser's 2D canvas API and works in all environments, including those without WebGL2 or `OffscreenCanvas` support.

Performance is adequate for most terminal workloads. For high-throughput scenarios (dense VT output, large scrollback rendering), the WebGL renderer offers significantly better frame rates.

## OffscreenCanvas and RenderBridge

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) transfers the canvas element to a dedicated render worker via `transferControlToOffscreen()`. The render worker then owns the canvas for the lifetime of the terminal.

This removes all rendering work from the main thread, leaving it free for React reconciliation and DOM event handling.

## Synchronized Output (DEC Mode 2026)

When the terminal application enables DEC mode 2026, react-term pauses the main-thread render loop until the mode is deactivated. This allows applications to write a full frame of output before any pixels are drawn, eliminating visible tearing during batch updates.

For the offscreen render worker strategy, the worker manages its own render loop and handles batching internally. See [[Core-Package#DEC-Mode-2026--Synchronized-Output]] for the `setSyncOutputCallback` API.
