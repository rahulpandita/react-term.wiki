react-term supports three rendering strategies, selected automatically at startup based on browser capabilities. All strategies share the same `IRenderer` interface; switching between them requires no application code changes.

## Strategy Selection

```mermaid
flowchart TD
  A{SharedArrayBuffer\n+ crossOriginIsolated?}
  B{OffscreenCanvas\n+ transferControlToOffscreen?}
  C[Full Worker\nParser worker + Render worker\nOffscreenCanvas WebGL2]
  D[Parser Worker\nParser worker + Main-thread WebGL2]
  E[Main Thread\nCanvas 2D on main thread]
  F[renderMode override]

  A -- No --> E
  A -- Yes --> B
  B -- Yes --> C
  B -- No --> D
  F -- 'main' --> E
  F -- 'offscreen' --> C
```

The detection logic lives in [`web-terminal.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts). Passing `renderMode: 'offscreen'` will throw if `OffscreenCanvas` is not available; `renderMode: 'main'` always uses main-thread rendering regardless of capabilities.

## WebGL2 Renderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) is the high-performance backend. Its design is inspired by Alacritty, Warp, and the xterm.js WebGL addon.

### Two Draw Calls Per Frame

Each frame consists of exactly two instanced draw calls:

1. **Background pass** — one quad per cell, colored by background index/RGB; handles inverse video and selection highlights
2. **Foreground pass** — one quad per non-space glyph, reads UV coordinates from the glyph atlas and multiplies atlas alpha by the foreground color in the fragment shader

This bound is constant regardless of terminal size; a 220×50 terminal makes the same two draw calls as an 80×24 terminal.

### Alpha-Only Glyph Atlas

[`GlyphAtlas`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) rasterizes glyphs onto an `OffscreenCanvas` in grayscale (alpha channel only):

- A cache key encodes `codepoint_bold_italic` — only three variants per character are needed
- Color is applied per-instance in the vertex/fragment shader: `textColor * atlasAlpha`
- The atlas grows dynamically; if full, the renderer falls back to `Canvas2DRenderer`
- Cache lookups use a `Map(string, GlyphInfo)` with `{ u, v, w, h, pw, ph }` texture coordinates

### Instance Buffers

Pre-allocated `Float32Array` instance buffers hold per-cell rendering data. On each frame, only dirty rows (as reported by `CellGrid.dirtyRows`) are re-packed into the buffers before issuing draw calls.

## Canvas 2D Renderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback. It:

- Renders directly to a `2DRenderingContext`
- Builds a full 256-color palette (`build256Palette()`) from the active theme at construction time
- Skips cells where the codepoint is space or zero (background already drawn)
- Supports all the same attribute rendering as WebGLRenderer (bold, italic, underline, strikethrough, inverse, selection highlights)

## OffscreenCanvas Render Worker

When `RenderBridge` is active (Full Worker mode), the `WebGLRenderer` runs inside a dedicated [`render-worker.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-worker.ts) thread:

- The `OffscreenCanvas` is transferred to the worker once on init and never moved back
- The shared `CellGrid` buffer is passed at init; dirty rows are polled in the worker's own `requestAnimationFrame` loop
- Cursor and selection state arrive as lightweight `postMessage` updates
- Theme, font, and resize commands are handled synchronously in the worker

## SharedWebGLContext for Multi-Pane

[`SharedWebGLContext`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/shared-context.ts) solves a Chrome limitation: each page can have at most 16 active WebGL contexts. `TerminalPane` with many splits would exhaust this limit quickly.

The solution:

- A single `WebGL2RenderingContext` is created on a shared overlay canvas sized to the full pane container
- Each registered terminal provides its `CellGrid`, cursor, selection, and a `viewport` rectangle (in CSS pixels)
- On each `requestAnimationFrame`, the shared context iterates all registered terminals, sets `gl.viewport()` + `gl.scissor()` to that terminal's rectangle, and renders it
- Any number of panes can be added without creating additional WebGL contexts
