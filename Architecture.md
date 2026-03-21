react-term uses an off-main-thread architecture where VT parsing and optionally rendering run in Web Workers, leaving the main thread free for DOM event handling and React coordination.

## Worker Architecture

The following diagram shows how data flows from the PTY through the system to the screen:

```mermaid
flowchart LR
  PTY["PTY / WebSocket"] --> PW["Parser Worker\n(VTParser)"]
  PW -->|"writes cells"| SAB["SharedArrayBuffer\n(CellGrid)"]
  PW -->|"sets dirty bits"| SAB
  SAB -->|"reads cells + dirty rows"| RW["Render Worker\n(WebGL2)"]
  RW --> Canvas["canvas element"]
  MT["Main Thread\n(React + DOM events)"] -->|"keyboard/mouse"| PW
  MT -->|"manages lifecycle"| PW
  MT -->|"manages lifecycle"| RW
```

## Rendering Strategies

react-term auto-detects the best rendering strategy at initialization:

| Strategy | Requirements | Description |
|----------|-------------|-------------|
| **Full Worker** | SAB + OffscreenCanvas | Parser and renderer both run in workers; main thread is free |
| **Parser Worker** | SAB only | Parser runs in a worker; WebGL2 renders on the main thread |
| **Main Thread** | None | Canvas 2D fallback on the main thread; works everywhere |

The selection logic lives in [`packages/web/src/web-terminal.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts). See [[Rendering]] for the full decision tree.

## SharedArrayBuffer Cell Grid

The [`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is the shared memory backbone. It uses a `SharedArrayBuffer` when cross-origin isolated, or a plain `ArrayBuffer` as fallback. The layout stores 2 × `Uint32` per cell:

- **Word 0**: Unicode codepoint (bits 0–20), fg-is-RGB flag (21), bg-is-RGB flag (22), fg color index (23–30)
- **Word 1**: bg color index (0–7), attribute flags (bold, italic, underline, inverse, wide — bits 8–15)

Dirty rows use an `Int32Array` with `Atomics.store` and `Atomics.load` for lock-free signaling between workers.

## Worker Lifecycle

```mermaid
sequenceDiagram
  participant MT as Main Thread
  participant PW as Parser Worker
  participant RW as Render Worker
  MT->>PW: init(cols, rows, scrollback, SAB?)
  MT->>RW: init(OffscreenCanvas, SAB?)
  MT->>PW: write(data)
  PW->>PW: VT parse, update SAB
  PW-->>MT: flush(isAlternate)
  MT->>RW: update(cursor, selection)
  RW->>RW: WebGL2 render frame
```

The [[Web-Package|Web-Package]] section covers `WorkerBridge` and `RenderBridge` which manage these communication channels. The [[Core-Package|Core-Package]] section documents `CellGrid`, `Buffer`, and `VTParser`.
