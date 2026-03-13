A modern terminal emulator for React and React Native, built with Web Workers, SharedArrayBuffer, and WebGL2.

## Overview

react-term is a high-performance terminal emulator designed for web and native environments. The VT parser runs off the main thread in a Web Worker, leaving the main thread free for DOM event handling and React coordination. Rendering targets WebGL2 for GPU-accelerated output, with automatic fallback to Canvas 2D when required.

## Key Features

| Feature | Description |
|---------|-------------|
| **Off-main-thread architecture** | VT parser runs in a Web Worker; rendering optionally via OffscreenCanvas |
| **WebGL2 renderer** | Instanced rendering, alpha-only glyph atlas, 2 draw calls per frame |
| **SharedArrayBuffer** | Zero-copy cell grid shared between parser and renderer workers |
| **Canvas 2D fallback** | Automatic degradation when WebGL2/SAB is unavailable |
| **React Native support** | Touch-first input, Skia renderer, TurboModule-ready |
| **Multi-pane** | Single shared WebGL context (bypasses Chrome's 16-context limit) |
| **Accessibility** | Parallel DOM with ARIA attributes, screen reader support |
| **Addons** | Search (regex), web links, auto-fit |
| **Full VT100/ANSI** | SGR colors (16/256/RGB), cursor control, scroll regions, alternate buffer |

## Quick Start

Install the packages:

```bash
npm install `@react-term/react` `@react-term/web`
```

Use the `Terminal` component in your React app:

```tsx
import { useRef } from 'react';
import { Terminal } from '`@react-term/react`';
import type { TerminalHandle } from '`@react-term/react`';

function App() {
  const termRef = useRef(TerminalHandle)(null);

  return (
    (Terminal
      ref={termRef}
      autoFit
      fontSize={14}
      fontFamily="monospace"
      onData={(data) =) websocket.send(data)}
    />
  );
}
```

Write data to the terminal using the imperative handle:

```tsx
termRef.current?.write('\x1b[32mHello, world!\x1b[0m\r\n');
```

## Packages

| Package | Description | Source | Tests | Total |
|---------|------------|-------:|------:|------:|
| [`@react-term/core`](https://github.com/rahulpandita/react-term/tree/main/packages/core) | Cell grid, VT parser, buffer management | 2.1K | 4.9K | 7.1K |
| [`@react-term/web`](https://github.com/rahulpandita/react-term/tree/main/packages/web) | Canvas 2D, WebGL2, workers, addons | 6.7K | 2.4K | 9.1K |
| [`@react-term/react`](https://github.com/rahulpandita/react-term/tree/main/packages/react) | React component, multi-pane layout | 445 | — | 445 |
| [`@react-term/native`](https://github.com/rahulpandita/react-term/tree/main/packages/native) | React Native, gesture/keyboard, Skia | 979 | 872 | 1.9K |

## Rendering Strategies

react-term auto-detects the best rendering strategy at startup:

1. **Full Worker** — Parser + OffscreenCanvas render worker (requires SAB + OffscreenCanvas)
2. **Parser Worker** — Parser in worker, WebGL2 on main thread (requires SAB)
3. **Main Thread** — Canvas 2D fallback (works everywhere)

See [[Rendering]] for details on the strategy selection logic.

## Design Decisions

- **SharedArrayBuffer from day one** — zero-copy sharing between workers using Atomics for lock-free dirty signaling
- **Alpha-only glyph atlas** — color applied at render time via shader multiplication (Warp/Zed pattern)
- **Table-driven VT parser** — Paul Williams state machine with pre-computed 14×256 lookup table
- **React as coordinator** — never re-renders on terminal data, only on config changes
- **`Int32Array` for dirty bits** — Atomics requires ≥32-bit typed arrays
- **Single WebGL context for multi-pane** — `gl.scissor()` + `gl.viewport()` per pane
- **Watermark flow control** — HIGH=500 KB / LOW=100 KB prevents unbounded memory growth
