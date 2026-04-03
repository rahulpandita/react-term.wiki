react-term is a modern terminal emulator for React and React Native, built with Web Workers, SharedArrayBuffer, and WebGL2. The VT parser runs in a dedicated Web Worker, rendering optionally offloads to an OffscreenCanvas worker, and the main thread handles only DOM events.

## Features

- **Off-main-thread architecture** — VT parser runs in a Web Worker; rendering optionally uses OffscreenCanvas
- **WebGL2 renderer** — instanced rendering with alpha-only glyph atlas, 2 draw calls per frame
- **SharedArrayBuffer** — zero-copy cell grid shared between parser and renderer workers
- **Canvas 2D fallback** — automatic degradation when WebGL2/SAB unavailable
- **React Native support** — touch-first input, Skia renderer, TurboModule-ready
- **Multi-pane** — single shared WebGL context bypasses Chrome's 16-context limit
- **Accessibility** — parallel DOM with ARIA attributes, screen reader support
- **Addons** — search (regex), web links, fit
- **Full VT100/ANSI** — SGR colors (16/256/RGB), cursor control, scroll regions, alternate buffer
- **OSC extensions** — clipboard (52), color palette (4/104), CWD (7), hyperlinks (8), dynamic colors (10/11/12), shell integration (133)
- **DEC mode 2026** — synchronized output for flicker-free batch updates
- **Kitty keyboard protocol** — full push/pop stack with set/OR/AND/XOR modes
- **Bracketed paste** — injection-safe nested marker stripping
- **DCS handler framework** — tmux passthrough and custom protocol extensions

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

## Packages

| Package | Description | Source | Tests | Total |
|---------|------------|-------:|------:|------:|
| [`@next_term/core`](https://github.com/rahulpandita/react-term/tree/main/packages/core) | Cell grid, VT parser, buffer management | 2.7K | 6.7K | 9.4K |
| [`@next_term/web`](https://github.com/rahulpandita/react-term/tree/main/packages/web) | Canvas 2D, WebGL2, workers, addons | 6.8K | 2.9K | 9.7K |
| [`@next_term/react`](https://github.com/rahulpandita/react-term/tree/main/packages/react) | React component, multi-pane layout | 451 | 106 | 557 |
| [`@next_term/native`](https://github.com/rahulpandita/react-term/tree/main/packages/native) | React Native, gesture/keyboard, Skia | 1.0K | 944 | 2.0K |
| **Total** | | **11.0K** | **10.7K** | **21.7K** |

See the [[Architecture]] page for design details, or jump straight to a package:
- [[Core Package|Core-Package]] — `@next_term/core`
- [[Web Package|Web-Package]] — `@next_term/web`
- [[React Package|React-Package]] — `@next_term/react`
- [[Native Package|Native-Package]] — `@next_term/native`
