react-term is designed around an off-main-thread architecture: the VT parser runs in a Web Worker and the renderer can optionally run in a second worker via OffscreenCanvas. The main thread handles only DOM events (keyboard, mouse, resize).

## Rendering Strategies

The library auto-detects the best strategy based on browser capabilities:

| Strategy | Requirements | Description |
|---|---|---|
| **Full Worker** | SAB + OffscreenCanvas | Parser worker + dedicated render worker; zero main-thread work per frame |
| **Parser Worker** | SAB only | Parser in worker, WebGL2 renderer on main thread |
| **Main Thread** | None | Canvas 2D fallback; works in all environments |

```mermaid
flowchart TD
    A[WebTerminal.create] --> B{SharedArrayBuffer\navailable?}
    B -- No --> C[Canvas2D on Main Thread]
    B -- Yes --> D{OffscreenCanvas\navailable AND\nrenderMode ≠ 'main'?}
    D -- Yes --> E[Full Worker\nRenderBridge + WorkerBridge]
    D -- No --> F[Parser Worker\nWorkerBridge + WebGL2 main thread]
```

## Data Flow

```mermaid
flowchart LR
    PTY[PTY / WebSocket] -->|write bytes| PW[Parser Worker\nVTParser]
    PW -->|atomic writes| SAB[SharedArrayBuffer\nCellGrid]
    SAB -->|shared memory| RW[Render Worker\nWebGLRenderer]
    RW -->|drawArraysInstanced| OC[OffscreenCanvas]
    MT[Main Thread] -->|DOM events| PW
    MT -->|cursor/selection msgs| RW
```

## SharedArrayBuffer Cell Grid

The [[Core Package|Core-Package]] `CellGrid` uses a `SharedArrayBuffer` to store the entire terminal screen. Each cell is `2 × Uint32` (8 bytes):

- **Word 0** — codepoint (bits 0–20), fg-is-RGB flag (21), bg-is-RGB flag (22), fg-index (23–30), dirty flag (31)
- **Word 1** — bg-index (0–7), bold (8), italic (9), underline (10), strikethrough (11), underline-style (12–13), inverse (14), wide (15)

Dirty tracking uses a separate `Int32Array` (`dirtyRows`), updated atomically so both the parser worker and renderer can observe changes without locks.

A `rowOffsetData: Int32Array[1]` implements a circular buffer offset, enabling O(1) full-screen scroll by rotating the row index rather than copying data.

## Worker Lifecycle

```mermaid
sequenceDiagram
    participant MT as Main Thread
    participant PW as Parser Worker
    participant RW as Render Worker

    MT->>PW: init(SAB, cols, rows)
    MT->>RW: init(SAB, OffscreenCanvas)
    loop Terminal active
        MT->>PW: write(chunk)
        PW->>PW: VTParser processes bytes
        PW->>SAB: atomic cell writes + dirty flags
        PW-->>MT: flush(dirtyRows, cursorData)
        MT->>RW: update(cursor, selection)
        RW->>SAB: read dirty rows
        RW->>RW: WebGL draw calls
    end
    MT->>PW: dispose()
    MT->>RW: dispose()
```

## Flow Control

`WorkerBridge` applies backpressure between the network and the parser worker:

- **HIGH_WATERMARK** = 500 KB — suspend reading from the source
- **LOW_WATERMARK** = 100 KB — resume reading

This prevents the parser queue from growing unbounded during large data bursts.

## Package Responsibilities

| Package | Responsibility |
|---|---|
| [[Core Package|Core-Package]] | CellGrid, Buffer, BufferSet, VTParser — no DOM dependency |
| [[Web Package|Web-Package]] | Renderers, workers, addons, input, accessibility |
| [[React Package|React-Package]] | React component wrappers, multi-pane layout |
| [[Native Package|Native-Package]] | React Native, Skia renderer, gesture/keyboard handlers |
