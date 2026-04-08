A modern terminal emulator for React and React Native, built from the ground up with Web Workers, SharedArrayBuffer, and WebGL2.

## Features

- **Off-main-thread parsing** — VT parser runs in a Web Worker, rendering on OffscreenCanvas
- **WebGL2 renderer** — instanced rendering with an alpha-only glyph atlas, 2 draw calls per frame
- **SharedArrayBuffer** — zero-copy cell grid shared between parser and render workers
- **Canvas 2D fallback** — automatic degradation when WebGL2 or SharedArrayBuffer is unavailable
- **React Native** — touch input, Skia renderer, TurboModule-ready
- **Multi-pane** — single shared WebGL context bypasses Chrome's 16-context limit
- **Accessibility** — parallel DOM with ARIA attributes and screen reader support
- **Addons** — search (regex), web links, auto-fit
- **Full VT100/ANSI** — SGR (16/256/RGB), cursor control, scroll regions, alternate buffer
- **OSC sequences** — clipboard (52), palette (4/104), hyperlinks (8), CWD (7), dynamic colors (10/11/12), shell integration (133)
- **DCS** — device control strings, tmux passthrough
- **Kitty keyboard protocol** — disambiguate, event types, alternate keys, push/pop stack
- **Bracketed paste** — injection-safe marker stripping
- **Synchronized output** — DEC mode 2026 render gating

## Quick Start

```tsx
import { Terminal } from '`@next_term/react`';

function App() {
  const termRef = useRef(null);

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

> **Note:** Full off-main-thread mode requires cross-origin isolation headers (`COOP`/`COEP`) to enable `SharedArrayBuffer`. See [[Getting Started]] for setup instructions.

## Packages

| Package | Description | Source | Tests | Total |
|---------|-------------|-------:|------:|------:|
| [`@next_term/core`](https://github.com/rahulpandita/react-term/tree/main/packages/core) | Cell grid, VT parser, buffer management | 2.7K | 6.7K | 9.4K |
| [`@next_term/web`](https://github.com/rahulpandita/react-term/tree/main/packages/web) | Canvas 2D, WebGL2, workers, addons | 6.8K | 2.9K | 9.7K |
| [`@next_term/react`](https://github.com/rahulpandita/react-term/tree/main/packages/react) | React components, multi-pane layout | 451 | 106 | 557 |
| [`@next_term/native`](https://github.com/rahulpandita/react-term/tree/main/packages/native) | React Native, gesture/keyboard, Skia | 1.0K | 944 | 2.0K |

## Architecture

react-term auto-detects the best rendering strategy based on browser capabilities:

| Strategy | Requirements | Description |
|----------|-------------|-------------|
| **Full Worker** | SAB + OffscreenCanvas | VT parsing and WebGL2 rendering both off the main thread |
| **Parser Worker** | SAB only | VT parsing off-main-thread; WebGL2 rendering on main thread |
| **Main Thread** | Fallback | Canvas 2D parsing and rendering on main thread |

See [[Architecture]] for a detailed breakdown.

## Multi-Pane

```tsx
import { TerminalPane } from '`@next_term/react`';

(TerminalPane
  layout={{
    type: 'horizontal',
    children: [
      { type: 'single', id: 'left' },
      { type: 'vertical', children: [
        { type: 'single', id: 'top-right' },
        { type: 'single', id: 'bottom-right' },
      ]},
    ],
    sizes: [0.5, 0.5],
  }}
  onData={(paneId, data) =) connections[paneId].send(data)}
/>
```

## Design Decisions

- **SharedArrayBuffer from day one** — zero-copy sharing between workers with Atomics for lock-free dirty signaling
- **Alpha-only glyph atlas** — color applied at render time via shader multiplication
- **Table-driven VT parser** — Paul Williams state machine with pre-computed 14×256 lookup table
- **React as coordinator** — never re-renders on terminal data, only on config changes
- **Int32Array for dirty bits** — Atomics requires ≥32-bit typed arrays
- **Single WebGL context for multi-pane** — `gl.scissor()` per pane; Chrome caps at 16 contexts
