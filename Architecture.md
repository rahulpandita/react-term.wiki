react-term runs VT parsing and WebGL2 rendering entirely off the main thread, leaving the main thread free for DOM event handling and React coordination.

## Off-Main-Thread Design

The following diagram shows how data flows from a PTY or WebSocket through the system:

```mermaid
flowchart LR
  PTY["PTY / WebSocket"] --> WT["WebTerminal\n(main thread)"]
  WT -->|"write(bytes)"| WB["WorkerBridge"]
  WB -->|"postMessage\n(init: sharedBuffer +\nsharedAltBuffer)"| PW["Parser Worker"]
  PW -->|"Writes cells\ndirectly to SAB"| SAB["SharedArrayBuffer\nCellGrid"]
  SAB -->|"dirtyRows read by"| RW["Render Worker\n(OffscreenCanvas)"]
  RW --> Canvas["(canvas)\nelement"]
  WT -->|"DOM events"| IH["InputHandler"]
  IH -->|"onData callback"| PTY
```

## Three Rendering Strategies

`WebTerminal` detects browser capabilities at construction time and selects a strategy:

| Strategy | Condition | Parser location | Renderer location |
|----------|-----------|----------------|-------------------|
| **Full Worker** | `SAB_AVAILABLE && OffscreenCanvas available` | Parser Worker | Render Worker (OffscreenCanvas) |
| **Parser Worker** | `SAB_AVAILABLE` | Parser Worker | Main thread (WebGL2) |
| **Main Thread** | Fallback | Main thread | Main thread (Canvas 2D) |

## SharedArrayBuffer Cell Grid

The [`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) class is the central shared data structure. It allocates a single `SharedArrayBuffer` (or plain `ArrayBuffer` when SAB is unavailable) containing:

| Region | Type | Purpose |
|--------|------|---------|
| Cell data | `Uint32Array` | 2 × `uint32` per cell (codepoint + attributes) |
| Dirty rows | `Int32Array` | One flag per row; updated with `Atomics.store` |
| RGB colors | `Uint32Array` | 512 entries for truecolor palette |
| Cursor data | `Int32Array` | 4 values: row, col, visible, style |
| Row offset | `Int32Array` | Circular buffer rotation offset |

When the parser worker receives its `init` message it calls `new CellGrid(cols, rows, existingBuffer)`, creating views over the **same** `SharedArrayBuffer` that the main-thread renderer reads. Both the normal buffer and the alternate screen buffer have their own `SharedArrayBuffer`, and both are sent in every `init` and `resize` message via the `WorkerBridge.getSharedBuffers()` helper:

```ts
// WorkerBridge — packages/web/src/worker-bridge.ts
private getSharedBuffers() {
  if (SAB_AVAILABLE && this.grid.isShared) {
    return {
      sharedBuffer: this.grid.getBuffer() as SharedArrayBuffer,
      sharedAltBuffer: this.altGrid.getBuffer() as SharedArrayBuffer,
    };
  }
  return {};
}
```

The parser worker uses both SABs when constructing its `BufferSet`, ensuring the alternate screen buffer (used by fullscreen apps like `vim`, `top`, and `htop`) is also shared correctly.

## Dirty Row Signaling

The parser writes `Atomics.store(dirtyRows, row, 1)` after each cell update. The render worker reads `Atomics.load(dirtyRows, row)` on every animation frame and clears flags after rendering. This lock-free signaling avoids any need for message passing between the parser and render workers once the SAB is established.

`SharedWebGLContext` uses the same mechanism for multi-pane rendering: it scans all registered terminals for dirty rows before issuing any GL calls. If no terminal has dirty rows the entire render pipeline is skipped and the previous frame is retained via `preserveDrawingBuffer: true`.

## Circular Row Buffer

`CellGrid` implements a circular buffer using a single `rowOffsetData[0]` integer. Full-screen scroll (`scrollUp` / `scrollDown`) increments or decrements this offset instead of copying cell data, making full-screen scroll O(1). The render worker maps logical row indices to physical positions using `physicalRow(r) = (r + offset) % rows`.

## Worker Lifecycle

```mermaid
sequenceDiagram
  participant MT as Main Thread
  participant WB as WorkerBridge
  participant PW as Parser Worker

  MT->>WB: new WorkerBridge(grid, altGrid, cursor, onFlush)
  MT->>WB: start(cols, rows, scrollback)
  WB->>PW: postMessage({type:'init', sharedBuffer, sharedAltBuffer})
  loop Terminal data
    MT->>WB: write(bytes)
    WB->>PW: postMessage({type:'write', data}, [data])
    PW-->>WB: postMessage({type:'flush', cursor, bytesProcessed})
    WB-->>MT: onFlush(isAlternate)
  end
  MT->>WB: resize(cols, rows, scrollback)
  WB->>PW: postMessage({type:'resize', sharedBuffer, sharedAltBuffer})
  MT->>WB: dispose()
  WB->>PW: postMessage({type:'dispose'})
  WB->>PW: terminate()
```

## Flow Control

`WorkerBridge` implements a simple watermark scheme to prevent unbounded memory growth when the PTY produces data faster than the worker can parse it:

- **HIGH_WATERMARK** = 2 MB — pause sending new writes when pending bytes exceed this
- **LOW_WATERMARK** = 512 KB — resume sending when pending bytes drop below this

Writes are queued in `writeQueue` while paused and drained when a `flush` message brings `pendingBytes` below the low watermark.

## Source References

- [`packages/core/src/cell-grid.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) — CellGrid and SAB layout
- [`packages/web/src/web-terminal.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) — WebTerminal orchestrator
- [`packages/web/src/worker-bridge.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) — WorkerBridge
- [`packages/web/src/parser-worker.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/parser-worker.ts) — Parser Web Worker
