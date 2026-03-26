react-term separates VT parsing and rendering from the main thread, using SharedArrayBuffer for zero-copy data sharing between workers.

## Overview

The following diagram shows the flow from PTY/WebSocket input through the off-main-thread pipeline to the rendered canvas element.

```mermaid
flowchart LR
  subgraph Input
    A[PTY / WebSocket]
  end
  subgraph Workers
    B["Parser Worker\nVT state machine\nWrites to SAB\nDirty row bits"]
    C["Render Worker\nOffscreenCanvas\nWebGL2 glyph atlas\n2 draw calls/frame"]
  end
  D["SharedArrayBuffer\nCell Grid"]
  subgraph Main
    E["Main Thread\nDOM events only\nReact coordination"]
    F["canvas element"]
  end
  A -->|ArrayBuffer chunks| B
  B --> D
  D --> C
  C --> F
  E -->|keyboard / mouse| B
  E -->|config changes| E
```

## Rendering Strategies

react-term auto-detects the best strategy based on browser capabilities:

| Strategy | Requirements | Description |
|----------|-------------|-------------|
| **Full Worker** | SAB + OffscreenCanvas | Parser and renderer each run in a separate worker; main thread handles only events |
| **Parser Worker** | SAB only | Parser in worker, WebGL2 renderer on main thread |
| **Main Thread** | None | Canvas 2D fallback; works in all environments |

## SharedArrayBuffer Cell Grid

The [[Core-Package]] `CellGrid` underpins the zero-copy architecture. Cells are packed as two `Uint32` values: character codepoint + attributes in the first word, RGB colors in the second. The parser worker writes cells directly into the SAB; the render worker reads them without any cross-thread copying.

Dirty row tracking uses an `Int32Array` segment of the same SAB, with `Atomics` for lock-free signaling. `Int32Array` is required because the Web Atomics API only supports ≥32-bit integer typed arrays.

## Worker Lifecycle

1. `WebTerminal` instantiates and owns `WorkerBridge` and `RenderBridge`.
2. `WorkerBridge` spawns the parser worker, transfers the SAB, and manages flow control with HIGH=500 KB / LOW=100 KB watermarks to prevent unbounded memory growth.
3. `RenderBridge` spawns the render worker (when `OffscreenCanvas` is available) and transfers the canvas via `transferControlToOffscreen()`.
4. On `dispose()`, both workers are terminated and all SAB references are released.

See [[Core-Package]] for `CellGrid`, `Buffer`, and `VTParser` internals, and [[Web-Package]] for the worker bridges and rendering layer.
