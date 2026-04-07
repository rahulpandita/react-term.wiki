`@next_term/web` is the browser rendering layer. It orchestrates workers, renderers, input handling, accessibility, and the addon system on top of `@next_term/core`.

Source: [`packages/web/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/web/src)

## WebTerminal

[`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) is the main entry point. It creates and connects all subsystems.

**Constructor options** (`WebTerminalOptions`):

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `cols` | `number` | 80 | Terminal columns (max 500) |
| `rows` | `number` | 24 | Terminal rows (max 500) |
| `fontSize` | `number` | 14 | Font size in pixels |
| `fontFamily` | `string` | `'Menlo', monospace` | Font family |
| `fontWeight` | `number` | 400 | CSS font-weight for normal text |
| `fontWeightBold` | `number` | 700 | CSS font-weight for bold text |
| `theme` | `Partial(Theme)` | VS Code Dark | Color theme |
| `scrollback` | `number` | 1000 | Scrollback buffer lines |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Thread mode |
| `useWorker` | `boolean` | auto (SAB) | Run VT parser in worker |
| `sharedContext` | `SharedWebGLContext` | — | Shared context for multi-pane |
| `paneId` | `string` | — | Pane ID within shared context |
| `onData` | `(data: Uint8Array) => void` | — | Callback for outbound data |
| `onResize` | `(size) => void` | — | Callback on terminal resize |
| `onTitleChange` | `(title: string) => void` | — | Callback on OSC title change |

**Public methods:**

```ts
terminal.write(data: string | Uint8Array): void;
terminal.resize(cols: number, rows: number): void;
terminal.setTheme(theme: Partial(Theme)): void;
terminal.setFont(fontSize: number, fontFamily: string,
                 fontWeight?: number, fontWeightBold?: number): void;
terminal.loadAddon(addon: ITerminalAddon): void;
terminal.focus(): void;
terminal.blur(): void;
terminal.getCellSize(): { width: number; height: number };
terminal.dispose(): void;
```

## WorkerBridge

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the `parser-worker.ts` Web Worker lifecycle:

- Starts the worker with the SAB reference (or a Transferable `ArrayBuffer` fallback)
- Implements **flow control** with 2 MB high-watermark and 512 KB low-watermark to prevent memory exhaustion during rapid PTY output
- Receives `flush` messages updating cursor state, title, and alternate-screen mode on the main thread
- Automatically falls back to inline main-thread parsing if the worker fails to start

## RenderBridge

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) manages the `render-worker.ts` Web Worker:

- Calls `canvas.transferControlToOffscreen()` and posts the `OffscreenCanvas` to the worker on `start()`
- Sends lightweight update messages for cursor, selection, theme (`setTheme`), font (`setFont`), and terminal resize
- `fontWeight` and `fontWeightBold` are forwarded to the worker on `setFont()` and included in the `init` message
- Errors reported by the worker trigger `onError`, which causes `WebTerminal` to fall back to main-thread rendering

## Write Data Flow

```mermaid
sequenceDiagram
  participant WT as WebTerminal
  participant WB as WorkerBridge
  participant PW as parser-worker
  participant SAB as CellGrid SAB
  participant RB as RenderBridge
  participant RW as render-worker

  WT->>WB: write(data)
  WB->>PW: postMessage(data)
  PW->>SAB: setCell() per character
  PW->>PW: markDirty(row)
  PW->>WT: flush {cursor, title, isAlt}
  WT->>RB: updateCursor(cursor)
  RB->>RW: postMessage({type:'update'})
  RW->>SAB: read dirty rows
  RW->>RW: WebGL2 draw calls
```

## Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) implements `IRenderer` using the 2D canvas API:

- Renders only dirty rows per frame
- Respects `fontWeight` and `fontWeightBold` for normal and bold text
- Builds a full 256-color palette from the theme's 16 ANSI colors plus a 6×6×6 color cube and grayscale ramp
- Tracks the previous cursor position to redraw only the affected cells on cursor movement
- Used as the universal fallback when WebGL2 is unavailable, and also on the main thread to provide `getCellSize()` measurements when off-thread rendering is active

## WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) is the high-performance GPU renderer:

- **Two draw calls per frame**: one for background rectangles (instanced quads), one for foreground glyphs (instanced sprites)
- **Alpha-only glyph atlas** — glyphs are rasterized at monochrome alpha into an `OffscreenCanvas`-backed texture; foreground colors are applied as a uniform multiplier at render time, so re-coloring never requires atlas rebuilds
- **Instance data format**: `BG_INSTANCE_FLOATS = 6` (cell column, cell row, R, G, B, A) and `GLYPH_INSTANCE_FLOATS = 12` (cell column, cell row, RGBA, UV coords, glyph size)
- **Software renderer detection**: skips WebGL2 on SwiftShader, llvmpipe, and other software rasterizers (detected via `WEBGL_debug_renderer_info`) and falls back to Canvas 2D
- `hexToFloat4()` — fast CSS color parser: direct bit manipulation for `#rrggbb`/`#rgb` hex, native CSS engine via a 1×1 canvas for all other formats (rgb(), hsl(), oklch(), named colors); works in both main thread and Web Workers (uses `OffscreenCanvas` in workers)

## InputHandler

[`InputHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/input-handler.ts) handles all user input:

- **Kitty keyboard protocol** — flags 1 (CSI-u), 2 (event types), 4 (alternate shifted/base keys), 8 (all keys report), 16 (associated text)
- **Mouse** — X10, VT200, button event tracking, SGR extended mouse
- **Touch** — touch-to-mouse translation for mobile browsers
- **Paste** — bracketed paste mode, injection-safe stripping of embedded markers

## AccessibilityManager

See [[Accessibility]] for full documentation.

## SharedWebGLContext

[`SharedWebGLContext`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/shared-context.ts) enables rendering N terminal panes through a single WebGL2 context, bypassing Chrome's 16-context limit:

- Maintains a single WebGL2 context with a shared glyph atlas
- Each registered pane provides its `CellGrid`, `CursorState`, and a viewport rectangle
- All pane instance data is packed into one buffer and rendered with `gl.scissor()` per pane
- `init()` runs the same software renderer detection as `WebGLRenderer`; throws on software renderers so `TerminalPane` can fall back to per-pane Canvas 2D rendering
- `syncCanvasSize(w, h)` resizes the overlay canvas (debounced via rAF in `TerminalPane`)

```ts
const ctx = new SharedWebGLContext({ fontSize, fontFamily, theme });
ctx.init();
context.addTerminal('pane-1', grid, cursor);
context.setViewport('pane-1', x, y, width, height);
ctx.startRenderLoop();
// ...
ctx.stopRenderLoop();
ctx.dispose();
```

## Addons

See [[Web-Package#Addons]] for SearchAddon, WebLinksAddon, and FitAddon documentation.

### SearchAddon

[`SearchAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/search.ts) provides regex text search with highlighted matches.

```ts
import { SearchAddon } from '`@next_term/web`';

const search = new SearchAddon();
terminal.loadAddon(search);

search.findNext('error', { caseSensitive: false, regex: true });
search.findPrevious('error');
search.clearDecorations();
```

### WebLinksAddon

[`WebLinksAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/web-links.ts) automatically detects URLs in terminal output and makes them clickable.

```ts
import { WebLinksAddon } from '`@next_term/web`';

terminal.loadAddon(new WebLinksAddon());
```

### FitAddon

[`FitAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/fit.ts) resizes the terminal's column and row count to fill its container element.

```ts
import { FitAddon } from '`@next_term/web`';

const fit = new FitAddon();
terminal.loadAddon(fit);
fit.fit();  // call after container resize
```

All addons implement `ITerminalAddon` and are loaded via `terminal.loadAddon(addon)`. They are automatically disposed when the terminal is disposed.
