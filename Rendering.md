react-term includes three rendering backends and auto-detects the best one at runtime. The renderer is separated from the VT parser; all backends implement the `IRenderer` interface defined in [`packages/web/src/renderer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts).

## Strategy Decision Tree

```mermaid
flowchart TD
  A[Start] --> B{SharedArrayBuffer\navailable?}
  B -- No --> MT["Canvas2DRenderer\n(main thread)"]
  B -- Yes --> C{OffscreenCanvas\navailable?}
  C -- No --> PW["Parser Worker +\nWebGLRenderer\n(main thread)"]
  C -- Yes --> D{renderMode?}
  D -- offscreen --> FW["Full Worker Mode\nParser Worker +\nRender Worker"]
  D -- main --> PW
  D -- auto --> E{WebGL2\navailable?}
  E -- No --> MT
  E -- Yes --> FW
```

| Strategy | `renderMode` | `renderer` | Parser thread | Render thread |
|----------|-------------|------------|---------------|---------------|
| Full Worker | `auto`/`offscreen` | `auto`/`webgl` | Web Worker | Render Worker (OffscreenCanvas) |
| Parser Worker | `auto`/`main` | `auto`/`webgl` | Web Worker | Main Thread |
| Main Thread | any | `canvas2d` or fallback | Main Thread | Main Thread |

## WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) delivers hardware-accelerated rendering with a fixed draw call budget of **2 per frame**.

**Background pass** — renders colored rectangles for each cell background using instanced geometry. Each instance carries: cell position, background color (RGBA float), and selection/highlight overlay.

**Foreground pass** — renders glyphs from the atlas texture using instanced geometry. Each instance carries: cell position, atlas UV coordinates, foreground color.

**Alpha-only glyph atlas** — glyphs are rasterized once per (codepoint, bold, italic) combination into a single-channel (`R8`) texture. The shader multiplies the atlas alpha against the foreground color at render time. This avoids duplicating glyphs for every possible foreground color (the Warp/Zed approach).

```
Glyph atlas layout:
┌─────────────────────────────┐
│  A  │  B  │  C  │  ...     │  Row 0: regular
│  A  │  B  │  C  │  ...     │  Row N: bold
│  A  │  B  │  C  │  ...     │  Row M: italic
└─────────────────────────────┘
All pixels: alpha only (R8 format)
```

**SharedWebGLContext** — when `TerminalPane` renders multiple panes, a single `WebGL2RenderingContext` is shared across all `WebGLRenderer` instances. Each pane calls `gl.scissor()` + `gl.viewport()` to restrict drawing to its region. This bypasses Chrome's hard limit of 16 WebGL contexts per page.

## Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback, implemented using the `CanvasRenderingContext2D` API.

- Measures cell dimensions using `measureText` on the first render
- Per-frame: iterates dirty rows, fills background rects, then draws each glyph string
- Renders the cursor as a solid block, underline, or bar based on `CursorState.style`
- Selection is drawn as a translucent overlay; search highlights use a distinct color

## OffscreenCanvas Render Worker

When `renderMode` is `'offscreen'` (or `'auto'` with SAB + OffscreenCanvas available), `RenderBridge` transfers canvas control to a render Web Worker via `transferControlToOffscreen()`. The worker:

1. Receives the `SharedArrayBuffer` and a reference to the transferred `OffscreenCanvas`
2. Runs the `WebGLRenderer` in its own event loop
3. Reads dirty-row bits and cursor data from the SAB using `Atomics.load` each frame
4. Reports FPS back to the main thread via `postMessage`

This allows the GPU work to be fully decoupled from both React rendering and VT parsing.

## 256-Color Palette

Both `Canvas2DRenderer` and `WebGLRenderer` use a shared `build256Palette` helper:

- **Indices 0–15** — mapped from the active `Theme` object (ANSI colors)
- **Indices 16–231** — 6×6×6 RGB color cube
- **Indices 232–255** — grayscale ramp (8–238, step 10)

RGB colors (SGR 38;2;r;g;b and 48;2;r;g;b) are stored separately in `CellGrid.rgbColors` and bypass the palette index entirely.

## IRenderer Interface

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

All renderer backends implement this interface, making them interchangeable.
