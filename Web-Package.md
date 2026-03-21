The [`@react-term/web`](https://github.com/rahulpandita/react-term/tree/main/packages/web) package provides the browser-side terminal infrastructure: the `WebTerminal` orchestrator, Web Worker bridges, WebGL2 and Canvas 2D renderers, input handling, accessibility support, and the addons system.

## WebTerminal

[`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) is the main entry point. It coordinates all subsystems and manages the render loop.

```ts
import { WebTerminal } from '`@react-term/web`';

const terminal = new WebTerminal(containerElement, {
  cols: 80,
  rows: 24,
  fontSize: 14,
  fontFamily: "'Menlo', monospace",
  scrollback: 1000,
  renderer: 'auto',      // 'auto' | 'webgl' | 'canvas2d'
  renderMode: 'auto',    // 'auto' | 'offscreen' | 'main'
  useWorker: true,
  onData: (data) => pty.write(data),
  onResize: ({ cols, rows }) => pty.resize(cols, rows),
  onTitleChange: (title) => document.title = title,
});

terminal.write('\x1b[32mHello!\x1b[0m\r\n');
terminal.resize(132, 43);
terminal.dispose();
```

| Method | Description |
|--------|-------------|
| `write(data)` | Write PTY data (string or `Uint8Array`) to the terminal |
| `resize(cols, rows)` | Resize the terminal grid |
| `focus()` / `blur()` | Manage keyboard focus |
| `fit()` | Resize to fill the container element |
| `loadAddon(addon)` | Load and activate an addon |
| `dispose()` | Tear down all workers and release resources |
| `cols` / `rows` | Current grid dimensions |
| `element` | The container `HTMLElement` |

## WorkerBridge

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the lifecycle of the VT parser Web Worker.

### Write Flow

The following diagram shows the data path from application write to screen update:

```mermaid
sequenceDiagram
  participant App as Application
  participant WT as WebTerminal
  participant WB as WorkerBridge
  participant PW as Parser Worker
  App->>WT: write(data)
  WT->>WB: write(data)
  WB->>WB: check flow control
  alt below HIGH watermark (500 KB)
    WB->>PW: postMessage({type:'write', data})
  else above HIGH watermark
    WB->>WB: queue write, pause
  end
  PW->>PW: VTParser.write()
  PW-->>WB: flush message
  WB->>WB: pendingBytes -= flushed
  alt below LOW watermark (100 KB)
    WB->>WB: drain queue, resume
  end
  WB-->>WT: onFlush(isAlternate)
```

### Flow Control

| Constant | Value | Behavior |
|----------|-------|----------|
| `HIGH_WATERMARK` | 500 KB | Pause sending new writes when pending bytes exceed this |
| `LOW_WATERMARK` | 100 KB | Resume sending when pending bytes drop below this |

### SAB vs. Transferable Fallback

When `SharedArrayBuffer` is available, the worker writes cell data directly into the shared buffer — no serialization. When unavailable, the worker sends dirty cell data back as a `Transferable` `ArrayBuffer`.

## RenderBridge

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) manages the OffscreenCanvas render worker when `renderMode` is `'offscreen'` or `'auto'` with suitable browser support.

- Transfers an `OffscreenCanvas` to the render worker via `transferControlToOffscreen()`
- Relays cursor position, selection, theme, and font configuration to the worker
- Receives FPS metrics from the worker

Feature detection: `canUseOffscreenCanvas()` checks for `OffscreenCanvas` and `transferControlToOffscreen`.

## Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback renderer using the standard Canvas 2D API (`fillText`, `fillRect`). It is selected when `renderer: 'canvas2d'` is explicitly set, when WebGL2 is not available, or when `renderMode: 'main'` is used.

## WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) uses WebGL2 for high-performance rendering.

- **Alpha-only glyph atlas**: Glyphs are rasterized to a single-channel texture. Color is applied at render time via shader multiplication — each glyph variant is stored once regardless of color.
- **Two draw calls per frame**: One instanced draw for cell backgrounds, one for glyphs from the atlas.
- **Instance-based rendering**: `drawElementsInstanced` draws all cells in a single pass.

The glyph atlas is built lazily on demand, cached by `codepoint_bold_italic` key.

## InputHandler

`InputHandler` translates DOM keyboard and mouse events into VT escape sequences:

- Arrow keys, function keys, modifier combinations → VT sequences
- Mouse click, drag, scroll → X10/SGR mouse reports (when enabled by the application)
- Bracketed paste → `\x1b[?2004h`-wrapped data
- Focus events → `\x1b[I` / `\x1b[O` (when enabled)
- Application cursor keys mode (DECCKM) and application keypad mode (DECKPAM)

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) maintains a parallel off-screen DOM tree mirroring the terminal content for screen readers. Updates are throttled to 10 Hz. See [[Accessibility]] for full details.

## SharedWebGLContext

`SharedWebGLContext` wraps a single `WebGL2RenderingContext` shared across multiple terminal panes. Chrome limits pages to 16 concurrent WebGL contexts; sharing one context bypasses this limit by using `gl.scissor()` and `gl.viewport()` to partition the canvas between panes.

## Addons

The addons system follows an `ITerminalAddon` interface:

```ts
interface ITerminalAddon {
  activate(terminal: WebTerminal): void;
  dispose(): void;
}
```

Load addons via `terminal.loadAddon()`:

```ts
import { SearchAddon, WebLinksAddon, FitAddon } from '`@react-term/web`';

const search = new SearchAddon();
const links = new WebLinksAddon();
const fit = new FitAddon();

terminal.loadAddon(search);
terminal.loadAddon(links);
terminal.loadAddon(fit);
```

### SearchAddon

[`SearchAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/search.ts) provides regex text search across all visible rows.

```ts
search.findNext('error', { caseSensitive: false, regex: true, wholeWord: false });
search.findPrevious('error');
search.clearHighlights();
```

`findNext` and `findPrevious` return `SearchMatch | null`. Matches are highlighted via the renderer's `setHighlights()` API.

### WebLinksAddon

[`WebLinksAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/web-links.ts) auto-detects `(redacted) and `https://` URLs in terminal output and makes them clickable. URLs are highlighted on hover and open in a new tab on click. Trailing punctuation (`.`, `,`, `)`, etc.) is trimmed from detected URLs.

### FitAddon

[`FitAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/fit.ts) resizes the terminal to fill its container element.

```ts
fit.fit();

const dims = fit.proposeDimensions();
// => { cols: 132, rows: 43 } | null
```

`fit()` calls `terminal.resize()` only when the calculated dimensions differ from the current size.
