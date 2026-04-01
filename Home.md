react-term is a modern terminal emulator for React and React Native, built with Web Workers, SharedArrayBuffer, and WebGL2 for off-main-thread performance.

## Features

- **Off-main-thread architecture** — VT parser runs in a Web Worker; rendering optionally on OffscreenCanvas
- **WebGL2 renderer** — instanced rendering with alpha-only glyph atlas, 2 draw calls per frame
- **SharedArrayBuffer** — zero-copy cell grid shared between parser and renderer workers
- **Canvas 2D fallback** — automatic degradation when WebGL2/SAB unavailable
- **React Native support** — touch-first input, Skia renderer, TurboModule-ready
- **Multi-pane** — single shared WebGL context bypasses Chrome's 16-context limit
- **Accessibility** — parallel DOM with ARIA attributes, screen reader support
- **Addons** — search (regex), web links, fit
- **Full VT100/ANSI** — SGR colors, cursor control, scroll regions, alternate buffer
- **Kitty keyboard protocol** — disambiguate (flag 1) and report event types (flag 2: press/repeat/release)
- **OSC sequences** — clipboard (52), color palette (4/104), working directory (7), hyperlinks (8), dynamic colors (10/11/12), shell integration (133)
- **Bracketed paste** — injection-safe, strips nested escape sequences
- **DCS handler framework** — tmux passthrough, custom protocol extensions

## Quick Start

```tsx
import { Terminal } from '`@react-term/react`';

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

| Package | Description | Source |
|---------|-------------|--------|
| [`@react-term/core`](https://github.com/rahulpandita/react-term/tree/main/packages/core) | Cell grid (SAB), VT parser, buffer management | [`packages/core/`](https://github.com/rahulpandita/react-term/tree/main/packages/core) |
| [`@react-term/web`](https://github.com/rahulpandita/react-term/tree/main/packages/web) | Canvas 2D, WebGL2 renderers, workers, addons | [`packages/web/`](https://github.com/rahulpandita/react-term/tree/main/packages/web) |
| [`@react-term/react`](https://github.com/rahulpandita/react-term/tree/main/packages/react) | React `Terminal` and `TerminalPane` components | [`packages/react/`](https://github.com/rahulpandita/react-term/tree/main/packages/react) |
| [`@react-term/native`](https://github.com/rahulpandita/react-term/tree/main/packages/native) | React Native: gestures, keyboard, Skia renderer | [`packages/native/`](https://github.com/rahulpandita/react-term/tree/main/packages/native) |

## Rendering Strategies

react-term auto-detects the best available strategy at runtime:

1. **Full Worker** — parser + renderer in Web Workers via OffscreenCanvas (requires SAB + OffscreenCanvas)
2. **Parser Worker** — parser in worker, WebGL2 on main thread (requires SAB)
3. **Main Thread** — Canvas 2D fallback; works in all browsers without special headers
