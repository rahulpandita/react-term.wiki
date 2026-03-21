react-term is a modern terminal emulator for React and React Native, built with Web Workers, SharedArrayBuffer, and WebGL2. The VT parser runs off the main thread by default, leaving React free for component coordination and DOM event handling.

## Features

| Feature | Description |
|---------|-------------|
| Off-main-thread VT parser | Parser runs in a Web Worker; main thread handles only DOM events |
| WebGL2 renderer | Instanced rendering with an alpha-only glyph atlas — 2 draw calls per frame |
| SharedArrayBuffer cell grid | Zero-copy sharing between parser and renderer workers via `Atomics` |
| Canvas 2D fallback | Automatic degradation when WebGL2 or SAB are unavailable |
| React Native support | Touch-first input, Skia renderer, TurboModule-ready architecture |
| Multi-pane layout | Single shared WebGL context bypasses Chrome's 16-context limit |
| Accessibility | Parallel DOM with ARIA attributes; screen reader support at 10 Hz |
| Addons | SearchAddon (regex), WebLinksAddon (URL detection), FitAddon (auto-size) |
| Full VT100/ANSI | SGR 16/256/RGB colors, cursor control, line/char editing, alternate buffer |
| OSC sequences | OSC 4, 7, 8, 10, 11, 12, 52, 104 with callback-based hooks |

## Quick Start

```bash
npm install `@react-term/react` `@react-term/web` `@react-term/core`
```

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

Write data to the terminal:

```ts
termRef.current?.write('\x1b[32mHello, world!\x1b[0m\r\n');
```

## Packages

| Package | Description | Source | Tests | Total |
|---------|-------------|-------:|------:|------:|
| [`@react-term/core`](https://github.com/rahulpandita/react-term/tree/main/packages/core) | Cell grid, VT parser, buffer management | 2.7K | 6.7K | 9.4K |
| [`@react-term/web`](https://github.com/rahulpandita/react-term/tree/main/packages/web) | Canvas 2D, WebGL2, workers, addons | 6.8K | 2.9K | 9.7K |
| [`@react-term/react`](https://github.com/rahulpandita/react-term/tree/main/packages/react) | React component, multi-pane layout | 451 | 106 | 557 |
| [`@react-term/native`](https://github.com/rahulpandita/react-term/tree/main/packages/native) | React Native, gesture/keyboard, Skia | 1.0K | 944 | 2.0K |
