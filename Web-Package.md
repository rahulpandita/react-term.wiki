The `@react-term/web` package is the browser runtime for react-term. It combines the core data model with rendering, input, accessibility, and worker management.

**Source:** [`packages/web/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/web/src)

## Write Data Flow

```mermaid
sequenceDiagram
  participant App
  participant WT as WebTerminal
  participant WB as WorkerBridge
  participant PW as Parser Worker
  participant SAB as SharedArrayBuffer
  participant RB as RenderBridge
  participant RW as Render Worker

  App->>WT: write(data)
  WT->>WB: write(data)
  WB->>WB: flow control check
  WB->>PW: postMessage {type:write, data}
  PW->>SAB: update cells + dirty bits
  PW-->>WB: postMessage {type:flush, cursor, bytesProcessed}
  WB->>WT: onFlush callback
  WT->>RB: update(cursor, selection)
  RB->>RW: postMessage {type:update}
  RW->>SAB: read dirty rows
  RW->>RW: draw frame (WebGL2)
```

## WebTerminal

[`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) is the main orchestrator. It:

- Creates the `BufferSet` and `VTParser` (or delegates to `WorkerBridge`)
- Selects and instantiates the renderer (`Canvas2DRenderer` or `WebGLRenderer`)
- Optionally delegates rendering to a `RenderBridge` (OffscreenCanvas worker)
- Manages the `InputHandler` for keyboard/mouse/touch
- Manages the `AccessibilityManager` for screen readers
- Runs the `requestAnimationFrame` loop when rendering on the main thread

### Constructor options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `cols` | `number` | `80` | Terminal columns |
| `rows` | `number` | `24` | Terminal rows |
| `fontSize` | `number` | `14` | Font size in px |
| `fontFamily` | `string` | Menlo/monospace stack | Font family |
| `theme` | `Partial(Theme)` | VS Code Dark+ | Color theme |
| `scrollback` | `number` | `1000` | Max scrollback lines |
| `devicePixelRatio` | `number` | `window.devicePixelRatio` | DPR for HiDPI |
| `useWorker` | `boolean` | `true` when SAB available | Parser in Web Worker |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Where rendering runs |
| `onData` | `(data: Uint8Array) => void` | — | PTY input callback |
| `onResize` | `(size) => void` | — | Resize callback |
| `onTitleChange` | `(title: string) => void` | — | OSC title callback |

## WorkerBridge

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the parser Web Worker lifecycle:

- **SAB mode** — passes the `SharedArrayBuffer` to the worker at `init`; the worker writes cells directly into the shared buffer, eliminating copy overhead
- **Transferable mode** — when SAB is unavailable, the worker sends back `ArrayBuffer` cell data on each flush via structured clone with `Transferable` transfer
- **Flow control** — HIGH_WATERMARK (500 KB) pauses new writes; LOW_WATERMARK (100 KB) resumes from the local queue
- **Resize** — resets the pending byte counter and clears the write queue

## RenderBridge

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) transfers a canvas to a render Web Worker:

- Calls `canvas.transferControlToOffscreen()` and posts the `OffscreenCanvas` to the worker
- Relays cursor, selection, theme, font, and resize messages
- Falls back gracefully when `OffscreenCanvas` is not available (`canUseOffscreenCanvas()` detection)

## Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback renderer. It:

- Measures cell size with a hidden `measureText` call at construction
- Renders only dirty rows each frame (reads `dirtyRows` from the grid)
- Supports selection highlighting and search highlight overlays
- Implements `IRenderer` — same interface as `WebGLRenderer`

## WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) is the high-performance renderer:

- **Two draw calls per frame** — one for background rectangles, one for foreground glyphs
- **Alpha-only glyph atlas** — glyphs are rasterized to a single-channel texture; color is multiplied at render time (Warp/Zed pattern), avoiding per-color glyph duplication
- **Instanced rendering** — `drawElementsInstanced` with per-cell instance data for positions, colors, and atlas UVs
- **Shared context** — supports `SharedWebGLContext` for multi-pane setups, bypassing Chrome's 16-context limit via `gl.scissor()` + `gl.viewport()` per pane
- Falls back to `Canvas2DRenderer` when WebGL2 is not available

## InputHandler

`InputHandler` attaches to the container element and translates keyboard and mouse events to VT sequences:

- Keyboard: maps DOM `KeyboardEvent` keys to VT sequences, respecting `applicationCursorKeys`, `applicationKeypad`, `bracketedPasteMode`, and modifier encoding
- Mouse: encodes mouse button/position events in default X10 or SGR format per the active `mouseProtocol` / `mouseEncoding` mode
- Selection: tracks mouse-drag selection state and exposes it to the renderer

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) maintains a parallel DOM for screen readers:

- Creates an off-screen `div[role=grid]` container (positioned absolutely, 1×1px, clipped — not `display:none`, so screen readers can traverse it)
- Each row is a `div[role=row]` with `aria-posinset` / `aria-setsize` attributes
- A `div[role=log][aria-live=polite]` live region announces new output
- Updates are throttled to 10 Hz (100 ms interval) to avoid excessive CPU usage

## Addons

react-term addons implement `ITerminalAddon` and are loaded via `WebTerminal.loadAddon(addon)`.

### SearchAddon

[`packages/web/src/addons/search.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/search.ts)

Regex-capable text search with highlighted match overlays.

```ts
import { SearchAddon } from '`@react-term/web`';

const search = new SearchAddon();
terminal.loadAddon(search);

// Find next match (wraps around)
search.findNext('error', { caseSensitive: false, regex: true });

// Find previous match
search.findPrevious('error');

// Clear all highlights
search.clearHighlights();
```

`SearchOptions`: `caseSensitive`, `wholeWord`, `regex`.

### WebLinksAddon

[`packages/web/src/addons/web-links.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/web-links.ts)

Auto-detects `(redacted) and `https://` URLs in terminal output and makes them clickable.

```ts
import { WebLinksAddon } from '`@react-term/web`';

const webLinks = new WebLinksAddon();
terminal.loadAddon(webLinks);
// URLs in terminal output are now clickable (opens in new tab)
```

### FitAddon

[`packages/web/src/addons/fit.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/fit.ts)

Resizes the terminal to fill its container element.

```ts
import { FitAddon } from '`@react-term/web`';

const fit = new FitAddon();
terminal.loadAddon(fit);

// Get proposed dimensions without applying them
const dims = fit.proposeDimensions(); // { cols, rows } | null

// Fit and apply
fit.fit();
```

The `Terminal` React component's `autoFit` prop uses the same logic internally via a `ResizeObserver`.
