react-term uses an off-main-thread architecture where the VT parser and optionally the renderer run in Web Workers, keeping the main thread free for DOM event handling and React coordination.

The diagram below shows the full-worker data path:

```mermaid
flowchart LR
  PTY["PTY / WebSocket"] --> WT["WebTerminal\n(Main Thread)"]
  WT -->|"ArrayBuffer / SAB"| PW["Parser Worker\n(VTParser)"]
  PW -->|"writes cells"| SAB["SharedArrayBuffer\nCellGrid"]
  SAB -->|"dirty row bits"| RW["Render Worker\n(WebGL2)"]
  RW -->|"draw calls"| CV["(canvas)\n(OffscreenCanvas)"]
  WT -->|"DOM events"| IH["InputHandler"]
  IH -->|"VT sequences"| PTY
```

## Rendering Modes

| Mode | Requirements | Parser location | Renderer location |
|------|-------------|-----------------|-------------------|
| Full Worker | SAB + OffscreenCanvas | Web Worker | Web Worker |
| Parser Worker | SAB only | Web Worker | Main thread (WebGL2) |
| Main Thread | None | Main thread | Main thread (Canvas 2D) |

## SharedArrayBuffer Cell Grid

The [`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is backed by a `SharedArrayBuffer` when cross-origin isolation is active (`crossOriginIsolated === true`). Each cell occupies 2 × `Uint32` (8 bytes):

- **Word 0** — Unicode codepoint (21 bits), column width, SGR attribute flags, foreground color type marker
- **Word 1** — foreground RGB (when 24-bit marker set) or background color
- Dirty row bits are tracked separately; only rows flagged dirty are re-rendered each frame

When SAB is unavailable, `CellGrid` falls back to a plain `ArrayBuffer` and cell data is transferred via `Transferable` objects after each parse batch.

## Parser Worker Lifecycle

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the parser worker:

1. On initialization, if SAB is available, the shared buffer pointer is transferred to the worker so writes go directly to shared memory with no copying.
2. Flow control uses a watermark scheme: writes pause when pending bytes exceed the high watermark and resume when they fall below the low watermark, preventing unbounded memory growth on fast PTY output.
3. On resize, pending flow-control state is reset since stale data is irrelevant to the new grid dimensions.

## Render Worker Lifecycle

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) transfers an `OffscreenCanvas` to a dedicated render worker on startup. The render worker reads from the `SharedArrayBuffer` cell grid and issues WebGL2 draw calls directly, without any main-thread involvement in the render path.
