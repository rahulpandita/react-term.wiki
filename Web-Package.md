The `@next_term/web` package ([`packages/web/`](https://github.com/rahulpandita/react-term/tree/main/packages/web)) provides `WebTerminal` and all browser-specific infrastructure: Web Workers, WebGL2/Canvas 2D renderers, input handling, accessibility, and addons.

## Data Write Flow

The following sequence shows how terminal data travels from `WebTerminal.write()` to the rendered frame:

```mermaid
sequenceDiagram
  participant App
  participant WT as WebTerminal
  participant WB as WorkerBridge
  participant PW as Parser Worker
  participant SAB as SharedArrayBuffer
  participant RW as Render Worker

  App->>WT: write(data)
  WT->>WB: write(data)
  WB->>PW: postMessage({type:'write'}, [data])
  PW->>SAB: VTParser writes cells + markDirty()
  PW-->>WB: postMessage({type:'flush', cursor})
  WB-->>WT: onFlush(isAlternate)
  RW->>SAB: isDirty(row)? render row
  RW->>RW: clearDirty(row)
```

## WebTerminal

[`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) is the main orchestrator. It:

- Creates `BufferSet` and `CellGrid` on the main thread, allocating `SharedArrayBuffer`s for both normal and alternate screens
- Starts `WorkerBridge` (parser off-thread) or `VTParser` (main thread fallback) depending on `useWorker` and SAB availability
- Starts `RenderBridge` (OffscreenCanvas worker) or a main-thread `WebGLRenderer` / `Canvas2DRenderer` depending on `renderMode` and feature support
- Owns the `requestAnimationFrame` loop when rendering on the main thread
- Manages `InputHandler`, `AccessibilityManager`, addons, and scrollback viewport

### Constructor Options

| Option | Default | Description |
|--------|---------|-------------|
| `cols` | 80 | Terminal columns |
| `rows` | 24 | Terminal rows |
| `fontSize` | 14 | Font size in CSS pixels |
| `fontFamily` | `'Menlo', ...` | Font stack |
| `fontWeight` | 400 | Normal text CSS font-weight |
| `fontWeightBold` | 700 | Bold text CSS font-weight |
| `theme` | VS Code Dark | Partial `Theme` override |
| `scrollback` | 1000 | Scrollback lines (max 5000) |
| `useWorker` | `true` when SAB available | Run VT parser in a Web Worker |
| `renderer` | `'auto'` | `'auto'` \| `'webgl'` \| `'canvas2d'` |
| `renderMode` | `'auto'` | `'auto'` \| `'offscreen'` \| `'main'` |
| `sharedContext` | — | `SharedWebGLContext` for multi-pane |
| `paneId` | — | Unique pane ID within shared context |

Dimensions are clamped to `MAX_COLS = MAX_ROWS = 500`.

## WorkerBridge

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the lifecycle of the parser Web Worker.

### SharedArrayBuffer Sharing

On `start()` and `resize()`, `WorkerBridge` calls the private `getSharedBuffers()` helper to include both the normal-screen SAB and the alternate-screen SAB in the message:

```ts
worker.postMessage({
  type: 'init',
  cols, rows, scrollback,
  sharedBuffer: grid.getBuffer(),        // normal screen SAB
  sharedAltBuffer: altGrid.getBuffer(),  // alternate screen SAB
});
```

The parser worker uses these to construct its `BufferSet` over the **same** memory as the main-thread renderer. Without the alternate buffer SAB, fullscreen apps (vim, top, htop) render blank because the worker writes to a private buffer that the renderer never reads.

### Flow Control

| Constant | Value | Purpose |
|----------|-------|--------|
| `HIGH_WATERMARK` | 2 MB | Pause writes when pending bytes exceed this |
| `LOW_WATERMARK` | 512 KB | Resume writes when pending bytes drop below this |

Writes that arrive while paused are queued in `writeQueue` and drained after a `flush` message reduces `pendingBytes` below the low watermark.

### Non-SAB Fallback

When SAB is unavailable the worker owns its own `ArrayBuffer` and sends back cell data as `Transferable` objects in the `flush` message. `WorkerBridge.applyFlush()` copies only dirty rows from the transferred buffer into the main-thread `CellGrid`.

## RenderBridge

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) transfers the `(canvas)` element's control surface to the render worker via `canvas.transferControlToOffscreen()`. The render worker runs its own `requestAnimationFrame` loop using a WebGL2 context, keeping the entire render pipeline off the main thread.

## Canvas2DRenderer

The Canvas 2D renderer ([`renderer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts)) is the universal fallback. It renders only dirty rows on each frame using `fillRect` for backgrounds and `fillText` for glyphs.

## WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) renders the terminal with exactly **2 draw calls per frame**:

1. **Background pass** — one instanced draw for all non-default background cells
2. **Glyph pass** — one instanced draw for all visible characters

Glyphs are cached in an alpha-only `GlyphAtlas` (an `OffscreenCanvas`). Colors are applied at render time via shader multiplication, so a single atlas entry serves all color variants of the same glyph. `hexToFloat4` supports all CSS color formats (hex, `rgb()`, `rgba()`, `hsl()`, `oklch()`, named colors) using a 1×1 `OffscreenCanvas` as a CSS engine in worker contexts.

## InputHandler

[`InputHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/input-handler.ts) translates DOM `keydown`, `keyup`, mouse, touch, and paste events into VT byte sequences. It supports the Kitty keyboard protocol enhancement levels (1–16) and sends output via the `onData` callback.

## AccessibilityManager

See [[Accessibility]] for details on the parallel ARIA DOM.

## SharedWebGLContext

[`SharedWebGLContext`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/shared-context.ts) multiplexes any number of terminal panes through a single WebGL2 context, bypassing Chrome's 16-context-per-page limit.

Each registered pane provides its `CellGrid`, `CursorState`, and a **viewport rectangle in CSS pixels**. On each `render()` call, the context:

1. Checks all registered terminals for dirty rows — if none are dirty, the call returns immediately (`preserveDrawingBuffer: true` retains the previous frame)
2. Packs per-instance data for all panes into a single buffer with per-instance viewport offsets
3. Issues one background draw call and one glyph draw call for all panes combined

This architecture delivers 120 FPS for 16-pane layouts — a 4× improvement over per-pane contexts which saturate at ~30 FPS.

## Addons

### SearchAddon

```ts
import { SearchAddon } from '`@next_term/web`';

const search = new SearchAddon();
terminal.loadAddon(search);

// Find next match (supports regex)
search.findNext('error', { caseSensitive: false, regex: true });
search.findPrevious('error');
```

### WebLinksAddon

```ts
import { WebLinksAddon } from '`@next_term/web`';

const links = new WebLinksAddon((event, uri) => {
  window.open(uri, '_blank');
});
terminal.loadAddon(links);
```

URLs are detected automatically. Clicking a highlighted URL invokes the callback.

### FitAddon

```ts
import { FitAddon } from '`@next_term/web`';

const fit = new FitAddon();
terminal.loadAddon(fit);

// Resize terminal to fill its container
fit.fit();

// Or enable auto-fit on container resize
fit.activate();
```

Addons are loaded via `terminal.loadAddon(addon)` and disposed automatically when the terminal is disposed.
