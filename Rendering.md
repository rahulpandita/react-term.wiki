react-term selects a rendering strategy at runtime based on browser capabilities. This page documents the strategy selection logic, the WebGL2 and Canvas 2D renderers, and the OffscreenCanvas render worker.

## Strategy Selection

The following decision tree is evaluated in `WebTerminal`'s constructor:

```mermaid
flowchart TD
  A["Start"]
  B{"sharedContext\n+ paneId?"}  
  C["SharedWebGLContext mode\n(no-op renderer)"]
  D{"SAB + OffscreenCanvas\navailable?"}
  E["Full Worker mode\n(RenderBridge → WebGL2 in worker)"]
  F{"renderer option?"}
  G["WebGL2 on main thread"]
  H["Canvas 2D on main thread"]
  I{"WebGL2 available\n& not software?"}
  J["WebGL2 on main thread"]
  K["Canvas 2D on main thread"]
  A --> B
  B -->|Yes| C
  B -->|No| D
  D -->|Yes| E
  D -->|No| F
  F -->|webgl| G
  F -->|canvas2d| H
  F -->|auto| I
  I -->|Yes| J
  I -->|No| K
```

Software renderers (SwiftShader, llvmpipe) are detected via `WEBGL_debug_renderer_info` and bypass WebGL2 — Canvas 2D is significantly faster on software rasterizers.

## WebGLRenderer

[`packages/web/src/webgl-renderer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts)

`WebGLRenderer` uses WebGL2 instanced rendering to draw the terminal in 2 draw calls per frame.

### Draw call structure

| Pass | Buffer | Instance size | Content |
|------|--------|--------------|----------|
| Background | `bgInstances` | 6 floats | `cellCol, cellRow, r, g, b, a` |
| Glyph | `glyphInstances` | 12 floats | `cellCol, cellRow, r, g, b, a, u, v, tw, th, pw, ph` |

After the two main passes, a third overlay pass draws cursor, selection, and highlights from a dedicated `overlayVBO`.

### GlyphAtlas

Glyphs are rasterized lazily to an `OffscreenCanvas` using the Canvas 2D API and packed into an alpha-only WebGL texture (RGBA, alpha channel only is used for compositing). The cache key is `codepoint_bold_italic`. The atlas starts at 512×512 and doubles in height up to 4096px.

```mermaid
flowchart LR
  Cell["Cell (codepoint, attrs)"]
  Key["glyphCacheKey\n(codepoint_bold_italic)"]
  Atlas["GlyphAtlas\n(OffscreenCanvas → WebGL texture)"]
  GPU["GPU: alpha multiply\n+ color instanced"]
  Cell --> Key
  Key -->|"cache miss"| Atlas
  Key -->|"cache hit"| GPU
  Atlas --> GPU
```

### Performance optimizations

**Double-buffered VBOs** — `bgInstanceVBOs[2]` and `glyphInstanceVBOs[2]` alternate each frame. While the GPU consumes buffer N, the CPU writes buffer N+1, preventing pipeline stalls.

**Dirty-row incremental rebuild** — per-row metadata (`rowBgOffsets`, `rowBgCounts`, `rowGlyphOffsets`, `rowGlyphCounts`) tracks the instance-buffer slice for each row. Only dirty rows are repacked; clean rows reuse their existing data. This reduces CPU work from O(cols × rows) to O(cols × dirty_rows) per frame.

**Cached locations** — all `gl.getUniformLocation` and `gl.getAttribLocation` calls happen once in `initGLResources`; the cached handles are reused every frame.

**Dedicated overlay VBO** — cursor, selection, and highlights are packed into a separate `overlayVBO` so writing overlay data does not overwrite the active main VBO and neutralize double-buffering.

## Canvas2DRenderer

[`packages/web/src/renderer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts)

`Canvas2DRenderer` implements `IRenderer` using the 2D canvas API. It iterates dirty rows and calls `drawBackground` + `drawGlyph` per cell. It has no GPU dependency and works in all environments including software renderers.

The `IRenderer` interface:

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

## OffscreenCanvas Render Worker

[`packages/web/src/render-worker.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-worker.ts) + [`render-bridge.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts)

In Full Worker mode, the canvas is transferred to an `OffscreenCanvas` worker via `transferControlToOffscreen()`. The render worker runs its own `requestAnimationFrame` loop, reading the `SharedArrayBuffer` directly — the main thread never touches WebGL.

Message protocol:

| Message type | Direction | Payload |
|-------------|-----------|----------|
| `init` | main → worker | OffscreenCanvas (transferred), SAB, cols, rows, theme, font, DPR |
| `update` | main → worker | cursor position, selection |
| `resize` | main → worker | new cols, rows, SAB |
| `theme` | main → worker | Theme object |
| `font` | main → worker | fontSize, fontFamily |
| `dispose` | main → worker | — |
| `frame` | worker → main | fps |
| `error` | worker → main | error message (triggers fallback) |

If the render worker fails, `WebTerminal` catches the error and falls back to a main-thread `Canvas2DRenderer`.

## SharedWebGLContext Rendering

For multi-pane layouts, `SharedWebGLContext` renders all panes through one WebGL2 context. See [[Web-Package]] for full details.

**Key difference from single-pane WebGL:** instance data includes per-instance viewport offsets (`offsetX, offsetY`) so all panes are drawn to the correct screen regions in a single `drawElementsInstanced` call. The background clear uses scissor-per-pane to correctly fill each terminal's background color before the batched instanced draw.
