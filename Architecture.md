react-term uses an off-main-thread architecture to keep the browser UI responsive during high-throughput terminal output. The VT parser and (optionally) the renderer each run in dedicated Web Workers, communicating through a SharedArrayBuffer-backed cell grid.

The diagram below shows the full data flow:

```mermaid
flowchart LR
  PTY["PTY / WebSocket"]
  subgraph Workers
    PW["Parser Worker\n(VTParser)"]
    RW["Render Worker\n(WebGL2 / OffscreenCanvas)"]
  end
  SAB["SharedArrayBuffer\nCellGrid + dirty rows"]
  subgraph MainThread["Main Thread"]
    MT["React / DOM events"]
  end
  Canvas["(canvas)"]
  PTY -->|"Uint8Array (transferred)"| PW
  PW -->|"writes cells + dirty bits"| SAB
  PW -->|"FlushMessage (cursor)"| MT
  SAB -->|"reads dirty rows"| RW
  RW --> Canvas
  MT -->|"input events"| PTY
```

## Rendering Strategies

react-term auto-selects the best rendering strategy based on browser capabilities:

| Strategy | Requirements | Parser | Renderer |
|----------|-------------|--------|----------|
| **Full Worker** | SAB + OffscreenCanvas | Web Worker | Web Worker (WebGL2) |
| **Parser Worker** | SAB only | Web Worker | Main thread (WebGL2 or Canvas 2D) |
| **Main Thread** | None (universal fallback) | Main thread | Main thread (Canvas 2D) |

Software renderers (SwiftShader, llvmpipe) are detected at runtime and bypass WebGL2 in favor of Canvas 2D, which is faster on software rasterizers.

## SharedArrayBuffer Cell Grid

The [`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) in `@next_term/core` is backed by a `SharedArrayBuffer`. Each terminal cell occupies 2 × `Uint32`: one word for attributes and color index, one for the Unicode codepoint. A separate `Int32Array` tracks dirty rows so the renderer repaints only changed content.

When SAB is unavailable (no cross-origin isolation), the parser worker transfers a plain `ArrayBuffer` and a dirty-row bitmap back to the main thread on each flush. Only the changed rows are copied into the local grid.

## Worker Lifecycle

### Parser Worker

Managed by [`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts):

1. `start(cols, rows, scrollback)` — spawns the worker; sends an `init` message with the SAB reference if available
2. `write(data)` — transfers `Uint8Array` bytes to the worker; flow control pauses when pending bytes exceed the 2 MB high-watermark and resumes below 512 KB
3. `resize(cols, rows, scrollback)` — resets flow control and notifies the worker
4. `dispose()` — terminates the worker and drains the write queue

### Render Worker

Managed by [`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts):

1. `start(sharedBuffer, cols, rows)` — transfers the canvas to `OffscreenCanvas` and starts the render loop in the worker
2. `updateCursor` / `updateSelection` / `setTheme` / `setFont` — relay display state changes to the worker
3. `resize(cols, rows, sharedBuffer)` — sends the new SAB reference after a grid resize
4. `dispose()` — terminates the worker

## Multi-Pane Rendering

For multi-pane layouts, [`SharedWebGLContext`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/shared-context.ts) routes all pane rendering through a single WebGL2 context. All panes' instance data is packed into combined vertex buffers with per-instance viewport offsets, then uploaded and drawn in a single call per pass — GL state changes are O(1) regardless of pane count. Double-buffered VBOs prevent GPU pipeline stalls between frames.

See [[Web-Package]] for API details and [[React-Package]] for the `TerminalPane` React component.
