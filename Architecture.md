react-term uses a three-layer off-main-thread architecture. The main thread handles only React coordination and DOM events. VT parsing and rendering each run in dedicated Web Workers when the browser supports SharedArrayBuffer and OffscreenCanvas.

## Data Flow

The diagram below shows how data moves from a PTY or WebSocket into pixels on screen:

```mermaid
flowchart LR
  subgraph Source
    P[PTY / WebSocket]
  end
  subgraph ParserWorker["Parser Worker"]
    VT[VTParser\nState Machine]
  end
  subgraph SAB["SharedArrayBuffer"]
    CG[CellGrid\nUint32Array]
    D["DirtyRows\nInt32Array"]
  end
  subgraph RenderWorker["Render Worker (OffscreenCanvas)"]
    WGL[WebGL2\nGlyph Atlas]
  end
  subgraph MainThread["Main Thread"]
    RT[React / DOM Events]
    C2D[Canvas 2D\nfallback]
  end

  P -->|bytes| VT
  VT -->|writes cells| CG
  VT -->|Atomics.store| D
  CG --> WGL
  D -->|dirty signal| WGL
  RT -->|resize / theme| VT
  RT -->|fallback| C2D
```

## Rendering Strategies

The strategy is selected at construction time based on feature detection:

| Strategy | Condition | Parser thread | Render thread |
|----------|-----------|--------------|---------------|
| **Full Worker** | SAB + OffscreenCanvas available | Worker | Worker |
| **Parser Worker** | SAB available, no OffscreenCanvas | Worker | Main thread (WebGL2) |
| **Main Thread** | Neither available | Main thread | Main thread (Canvas 2D) |

The selection logic lives in [`packages/web/src/web-terminal.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts).

## SharedArrayBuffer Cell Grid

The [`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is backed by a single contiguous `SharedArrayBuffer` whose layout is:

| Segment | Type | Size |
|---------|------|------|
| Cell data | `Uint32Array` | `cols × rows × 2 × 4` bytes |
| Dirty rows | `Int32Array` | `rows × 4` bytes |
| RGB colors | `Uint32Array` | `512 × 4` bytes |
| Cursor data | `Int32Array` | `4 × 4` bytes |
| Row offset | `Int32Array` | `1 × 4` bytes |

Each cell is packed into two `Uint32` words:
- **Word 0** — `[0-20]` codepoint, `[21]` fg-is-rgb, `[22]` bg-is-rgb, `[23-30]` fg-index
- **Word 1** — `[0-7]` bg-index, `[8]` bold, `[9]` italic, `[10]` underline, `[11]` strikethrough, `[14]` inverse, `[15]` wide

Scrolling rotates a circular buffer offset (`rowOffsetData[0]`) rather than copying cell data, making full-screen scroll O(1).

## Worker Lifecycle

`WorkerBridge` manages the parser worker:
1. `start(cols, rows, scrollback)` — spawns the worker, sends the SAB if available
2. `write(data)` — transfers raw bytes to the worker as `Transferable ArrayBuffer`
3. Flow control pauses writes at **500 KB** pending and resumes below **100 KB**
4. `resize(cols, rows)` — resets flow control and notifies the worker
5. `dispose()` — terminates the worker

`RenderBridge` manages the render worker:
1. `start(sharedBuffer, cols, rows)` — transfers `OffscreenCanvas` ownership to the worker
2. Relays cursor, selection, theme, and font updates via `postMessage`
3. `dispose()` — terminates the worker

See [[Core-Package]], [[Web-Package]], and [[Rendering]] for detailed documentation of each layer.
