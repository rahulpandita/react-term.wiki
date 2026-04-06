The `@next_term/web` package provides everything needed to embed a terminal in a web browser: the main `WebTerminal` orchestrator, WebGL2 and Canvas 2D renderers, Web Worker bridges, a shared multi-pane context, and addons.

Source: [`packages/web/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/web/src)

## WebTerminal

[`packages/web/src/web-terminal.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts)

`WebTerminal` is the main entry point. It orchestrates the `BufferSet`, input handling, rendering, and worker bridges.

**Constructor:** `new WebTerminal(container: HTMLElement, options?: WebTerminalOptions)`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `cols` | `number` | `80` | Terminal columns (capped at 500) |
| `rows` | `number` | `24` | Terminal rows (capped at 500) |
| `fontSize` | `number` | `14` | Font size in CSS pixels |
| `fontFamily` | `string` | `'Menlo', monospace` | Font family |
| `theme` | `Partial(Theme)` | VS Code Dark | Color theme |
| `scrollback` | `number` | `1000` | Scrollback history lines |
| `useWorker` | `boolean` | auto (SAB-dependent) | Run VT parser in a Web Worker |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Use OffscreenCanvas render worker |
| `sharedContext` | `SharedWebGLContext` | — | Register with a shared multi-pane context |
| `paneId` | `string` | — | Unique ID within the shared context |
| `onData` | `(data: Uint8Array) => void` | — | Callback for data to send to the PTY |
| `onResize` | `(size) => void` | — | Callback when the terminal is resized |
| `onTitleChange` | `(title: string) => void` | — | Callback for OSC title changes |

**Key methods:**

| Method | Description |
|--------|-------------|
| `write(data: string \| Uint8Array)` | Feed data to the VT parser |
| `resize(cols, rows)` | Resize the terminal |
| `focus()` / `blur()` | Manage input focus |
| `fit()` | Resize to fill the container |
| `setTheme(theme)` | Update colors |
| `setFont(fontSize, fontFamily)` | Update font |
| `loadAddon(addon)` | Attach an addon |
| `dispose()` | Tear down all resources |

## WorkerBridge

[`packages/web/src/worker-bridge.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts)

`WorkerBridge` manages the lifecycle of the VT parser Web Worker and implements flow control to prevent unbounded memory growth when the PTY produces data faster than the worker can parse it.

**Flow control watermarks:**

| Constant | Value | Behavior |
|----------|-------|----------|
| `HIGH_WATERMARK` | 2 MB | Pause queuing new writes when pending bytes exceed this |
| `LOW_WATERMARK` | 512 KB | Resume sending from the write queue when pending bytes drop below this |

The write queue drains automatically after each `FlushMessage` from the worker reports how many bytes were processed.

When SAB is available, the worker writes cells directly into the shared buffer and sends only a cursor update on flush. When SAB is unavailable, the worker transfers a cell `ArrayBuffer` and dirty-row bitmap; the bridge copies only the changed rows into the main-thread grid.

## RenderBridge

[`packages/web/src/render-bridge.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts)

`RenderBridge` manages the OffscreenCanvas render worker for the Full Worker rendering strategy.

- `start(sharedBuffer, cols, rows)` — transfers canvas control to the worker
- `updateCursor(cursor)` / `updateSelection(selection)` — relay display state
- `resize(cols, rows, sharedBuffer)` — send new grid dimensions
- `setTheme(theme)` / `setFont(fontSize, fontFamily)` — relay style changes
- `dispose()` — terminate the worker

Feature detection: `canUseOffscreenCanvas()` checks for both `OffscreenCanvas` and `transferControlToOffscreen`.

## WebGLRenderer

[`packages/web/src/webgl-renderer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts)

`WebGLRenderer` implements `IRenderer` using WebGL2 with instanced rendering.

**Rendering pipeline (2 draw calls per frame):**

1. **Background pass** — one instanced rect per cell using `drawElementsInstanced`
2. **Glyph pass** — one instanced quad per non-space cell, sampling from the alpha-only glyph atlas

**Key optimizations:**

- **Double-buffered VBOs** — `bgInstanceVBOs[2]` and `glyphInstanceVBOs[2]` toggle each frame to prevent GPU pipeline stalls while the previous frame is still being consumed
- **Dedicated overlay VBO** — cursor, selection, and highlights use a separate VBO so the main double-buffer is never overwritten mid-frame
- **Dirty-row incremental rebuild** — on frames after the first, only rows marked dirty are repacked into the instance buffer; clean rows reuse previously computed data
- **Cached uniform/attrib locations** — all `gl.getUniformLocation` and `gl.getAttribLocation` calls happen once during `initGLResources`, not per frame
- **Software renderer bypass** — if SwiftShader or llvmpipe is detected, construction falls back to `Canvas2DRenderer`
- **Context loss/restore** — event handlers re-initialize GL resources and restart the render loop on context restore

**GlyphAtlas** rasterizes glyphs to an `OffscreenCanvas` and uploads the alpha channel to a WebGL texture. The cache key is `codepoint_bold_italic`. The atlas grows dynamically up to 4096 × 4096.

## SharedWebGLContext

[`packages/web/src/shared-context.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/shared-context.ts)

`SharedWebGLContext` routes rendering for all terminal panes through a single WebGL2 context, bypassing Chrome's 16-context-per-page limit.

**Architecture — batched O(1) rendering:**

```mermaid
flowchart LR
  subgraph Panes
    P1["Pane A\n(CellGrid + viewport)"]
    P2["Pane B\n(CellGrid + viewport)"]
    P3["Pane N..."]
  end
  SWC["SharedWebGLContext\n(single GL context)"]
  Atlas["Shared GlyphAtlas"]
  Canvas["Overlay (canvas)\n(position: absolute)"]
  P1 --> SWC
  P2 --> SWC
  P3 --> SWC
  Atlas --> SWC
  SWC --> Canvas
```

Each registered terminal provides its `CellGrid`, `CursorState`, and a viewport rectangle (CSS pixels relative to the overlay canvas). On each frame:

1. Each terminal's dirty rows are repacked into per-terminal cached instance buffers
2. All per-terminal buffers are concatenated into combined `bgInstances` and `glyphInstances` Float32Arrays with per-instance viewport offsets baked in
3. A single `bufferData` upload + `drawElementsInstanced` call renders all panes in one pass

**Per-terminal dirty tracking** — `terminalRowBgOffsets`, `terminalRowBgCounts`, `terminalRowGlyphOffsets`, and `terminalRowGlyphCounts` track the instance-buffer slice for each terminal row. Only dirty rows are rebuilt; `terminalBgData`/`terminalGlyphData` cache the last-rendered state for clean terminals.

**Double-buffered VBOs** — `bgInstanceVBOs[2]` / `glyphInstanceVBOs[2]` toggle via `bufferIndex` each frame.

**API:**

| Method | Description |
|--------|-------------|
| `init()` | Initialize the WebGL context (must be called after the canvas is in the DOM) |
| `addTerminal(id, grid, cursor)` | Register a pane |
| `setViewport(id, x, y, w, h)` | Update a pane's viewport rectangle (CSS pixels) |
| `updateTerminal(id, grid, cursor)` | Replace a pane's grid reference (e.g. after resize) |
| `removeTerminal(id)` | Deregister a pane |
| `render()` | Render one frame |
| `startRenderLoop()` / `stopRenderLoop()` | Manage the `requestAnimationFrame` loop |
| `syncCanvasSize(w, h)` | Resize the overlay canvas |
| `getCanvas()` | Get the shared overlay `(canvas)` element |
| `setTheme(theme)` | Update colors |
| `dispose()` | Release all GL resources |

> **Note:** `init()` throws if WebGL2 is unavailable or a software renderer is detected. `TerminalPane` catches this and falls back to independent per-pane rendering.

## webgl-utils

[`packages/web/src/webgl-utils.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-utils.ts)

Shared color-resolution utility used by both `WebGLRenderer` and `SharedWebGLContext`:

```ts
resolveColorFloat(
  colorIdx: number,
  isRGB: boolean,
  grid: CellGrid,
  col: number,
  isForeground: boolean,
  paletteFloat: ColorFloat4[],
  themeFgFloat: ColorFloat4,
  themeBgFloat: ColorFloat4,
): ColorFloat4
```

Returns an RGBA `[r, g, b, a]` tuple in 0–1 range. RGB colors are read from `grid.rgbColors`; indexed colors are looked up in `paletteFloat`; default fg/bg colors map to theme floats.

## Canvas2DRenderer

[`packages/web/src/renderer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts)

`Canvas2DRenderer` implements `IRenderer` using the 2D canvas API. It renders only dirty rows per frame (`drawBackground` + `drawGlyph` per cell) and is used as a universal fallback when WebGL2 is unavailable or on software rasterizers.

The `build256Palette(theme)` function builds the full 256-color string array (0–15: theme ANSI colors; 16–231: 6×6×6 color cube; 232–255: grayscale ramp) and is shared with `SharedWebGLContext`.

## Addons

Addons are loaded via `terminal.loadAddon(addon)` and extend `WebTerminal` functionality.

### SearchAddon

Regex-capable text search with highlighted match rendering.

```ts
import { SearchAddon } from '`@next_term/web`';

const search = new SearchAddon();
terminal.loadAddon(search);

search.findNext('error', { caseSensitive: false, regex: true });
search.findPrev('error');
search.clearSearch();
```

### WebLinksAddon

Auto-detects URLs in terminal output and makes them clickable.

```ts
import { WebLinksAddon } from '`@next_term/web`';

terminal.loadAddon(new WebLinksAddon());
// URLs are now clickable links
```

### FitAddon

Resizes the terminal columns and rows to fill its container element.

```ts
import { FitAddon } from '`@next_term/web`';

const fit = new FitAddon();
terminal.loadAddon(fit);

fit.fit(); // call after container resize
```

Alternatively, use the `autoFit` option in the [[React-Package|React-Package]] `Terminal` component for automatic fitting via `ResizeObserver`.

## Write Data Flow

The sequence below shows how data flows from `WebTerminal.write()` to a rendered frame:

```mermaid
sequenceDiagram
  participant App
  participant WT as WebTerminal
  participant WB as WorkerBridge
  participant PW as Parser Worker
  participant SAB as SharedArrayBuffer
  participant RAF as rAF loop

  App->>WT: write(data)
  WT->>WB: write(data)
  WB->>PW: postMessage({type:'write', data}) [transfer]
  PW->>SAB: write cells + mark dirty rows
  PW->>WB: postMessage({type:'flush', cursor, bytesProcessed})
  WB->>WT: onFlush(isAlternate)
  WT->>RAF: schedule render
  RAF->>SAB: read dirty rows
  RAF->>Canvas: drawElementsInstanced (bg + glyph pass)
```
