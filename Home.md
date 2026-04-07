react-term is a modern terminal emulator for React and React Native, built with Web Workers, SharedArrayBuffer, and WebGL2. It provides an off-main-thread architecture that keeps the UI thread free for DOM events while VT parsing and rendering happen in dedicated workers.

## Features

- **Off-main-thread parsing** — VT parser runs in a Web Worker, writing results into a SharedArrayBuffer cell grid
- **WebGL2 renderer** — instanced rendering with an alpha-only glyph atlas, 2 draw calls per frame
- **SharedArrayBuffer** — zero-copy cell grid shared between parser and render workers
- **Canvas 2D fallback** — automatic degradation when WebGL2 or SAB is unavailable
- **React Native** — touch input, React Native Skia renderer, TurboModule-ready
- **Multi-pane** — single shared WebGL context for N panes, bypasses Chrome's 16-context limit
- **Accessibility** — parallel ARIA DOM, screen reader support, throttled 10 Hz updates
- **Addons** — SearchAddon (regex), WebLinksAddon, FitAddon
- **Full VT100/ANSI** — SGR 16/256/RGB colors, cursor control, scroll regions, alternate buffer
- **OSC sequences** — clipboard (52), palette (4/104), hyperlinks (8), CWD (7), dynamic colors (10/11/12), shell integration (133)
- **DCS** — device control strings, tmux passthrough
- **Kitty keyboard protocol** — disambiguate, event types, alternate keys, push/pop stack
- **Bracketed paste** — injection-safe marker stripping
- **Synchronized output** — DEC mode 2026 render gating

## Quick Start

```tsx
import { Terminal } from '`@next_term/react`';
import { useRef } from 'react';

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

## Packages

| Package | Description | Source | Tests | Total |
|---------|-------------|-------:|------:|------:|
| `@next_term/core` | Cell grid, VT parser, buffer management | 2.7K | 6.7K | 9.4K |
| `@next_term/web` | Canvas 2D, WebGL2, workers, addons | 6.8K | 2.9K | 9.7K |
| `@next_term/react` | React component, multi-pane layout | 451 | 106 | 557 |
| `@next_term/native` | React Native, gesture/keyboard, Skia | 1.0K | 944 | 2.0K |

## Architecture Overview

react-term auto-detects the best rendering strategy:

| Strategy | Requirement | Description |
|----------|-------------|-------------|
| **Full Worker** | SAB + OffscreenCanvas | Parser + renderer both in workers; main thread handles DOM events only |
| **Parser Worker** | SAB only | Parser in worker, WebGL2 renders on main thread |
| **Main Thread** | none | Canvas 2D fallback, works in all environments |

See [[Architecture]] for the complete system design.

## Related Pages

- [[Architecture]] — off-main-thread design, worker lifecycle, SAB cell grid
- [[Getting-Started]] — installation, cross-origin isolation, connecting to a PTY
- [[Rendering]] — WebGL2, Canvas 2D, OffscreenCanvas strategy selection
- [[Contributing]] — monorepo setup, running tests, code style
