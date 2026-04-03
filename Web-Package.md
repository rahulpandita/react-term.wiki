The `@next_term/web` package provides the browser-side terminal implementation: rendering backends, worker orchestration, input handling, accessibility, and the addons system. Source: [`packages/web/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/web/src).

```mermaid
flowchart LR
  WT["WebTerminal"] --> WB["WorkerBridge"]
  WT --> RB["RenderBridge"]
  WT --> IH["InputHandler"]
  WT --> AM["AccessibilityManager"]
  WT --> R2D["Canvas2DRenderer"]
  WT --> WGL["WebGLRenderer"]
  WB --> PW["Parser Worker"]
  RB --> RW["Render Worker"]
  PW -->|SAB| SAB["CellGrid SAB"]
  RW -->|SAB| SAB
```

## WebTerminal

[`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) is the main orchestrator for the `@next_term/web` package. It manages the full terminal lifecycle:

1. Allocates `CellGrid`, `BufferSet`, and `VTParser`
2. Creates `WorkerBridge` (when `useWorker: true`) to run the VT parser in a Web Worker
3. Creates `RenderBridge` (when OffscreenCanvas is available) to run WebGL2 in a render worker, or falls back to main-thread `WebGLRenderer` / `Canvas2DRenderer`
4. Attaches `InputHandler` for keyboard, mouse, and touch events
5. Starts the `requestAnimationFrame` render loop (main thread rendering only)

**Constructor options (`WebTerminalOptions`):**

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `cols` | `number` | `80` | Terminal columns |
| `rows` | `number` | `24` | Terminal rows |
| `fontSize` | `number` | `16` | Font size in pixels |
| `fontFamily` | `string` | `'Courier New', monospace` | Font family |
| `theme` | `Partial(Theme)` | `DEFAULT_THEME` | Color scheme |
| `scrollback` | `number` | `1000` | Scrollback buffer lines |
| `useWorker` | `boolean` | `true` when SAB available | Run VT parser in Web Worker |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend selection |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Render worker selection |
| `onData` | `(data: Uint8Array) => void` | — | PTY data callback |
| `onResize` | `(size) => void` | — | Resize event callback |
| `onTitleChange` | `(title: string) => void` | — | Title change callback |

**Key methods:** `write(data)`, `resize(cols, rows)`, `focus()`, `blur()`, `fit()`, `loadAddon(addon)`, `getCellSize()`, `dispose()`.

## WorkerBridge

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the parser Web Worker lifecycle:

- Spawns the parser worker and transfers the `SharedArrayBuffer` (when available)
- Routes `write()` and `resize()` calls to the worker via `postMessage`
- Receives `flush` messages from the worker containing dirty row data and cursor state
- Implements flow control with a **high watermark** (500 KB) / **low watermark** (100 KB) scheme to prevent unbounded memory growth
- Falls back to `Transferable ArrayBuffer` when SAB is unavailable (data is copied back via message)

## RenderBridge

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) manages the OffscreenCanvas render worker:

- Detects `OffscreenCanvas` support via `canUseOffscreenCanvas()`
- Transfers the `(canvas)` to the worker via `transferControlToOffscreen()`
- Relays cursor updates, selection changes, theme changes, and resize events to the worker
- Reports FPS metrics via optional `onFps` callback

When OffscreenCanvas is unavailable, `WebTerminal` falls back to running the renderer on the main thread.

## Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback renderer using the HTML5 Canvas 2D API:

- Iterates dirty rows and redraws only changed cells each frame
- Renders backgrounds, then glyphs using `fillText`
- Handles 256-color palette, 24-bit RGB, and all SGR attributes
- Draws cursor and selection highlights

## WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) is the high-performance hardware-accelerated renderer:

- **Two draw calls per frame**: one for cell backgrounds (instanced colored rects) and one for foreground glyphs (instanced textured quads)
- **Alpha-only glyph atlas** — glyphs are rasterized once into a monochrome texture atlas; foreground color is applied by multiplying at render time
- **`drawElementsInstanced`** — one GPU call renders all visible cells of each type
- Falls back to `Canvas2DRenderer` internally when WebGL2 context creation fails

**SharedWebGLContext** is a shared WebGL2 context used across multiple `WebTerminal` instances in a multi-pane layout, bypassing Chrome's 16-context-per-page limit.

## InputHandler

[`InputHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/input-handler.ts) translates browser events into VT sequences:

- **Keyboard** — legacy VT sequences by default; switches to Kitty CSI `u` format when `kittyFlags` bit 0 is set (disambiguate mode)
- **Mouse** — button press/release and motion events in X10, normal, button, and any-event tracking modes
- **Touch** — touch-to-mouse event translation
- **Paste** — bracketed paste injection with nested marker stripping for injection safety

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) maintains a parallel DOM for screen reader support:

- Creates an off-screen `(div role="grid" aria-label="Terminal output" aria-readonly="true")` container
- Mirrors `CellGrid` content into ARIA row elements, throttled to **10 Hz** (100 ms) to limit CPU usage
- The container is positioned absolutely with `clip-path: inset(50%)` — invisible to sighted users but accessible to screen readers (unlike `display: none`)

See [[Accessibility]] for full details.

## Addons

The addons system extends `WebTerminal` with optional features loaded at runtime via `terminal.loadAddon(addon)`.

### SearchAddon

[`SearchAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/search.ts) provides regex-capable text search across the terminal's visible rows:

```ts
import { SearchAddon } from '`@next_term/web`';

const searchAddon = new SearchAddon();
terminal.loadAddon(searchAddon);

// Find next match (returns SearchMatch | null)
const match = searchAddon.findNext('error', { caseSensitive: false, regex: true });

// Find previous match
const prev = searchAddon.findPrevious('error', { wholeWord: true });

// Clear all highlights
searchAddon.clearSelection();
```

`SearchOptions`: `caseSensitive?: boolean`, `wholeWord?: boolean`, `regex?: boolean`.

Matches are highlighted via the renderer's highlight range API and scrolled into view automatically.

### WebLinksAddon

[`WebLinksAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/web-links.ts) detects `(redacted) and `https://` URLs in terminal output and makes them clickable:

```ts
import { WebLinksAddon } from '`@next_term/web`';

const webLinksAddon = new WebLinksAddon(
  (url) => window.open(url, '_blank'),
);
terminal.loadAddon(webLinksAddon);
```

URL detection uses a regex scan across visible rows. The optional click handler receives the matched URL string.

### FitAddon

[`FitAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/fit.ts) automatically sizes the terminal to its container element:

```ts
import { FitAddon } from '`@next_term/web`';

const fitAddon = new FitAddon();
terminal.loadAddon(fitAddon);

// Get proposed dimensions without resizing
const dims = fitAddon.proposeDimensions(); // { cols, rows } | null

// Fit and resize immediately
fitAddon.fit();

// Fit on window resize
window.addEventListener('resize', () => fitAddon.fit());
```

`proposeDimensions()` returns `null` if the terminal is not attached or cell sizes are not yet calculated. `fit()` calls `terminal.resize()` only when the dimensions actually change.
