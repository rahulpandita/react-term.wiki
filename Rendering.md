react-term supports three rendering backends that are selected automatically at runtime based on browser capabilities. The rendering subsystem is implemented in [`packages/web/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/web/src).

## Strategy Auto-Detection

The strategy decision happens inside `WebTerminal` during initialization:

```mermaid
flowchart TD
  A["WebTerminal init"] --> B{"SharedArrayBuffer\n+ crossOriginIsolated?"}
  B -->|No| C["Canvas2DRenderer\non main thread"]
  B -->|Yes| D{"renderMode = 'auto'\nor 'offscreen'?"}
  D -->|No - 'main'| E["WebGLRenderer\non main thread"]
  D -->|Yes| F{"OffscreenCanvas\navailable?"}
  F -->|No| E
  F -->|Yes| G["RenderBridge →\nWebGLRenderer\nin render worker"]
```

| Condition | Renderer | Thread |
|-----------|----------|--------|
| No SAB | `Canvas2DRenderer` | Main |
| SAB, `renderMode: 'main'` | `WebGLRenderer` | Main |
| SAB + OffscreenCanvas | `WebGLRenderer` via `RenderBridge` | Render Worker |
| WebGL2 unavailable | `Canvas2DRenderer` | Main (fallback) |

## Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback that works in all modern browsers:

- Uses the HTML5 Canvas 2D API (`CanvasRenderingContext2D`)
- Iterates dirty rows from `CellGrid.dirtyRows` and redraws only changed rows
- Renders background rectangles first, then character glyphs via `fillText`
- Supports 256-color palette (0–15 from theme, 16–231 from 6×6×6 color cube, 232–255 grayscale ramp) and 24-bit RGB true color
- Handles all SGR attributes: bold, italic, underline, strikethrough, inverse, wide characters
- Draws cursor (block, underline, or bar styles) and selection highlights

## WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) uses WebGL2 for hardware-accelerated rendering:

### Rendering Pipeline

```mermaid
flowchart LR
  CG["CellGrid SAB"] --> DR["Dirty Row Scan"]
  DR --> BG["Background Pass\n(instanced rects)"]
  DR --> FG["Foreground Pass\n(instanced glyphs)"]
  BG --> GPU["GPU - drawElementsInstanced"]
  FG --> Atlas["Glyph Atlas Texture"]
  Atlas --> GPU
  GPU --> Canvas["(canvas)"]
```

**Draw call budget per frame: 2**
1. **Background pass** — one instanced draw call renders all cell backgrounds as colored rectangles
2. **Foreground pass** — one instanced draw call renders all visible glyphs from the glyph atlas

### Glyph Atlas

The glyph atlas is an **alpha-only** monochrome texture. Each glyph is rasterized once (on first use) by drawing it to an offscreen Canvas 2D context and extracting the alpha channel. At render time, the foreground color is applied by multiplying the atlas alpha against the desired color in the shader.

Glyphs are indexed by `(codepoint, bold, italic)` tuple. The atlas grows dynamically as new glyphs are encountered.

### SharedWebGLContext

When multiple `Terminal` components are rendered on the same page (e.g., in a `TerminalPane` split layout), they share a single `WebGL2RenderingContext` via `SharedWebGLContext`. This bypasses Chrome's 16-context-per-page limit and reduces GPU memory usage.

## OffscreenCanvas Render Worker

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) manages the OffscreenCanvas render worker:

1. Detects `OffscreenCanvas` support via `canUseOffscreenCanvas()`
2. Calls `canvas.transferControlToOffscreen()` to transfer the canvas to the worker thread
3. The worker thread runs the full `WebGLRenderer` independently from the main thread
4. The main thread sends cursor/selection/theme/resize updates via `postMessage`
5. The render worker reports FPS metrics back via `postMessage`

This means the render loop never blocks on JavaScript execution — even under heavy main-thread load (React reconciliation, JavaScript parsing) the terminal canvas continues to paint at full frame rate.

## Configuration

Rendering strategy can be explicitly controlled on `WebTerminal`, `Terminal`, and `NativeTerminal`:

| Option | Values | Description |
|--------|--------|-------------|
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | Backend selection. `'auto'` tries WebGL2 first |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | Thread selection. `'offscreen'` requires OffscreenCanvas |
| `useWorker` | `boolean` | Whether to run the VT parser in a Web Worker |
