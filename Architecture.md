The off-main-thread architecture keeps the browser's main thread free for DOM event handling by running the VT parser and (optionally) the WebGL renderer in Web Workers backed by a SharedArrayBuffer cell grid.

## Rendering Strategies

`WebTerminal` selects one of three strategies at initialization based on available browser APIs:

| Strategy | Condition | Parser | Renderer |
|----------|-----------|--------|----------|
| **Full Worker** | SAB + OffscreenCanvas available | Web Worker via `WorkerBridge` | OffscreenCanvas Web Worker via `RenderBridge` |
| **Parser Worker** | SAB available, no OffscreenCanvas | Web Worker via `WorkerBridge` | WebGL2 on main thread |
| **Main Thread** | No SAB | Main thread `VTParser` | Canvas 2D on main thread |

The strategy is transparent to callers — `WebTerminal` exposes the same API in all three modes and falls back gracefully if a worker fails to start.

## SharedArrayBuffer Cell Grid

The [`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) lives in a `SharedArrayBuffer`, making it accessible from both the parser worker and the render worker with zero-copy semantics.

Each cell is packed into two `Uint32` values:
- **Word 0** — Unicode codepoint (21 bits) + attribute flags (bold, italic, underline, inverse, strikethrough)
- **Word 1** — foreground/background color indices or 24-bit RGB flags

Dirty row tracking uses a separate `Uint8Array` inside the SAB. The parser marks rows dirty via `CellGrid.markDirty(row)`; the renderer reads and clears dirty flags each frame to skip unchanged rows.

## Worker Lifecycle

The following diagram shows how data flows from a PTY or WebSocket through the worker pipeline to the canvas.

```mermaid
flowchart LR
  PTY["PTY / WebSocket"] --> WT["WebTerminal\n(main thread)"]
  WT -->|"write() chunks"| WB["WorkerBridge\n(flow control)"]
  WB -->|"SAB init + data"| PW["Parser Worker\n(VTParser)"]
  PW -->|"writes cells"| SAB["SharedArrayBuffer\nCellGrid"]
  SAB -->|"dirty rows + rAF"| RW["Render Worker\n(WebGL2)"]
  RW -->|"drawElementsInstanced"| CV["OffscreenCanvas"]
  SAB -->|"dirty rows + rAF"| MT["Main Thread\n(WebGL2 / Canvas2D)"]
```

`WorkerBridge` applies back-pressure using a high-watermark (2 MB) and low-watermark (512 KB) on the write queue so the parser worker never starves the main thread.

## Web Font Loading

When a custom `fontFamily` is set, `WebTerminal` calls the private `ensureFont` method, which uses the [CSS Font Loading API]((developer.mozilla.org/redacted) (`document.fonts.load`) to load each non-generic font in the family list before the first render.

If the font finishes loading after the `GlyphAtlas` has already rasterized glyphs with the fallback font, `ensureFont` triggers `setFont`, which recreates the atlas so all glyphs are re-rasterized with the correct typeface. This eliminates persistent Flash of Unstyled Text (FOUT) in terminals that use web fonts such as Fira Code or JetBrains Mono.

Generic CSS families (`monospace`, `serif`, `sans-serif`, `system-ui`, etc.) are skipped — they are always available and do not require loading.

## Source References

- [`packages/core/src/cell-grid.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) — SharedArrayBuffer cell grid, dirty-row tracking
- [`packages/web/src/web-terminal.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) — main orchestrator, strategy selection, `ensureFont`
- [`packages/web/src/worker-bridge.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) — parser worker lifecycle, flow control
- [`packages/web/src/render-bridge.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) — OffscreenCanvas render worker manager
- [`packages/web/src/render-worker.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-worker.ts) — dedicated render worker (WebGL2 rAF loop)
