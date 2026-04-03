The `@next_term/web` package provides the browser-side terminal engine: WebSocket/PTY integration, off-main-thread parsing, WebGL2 and Canvas 2D rendering, keyboard/mouse/touch input, accessibility, and an addon system.

Source: [`packages/web/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/web/src)

## WebTerminal

[`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) is the top-level orchestrator. It manages the parser worker, render pipeline, input handler, and addon lifecycle.

```typescript
import { WebTerminal } from '`@next_term/web`';

const term = new WebTerminal({
  cols: 80,
  rows: 24,
  fontSize: 14,
  fontFamily: "'Menlo', monospace",
  renderer: 'auto',    // 'webgl' | 'canvas2d' | 'auto'
  renderMode: 'auto',  // 'offscreen' | 'main' | 'auto'
  useWorker: true,
  onData: (data) => socket.send(data),
  onResize: ({ cols, rows }) => pty.resize(cols, rows),
  onTitleChange: (title) => { document.title = title; },
});
term.open(containerElement);
```

### WebTerminalOptions

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `cols` | `number` | `80` | Initial column count |
| `rows` | `number` | `24` | Initial row count |
| `fontSize` | `number` | `14` | Font size in pixels |
| `fontFamily` | `string` | Menlo/DejaVu/Consolas | CSS font-family |
| `theme` | `Partial(Theme)` | Default dark | Color scheme |
| `scrollback` | `number` | `1000` | Scrollback buffer rows |
| `devicePixelRatio` | `number` | `window.devicePixelRatio` | Canvas DPR override |
| `useWorker` | `boolean` | `true` when SAB available | Run VT parser in a Web Worker |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Where rendering runs |
| `onData` | `(data: Uint8Array) => void` | — | PTY/socket write callback |
| `onResize` | `(size) => void` | — | Terminal resize callback |
| `onTitleChange` | `(title: string) => void` | — | OSC 2 title change callback |

### Public API

```typescript
term.write(data: Uint8Array | string): void
term.resize(cols: number, rows: number): void
term.focus(): void
term.blur(): void
term.loadAddon(addon: ITerminalAddon): void
term.dispose(): void
```

## WorkerBridge

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the VT parser Web Worker lifecycle, including startup, message passing, flow control, and SAB vs. Transferable fallback.

- **Flow control**: High/low watermark back-pressure prevents the main thread from overwhelming the parser worker with large bursts of data.
- **SAB path**: When `SharedArrayBuffer` is available, the cell grid is shared directly — no copy on flush.
- **Transferable fallback**: Without SAB, cell data is copied via `postMessage` with `Transferable` buffers.

The following diagram shows the data flow from PTY data to rendered pixels:

```mermaid
sequenceDiagram
  participant App
  participant WebTerminal
  participant WorkerBridge
  participant ParserWorker
  participant SAB as SharedArrayBuffer
  participant RenderBridge
  participant Canvas

  App->>WebTerminal: write(data)
  WebTerminal->>WorkerBridge: enqueue(data)
  WorkerBridge->>ParserWorker: postMessage(chunk)
  ParserWorker->>SAB: write cells + dirty rows
  ParserWorker->>WorkerBridge: flush message
  WorkerBridge->>WebTerminal: onFlush()
  WebTerminal->>RenderBridge: requestFrame()
  RenderBridge->>Canvas: drawFrame (WebGL2 / Canvas2D)
```

## RenderBridge

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) transfers an `OffscreenCanvas` to a dedicated render worker, keeping all GPU work off the main thread.

- Detects `OffscreenCanvas` support at runtime (`canUseOffscreenCanvas()`). Falls back to main-thread rendering if unavailable.
- Communicates via structured-clone messages: `resize`, `theme`, `frame`, `dispose`.
- The render worker reads dirty rows from the SAB and issues GPU draw calls without any main-thread involvement.

## Renderers

### WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) delivers hardware-accelerated rendering with a minimal draw call budget:

- **GlyphAtlas**: An alpha-only texture atlas that caches rendered glyphs keyed by `(codepoint, bold, italic)`. Misses trigger a Canvas 2D draw into the atlas texture.
- **Instanced rendering**: Background colors and glyphs are each drawn in a single `drawArraysInstanced` call — **2 draw calls per frame** regardless of terminal size.
- **Instance layout**:
  - Background instances: 6 floats — `(x, y, w, h, r, g, b)` packed with alpha-premultiplied color
  - Glyph instances: 12 floats — position, atlas UV, foreground color, bold/italic flags

### Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback using the 2D canvas API. It redraws only dirty rows on each frame, trading GPU efficiency for broad compatibility.

### SharedWebGLContext

[`SharedWebGLContext`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/shared-context.ts) allows multiple `WebGLRenderer` instances (e.g., in a multi-pane layout) to share a single `WebGL2RenderingContext`. This bypasses the browser limit of ~16 simultaneous WebGL contexts per page.

## InputHandler

[`InputHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/input-handler.ts) captures keyboard, mouse, and touch input and converts events into VT sequences for the PTY.

### Keyboard encoding

By default, `InputHandler` uses legacy VT encoding. When the connected application enables the **Kitty keyboard protocol** (via `CSI = flags ; mode u`), `InputHandler` switches to enhanced CSI u sequences controlled by `setKittyFlags(flags)`.

#### Kitty protocol flags

| Flag | Value | Behavior |
|------|-------|----------|
| Disambiguate | `1` | All ambiguous keys use `CSI codepoint ; modifier u` instead of legacy bytes |
| Report event types | `2` | Appends `:eventType` to the modifier parameter (1=press, 2=repeat, 3=release) |
| Report alternate keys | `4` | Appends `:shifted[:base]` sub-parameters to the key codepoint |
| Report all keys as escape codes | `8` | Unmodified printable characters and Enter/Tab/Backspace also use CSI u encoding |
| Report associated text | `16` | Appends a third `;codepoint` parameter group with the associated text character(s) |

#### CSI u sequence format

With all flags active, the full sequence format is:

```
CSI unicode-key-code[:shifted[:base]] ; modifier[:event-type] ; text-codepoints u
```

#### Flag 16 — Report associated text

Flag 16 requires flag 1 (disambiguate) to be active. When both are set, every CSI u sequence that produces text includes a third parameter group containing the Unicode codepoint(s) of the associated text:

| Key (flags 1+8+16) | Sequence |
|--------------------|----------|
| `a` | `\x1b[97;1;97u` |
| Ctrl+a | `\x1b[97;5;97u` |
| Shift+a | `\x1b[65;2;65u` |
| Enter | `\x1b[13;1;13u` |
| Tab | `\x1b[9;1;9u` |
| Backspace | `\x1b[127;1;127u` |
| Shift+Tab (flags 1+16) | `\x1b[9;2;9u` |

Non-text keys (arrow keys, F-keys, Escape) do not gain a text parameter. Flag 16 without flag 1 has no effect — legacy encoding is preserved.

Combining with other flags works as expected:

```
'a' (flags 1+2+8+16, press)  → \x1b[97;1:1;97u
'a' (flags 1+4+8+16)         → \x1b[97:65;1;97u
```

#### Key sequence examples by mode

```
# Legacy (no kitty flags)
a          → a
Ctrl+a     → \x01
Escape     → \x1b (ambiguous)

# Flag 1 only (disambiguate)
Escape     → \x1b[27u
Ctrl+a     → \x1b[97;5u

# Flags 1+2 (disambiguate + event types)
Ctrl+a press   → \x1b[97;5:1u
Ctrl+a repeat  → \x1b[97;5:2u
Ctrl+a release → \x1b[97;5:3u

# Flags 1+8 (disambiguate + all keys)
a (unmodified) → \x1b[97;1u
Enter          → \x1b[13;1u
```

### Mouse encoding

`InputHandler` supports all standard mouse encoding modes activated by the VT parser:

- **X10** (`9h`): button-press only, limited to 223 columns
- **Normal** (`1000h`): press and release
- **Button-event** (`1002h`): press, release, and drag
- **Any-event** (`1003h`): all motion events
- **SGR** (`1006h`): extended coordinate encoding (no 223-column limit)

### Touch and gesture input

Touch gestures are delegated to the [`GestureHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/gesture-handler.ts) from `@next_term/core`:

- **Tap**: focus the terminal
- **Pan/swipe**: scroll the viewport
- **Long-press**: begin selection
- **Pinch**: adjust font size via `onFontSizeChange`

A hidden `(textarea)` captures keyboard input on mobile browsers (iOS Safari, Android Chrome), where a plain `div` with `tabindex` does not trigger the virtual keyboard.

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) maintains a parallel DOM that mirrors the terminal output for screen readers.

- Creates an off-screen container (positioned, opacity 0, `clip-path: inset(50%)`) so it is invisible to sighted users but accessible to assistive technology.
- The container has `role="grid"` and `aria-label="Terminal output"` with one `role="row"` element per terminal row.
- Updates are **throttled to 10 Hz** (100 ms interval) to avoid excessive CPU usage from high-throughput output.
- `extractRowText(grid, row)` strips trailing whitespace for cleaner screen reader output.

## Addons

Addons implement `ITerminalAddon` and are loaded via `WebTerminal.loadAddon(addon)`. Each addon receives a reference to the `WebTerminal` on `activate()` and must clean up on `dispose()`.

### SearchAddon

```typescript
import { SearchAddon } from '`@next_term/web`/addons/search';

const search = new SearchAddon();
term.loadAddon(search);

const matches = search.findAll('error', { caseSensitive: false, regex: false });
// matches: Array<{ row, startCol, endCol }>

search.highlight(matches);    // render highlight overlays
search.clearHighlights();     // remove overlays
```

`SearchOptions`: `caseSensitive`, `wholeWord`, `regex`.

### WebLinksAddon

```typescript
import { WebLinksAddon } from '`@next_term/web`/addons/web-links';

const links = new WebLinksAddon();
term.loadAddon(links);
// Ctrl+click (or click on configured modifier) opens matched URLs
```

Detects `(redacted) and `https://` URLs via regex. Matched links are exposed as `LinkMatch` objects (`{ row, startCol, endCol, url }`) and rendered as hover-clickable overlays on the terminal canvas.

### FitAddon

```typescript
import { FitAddon } from '`@next_term/web`/addons/fit';

const fit = new FitAddon();
term.loadAddon(fit);

// Propose cols/rows to fill the container:
const dims = fit.proposeDimensions(); // { cols, rows } | null
if (dims) term.resize(dims.cols, dims.rows);

// Or auto-fit immediately:
fit.fit();

// Re-fit on container resize:
const observer = new ResizeObserver(() => fit.fit());
observer.observe(containerElement);
```
