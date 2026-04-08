The [`@next_term/web`](https://github.com/rahulpandita/react-term/tree/main/packages/web) package provides the browser-side terminal engine: the `WebTerminal` orchestrator, rendering backends, input handling, accessibility, a shared WebGL context for multi-pane layouts, and a set of addons.

## WebTerminal

[`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) is the main entry point. It creates and wires together every subsystem.

### Constructor options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `cols` | `number` | `80` | Initial column count |
| `rows` | `number` | `24` | Initial row count |
| `fontSize` | `number` | `14` | Font size in CSS pixels |
| `fontFamily` | `string` | `'monospace'` | CSS font-family string |
| `fontWeight` | `number` | `400` | Normal text weight |
| `fontWeightBold` | `number` | `700` | Bold text weight |
| `theme` | `Partial(Theme)` | VS Code Dark | Color theme |
| `scrollback` | `number` | `1000` | Scrollback buffer rows |
| `useWorker` | `boolean` | `true` (when SAB available) | Run VT parser in a Web Worker |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Whether render loop runs off-screen |
| `sharedContext` | `SharedWebGLContext` | — | Shared WebGL context for multi-pane |
| `paneId` | `string` | — | Pane ID within a shared context |
| `devicePixelRatio` | `number` | `window.devicePixelRatio` | HiDPI scale factor |

### Public API

```typescript
terminal.write(data: string | Uint8Array): void
terminal.resize(cols: number, rows: number): void
terminal.setTheme(theme: Partial(Theme)): void
terminal.setFont(fontSize, fontFamily, fontWeight?, fontWeightBold?): void
terminal.loadAddon(addon: ITerminalAddon): void
terminal.focus(): void
terminal.blur(): void
terminal.getCellSize(): { width: number; height: number }
terminal.dispose(): void
```

### Web font loading

When a custom `fontFamily` is configured, `WebTerminal` automatically calls `ensureFont` on construction and again whenever `setFont` is called. `ensureFont` uses the CSS Font Loading API to load each non-generic family name in the font stack. If the font completes loading after the atlas has already rasterized glyphs, `setFont` is triggered again to recreate the atlas and re-rasterize everything with the correct typeface. Generic families (`monospace`, `serif`, `sans-serif`, `system-ui`, `ui-monospace`, etc.) are skipped.

## WorkerBridge

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the VT parser worker lifecycle.

- Initializes the worker with the shared `CellGrid` SAB and initial terminal dimensions.
- Buffers incoming `write()` calls in a queue and pauses the caller when the queue exceeds `HIGH_WATERMARK` (2 MB), resuming at `LOW_WATERMARK` (512 KB).
- Forwards `resize` messages and handles the `flush` callback that signals the parser has consumed a batch.
- Falls back gracefully if the worker fails to start or SAB is unavailable.

## RenderBridge

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) manages the OffscreenCanvas render worker.

- Detects OffscreenCanvas availability with `canUseOffscreenCanvas()`.
- Transfers the canvas to the worker on `start()` and proxies `resize`, `setTheme`, `setFont`, `updateCursor`, `updateSelection`, and `dispose` messages.
- `setFont` passes `fontSize`, `fontFamily`, `fontWeight`, and `fontWeightBold` so the worker-side `GlyphAtlas` stays in sync.

## Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) implements `IRenderer` using the 2D canvas API. It is the universal fallback when WebGL2 is unavailable and also runs on the main thread in Parser Worker mode.

- Renders only dirty rows each frame.
- Supports bold, italic, inverse, underline, and strikethrough text attributes.
- `build256Palette()` pre-computes the xterm-256 color table.

## WebGLRenderer and GlyphAtlas

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) uses instanced WebGL2 rendering with two draw calls per frame: one for background rectangles and one for foreground glyphs.

[`GlyphAtlas`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) rasterizes glyphs into an alpha-only `OffscreenCanvas` texture, keyed by codepoint, bold flag, and italic flag.

### GlyphAtlas API

| Method | Description |
|--------|-------------|
| `getGlyph(codepoint, bold, italic)` | Returns cached `GlyphInfo` or rasterizes the glyph on demand |
| `clearCache()` | Resets all rasterization state — clears the cache map, resets atlas position, and clears the canvas. Called when the underlying font changes (e.g., after a web font loads). |
| `upload(gl)` | Uploads the atlas texture to GPU if dirty |
| `dispose(gl)` | Releases the WebGL texture |

When `WebGLRenderer.setFont()` is called (e.g., after a web font loads), it disposes the old atlas and creates a new `GlyphAtlas` instance with the updated font parameters, ensuring all glyphs are re-rasterized at the correct size and typeface.

## InputHandler

[`InputHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/input-handler.ts) translates DOM keyboard, mouse, touch, and paste events into terminal escape sequences.

- Supports Kitty keyboard protocol flags 1 (CSI u), 2 (event type), 4 (alternate shifted keys + base), 8 (all keys), and 16 (associated text).
- Mouse reporting: normal, button-event, any-event, and SGR-extended modes.
- Touch: maps swipe gestures to scroll and tap to click.

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) maintains a parallel DOM tree for screen readers.

- A visually hidden `role="grid"` element mirrors terminal content with `role="row"` and `role="gridcell"` children.
- An `aria-live="polite"` region announces newly written text at up to 10 Hz (100 ms throttle).
- Updates are batched so screen readers receive coherent output rather than character-by-character noise.

## SharedWebGLContext

[`SharedWebGLContext`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/shared-context.ts) lets multiple `WebTerminal` instances share a single WebGL2 context, working around Chrome's 16-context limit in multi-pane layouts.

- All panes write instance data into a single buffer; `gl.scissor` clips each pane's draw to its viewport.
- On construction, detects software renderers (SwiftShader / llvmpipe) via `WEBGL_debug_renderer_info` and throws so callers can fall back to per-pane Canvas 2D.
- Background instance buffer uses 8 floats per instance (`SC_BG_INSTANCE_FLOATS`); glyph buffer uses 14 floats (`SC_GLYPH_INSTANCE_FLOATS`, includes pane offset).

```mermaid
sequenceDiagram
  participant App
  participant WT as WebTerminal
  participant WB as WorkerBridge
  participant PW as Parser Worker
  participant SAB as CellGrid (SAB)
  App->>WT: write(data)
  WT->>WB: enqueue chunk
  WB-->>PW: postMessage(data)
  PW->>SAB: setCell / markDirty
  SAB-->>WT: dirty rows → requestAnimationFrame
  WT->>WT: render dirty rows
```

## Addons

Addons extend `WebTerminal` without modifying its core. Load them with `terminal.loadAddon(addon)`.

### SearchAddon

[`SearchAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/search.ts) performs text search across the visible grid.

```typescript
import { SearchAddon } from '`@next_term/web`';

const search = new SearchAddon();
terminal.loadAddon(search);

// Find all matches
const matches = search.findAll('error', { caseSensitive: false, regex: false });
// matches: Array<{ row, startCol, endCol }>

// Highlight matches in the renderer
terminal.setHighlights(matches, currentIndex);
```

`SearchOptions`: `caseSensitive` (default `false`), `wholeWord` (default `false`), `regex` (default `false`).

### WebLinksAddon

[`WebLinksAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/web-links.ts) auto-detects `(redacted) and `https://` URLs in terminal output and makes them clickable.

```typescript
import { WebLinksAddon } from '`@next_term/web`';

const links = new WebLinksAddon();
terminal.loadAddon(links);
// URLs in output are now clickable; matches expose { row, startCol, endCol, url }
```

### FitAddon

[`FitAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/fit.ts) resizes the terminal to fill its container element.

```typescript
import { FitAddon } from '`@next_term/web`';

const fit = new FitAddon();
terminal.loadAddon(fit);

// Resize to container on mount and window resize
fit.fit();
window.addEventListener('resize', () => fit.fit());

// Or just calculate the dimensions without resizing
const dims = fit.proposeDimensions(); // { cols, rows } | null
```
