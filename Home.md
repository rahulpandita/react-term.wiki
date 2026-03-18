Modern terminal emulator for React and React Native, built with Web Workers, SharedArrayBuffer, and WebGL2.

## Features

- **Off-main-thread architecture** — VT parser runs in a Web Worker; rendering optionally runs on an OffscreenCanvas worker
- **WebGL2 renderer** — instanced rendering, alpha-only glyph atlas, 2 draw calls per frame
- **SharedArrayBuffer** — zero-copy cell grid shared between parser and renderer workers
- **Canvas 2D fallback** — automatic degradation when WebGL2 or SAB are unavailable
- **React Native support** — touch-first input, Skia renderer, TurboModule-ready
- **Multi-pane** — single shared WebGL context bypasses Chrome's 16-context limit
- **Accessibility** — parallel DOM with ARIA attributes, screen reader support
- **Addons** — search/regex, web links, fit
- **Full VT100/ANSI** — SGR 16/256/RGB colors, bold/italic/underline/inverse, cursor control, line/char editing, buffer scroll, character repeat, ESC sequences, scroll regions, alternate buffer
- **OSC 52** — clipboard read/write via `setOsc52Callback`
- **OSC 4** — terminal color palette set/query via `setOsc4Callback`
- **OSC 7** — shell current working directory notification via `setOsc7Callback`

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

| Package | Description | Source | Tests | Total |
|---------|-------------|-------:|------:|------:|
| `@react-term/core` | Cell grid, VT parser, buffer management | 2.7K | 6.7K | 9.4K |
| `@react-term/web` | Canvas 2D, WebGL2, workers, addons | 6.8K | 2.9K | 9.7K |
| `@react-term/react` | React component, multi-pane layout | 451 | 106 | 557 |
| `@react-term/native` | React Native, gesture/keyboard, Skia | 1.0K | 944 | 2.0K |
| **Total** | | **11.0K** | **10.7K** | **21.7K** |

See [[Architecture]] for a detailed overview of how the pieces fit together, or jump straight to a package:

- [[Core Package|Core-Package]] — `@react-term/core`
- [[Web Package|Web-Package]] — `@react-term/web`
- [[React Package|React-Package]] — `@react-term/react`
- [[Native Package|Native-Package]] — `@react-term/native`
