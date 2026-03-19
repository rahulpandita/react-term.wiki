This guide covers installation, required browser configuration, rendering strategy selection, and connecting the terminal to a PTY or WebSocket.

## Prerequisites

- **Node.js** ≥ 18
- **pnpm** (or npm/yarn)
- A browser or Node environment that supports `SharedArrayBuffer` (requires cross-origin isolation — see below)
- For WebGL2: a browser with `WebGL2RenderingContext` support (all modern browsers)

## Installation

Install the packages you need:

```bash
# React web app
npm install `@react-term/react` `@react-term/web` `@react-term/core`

# React Native app
npm install `@react-term/native` `@react-term/core`

# Web (no React)
npm install `@react-term/web` `@react-term/core`
```

## Cross-Origin Isolation

`SharedArrayBuffer` — required for the Full Worker and Parser Worker rendering strategies — is only available in [cross-origin isolated]((developer.mozilla.org/redacted) contexts.

You must serve your page with these HTTP headers:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

**Express / Node:**

```js
app.use((_req, res, next) => {
  res.setHeader('Cross-Origin-Opener-Policy',  'same-origin');
  res.setHeader('Cross-Origin-Embedder-Policy', 'require-corp');
  next();
});
```

**Vite (`vite.config.ts`):**

```ts
export default {
  server: {
    headers: {
      'Cross-Origin-Opener-Policy':  'same-origin',
      'Cross-Origin-Embedder-Policy': 'require-corp',
    },
  },
};
```

**nginx:**

```nginx
add_header Cross-Origin-Opener-Policy  "same-origin";
add_header Cross-Origin-Embedder-Policy "require-corp";
```

If cross-origin isolation is not possible (e.g., you embed third-party iframes), react-term automatically falls back to the Canvas 2D main-thread renderer.

## Rendering Strategy Configuration

The default `'auto'` strategy picks the best available option:

| `renderMode` | `renderer` | Result |
|---|---|---|
| `'auto'` | `'auto'` | Best available (Full Worker → Parser Worker → Canvas2D) |
| `'main'` | `'webgl'` | WebGL2 on main thread (no OffscreenCanvas) |
| `'main'` | `'canvas2d'` | Canvas2D on main thread (maximum compatibility) |
| `'offscreen'` | `'auto'` | Force OffscreenCanvas render worker (requires SAB) |

See [[Rendering|Rendering]] for a detailed explanation of each strategy.

## Minimal React Usage

```tsx
import { Terminal, type TerminalHandle } from '`@react-term/react`';
import { useRef, useEffect } from 'react';

export default function App() {
  const term = useRef(TerminalHandle)(null);

  useEffect(() => {
    // Write a welcome message when the component mounts
    term.current?.write('\x1b[1;32mWelcome to react-term!\x1b[0m\r\n');
  }, []);

  return (
    (div style={{ width: 800, height: 500 }})
      (Terminal
        ref={term}
        cols={80}
        rows={24}
        onData={(data) =) console.log('user typed:', data)}
      />
    (/div)
  );
}
```

## Connecting to a PTY via WebSocket

```tsx
import { Terminal, type TerminalHandle } from '`@react-term/react`';
import { useRef, useEffect } from 'react';

export default function PtyTerminal() {
  const term = useRef(TerminalHandle)(null);
  const ws   = useRef(WebSocket | null)(null);

  useEffect(() => {
    const socket = new WebSocket('wss://your-server/pty');
    socket.binaryType = 'arraybuffer';
    ws.current = socket;

    socket.onmessage = (event) => {
      const data = event.data instanceof ArrayBuffer
        ? new Uint8Array(event.data)
        : event.data;
      term.current?.write(data);
    };

    socket.onclose = () => {
      term.current?.write('\r\n\x1b[31m[disconnected]\x1b[0m\r\n');
    };

    return () => socket.close();
  }, []);

  return (
    (Terminal
      ref={term}
      cols={80}
      rows={24}
      onData={(data) =) ws.current?.send(data)}
      onResize={(cols, rows) => {
        ws.current?.send(JSON.stringify({ type: 'resize', cols, rows }));
      }}
      onTitleChange={(title) => {
        document.title = title;
      }}
      autoFit
    />
  );
}
```

## Using WebTerminal Directly (without React)

```ts
import { WebTerminal } from '`@react-term/web`';

const container = document.getElementById('terminal')!;

const terminal = new WebTerminal({
  cols: 80,
  rows: 24,
  fontSize: 15,
  fontFamily: 'Menlo, monospace',
  onData: (data) => socket.send(data),
  onTitleChange: (title) => (document.title = title),
});

terminal.attach(container);

socket.onmessage = (e) => terminal.write(e.data);
```

## Theme Customization

```tsx
import { DEFAULT_THEME } from '`@react-term/core`';

(Terminal
  theme={{
    ...DEFAULT_THEME,
    background: '#1e1e2e',
    foreground: '#cdd6f4',
    cursor:     '#f5e0dc',
    black:      '#45475a',
    red:        '#f38ba8',
    green:      '#a6e3a1',
    yellow:     '#f9e2af',
    blue:       '#89b4fa',
    magenta:    '#f5c2e7',
    cyan:       '#94e2d5',
    white:      '#bac2de',
  }}
/)
```
