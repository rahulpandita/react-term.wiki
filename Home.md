react-term is a modern terminal emulator for React and React Native, built from the ground up with Web Workers, SharedArrayBuffer, and WebGL2. It keeps terminal emulation off the main thread for zero-jank rendering, supports multiple rendering backends, and provides first-class React and React Native components.

## Features

| Feature | Description |
|---------|-------------|
| Off-main-thread architecture | VT parser runs in a Web Worker; rendering optionally on OffscreenCanvas |
| WebGL2 renderer | Instanced rendering with alpha-only glyph atlas, 2 draw calls per frame |
| SharedArrayBuffer | Zero-copy cell grid shared between parser and renderer workers |
| Canvas 2D fallback | Automatic degradation when WebGL2 or SAB is unavailable |
| React Native support | Touch-first input, Skia renderer, TurboModule-ready |
| Multi-pane | Single shared WebGL context (bypasses Chrome's 16-context limit) |
| Accessibility | Parallel DOM with ARIA attributes and screen reader support |
| Addons | Search (regex), web links, fit |
| Full VT100/ANSI | SGR colors (16/256/RGB), cursor control, scroll regions, alternate buffer |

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
| `@react-term/core` | Cell grid, VT parser, buffer management | 2.1K | 4.9K | 7.1K |
| `@react-term/web` | Canvas 2D, WebGL2, workers, addons | 6.7K | 2.4K | 9.1K |
| `@react-term/react` | React component, multi-pane layout | 445 | — | 445 |
| `@react-term/native` | React Native, gesture/keyboard, Skia | 979 | 872 | 1.9K |
| **Total** | | **10.2K** | **8.2K** | **18.5K** |

For setup instructions, see [[Getting Started|Getting-Started]]. For architecture details, see [[Architecture]].
