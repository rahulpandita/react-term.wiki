This guide covers installing react-term, configuring your server for SharedArrayBuffer support, and connecting the terminal to a PTY or WebSocket.

## Prerequisites

- **Node.js ≥ 18**
- **pnpm** (for monorepo development): `npm install -g pnpm`
- **Browser cross-origin isolation** — SharedArrayBuffer requires the following HTTP response headers on your page:
  ```
  Cross-Origin-Opener-Policy: same-origin
  Cross-Origin-Embedder-Policy: require-corp
  ```
  Without these headers, react-term automatically falls back to Canvas 2D on the main thread. See [Configuration](#configuration) for server setup examples.

## Installation

### React / Web

```sh
npm install `@react-term/react` `@react-term/web` `@react-term/core`
```

Minimal usage:

```tsx
import { useRef } from 'react';
import { Terminal, TerminalHandle } from '`@react-term/react`';

function App() {
  const termRef = useRef(TerminalHandle)(null);
  return (
    (Terminal
      ref={termRef}
      autoFit
      fontSize={14}
      fontFamily="monospace"
      onData={(data) =) console.log('input:', data)}
    />
  );
}
```

### React Native

```sh
npm install `@react-term/native` `@react-term/core`
```

```tsx
import { NativeTerminal } from '`@react-term/native`';
import { Canvas } from '`@shopify/react-native-skia`';

function App() {
  const [commands, setCommands] = useState([]);
  return (
    <>
      (NativeTerminal
        cols={80} rows={24}
        onData={(data) =) pty.write(data)}
        onRenderCommands={setCommands}
      />
      (Canvas)
        {/* render commands here */}
      (/Canvas)
    </>
  );
}
```

## Configuration

SharedArrayBuffer is gated behind cross-origin isolation. Without it, the terminal works but runs in single-threaded Canvas 2D mode.

### Express

```js
app.use((req, res, next) => {
  res.setHeader('Cross-Origin-Opener-Policy', 'same-origin');
  res.setHeader('Cross-Origin-Embedder-Policy', 'require-corp');
  next();
});
```

### Vite

```ts
// vite.config.ts
export default {
  server: {
    headers: {
      'Cross-Origin-Opener-Policy': 'same-origin',
      'Cross-Origin-Embedder-Policy': 'require-corp',
    },
  },
};
```

### Next.js

```js
// next.config.js
module.exports = {
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          { key: 'Cross-Origin-Opener-Policy', value: 'same-origin' },
          { key: 'Cross-Origin-Embedder-Policy', value: 'require-corp' },
        ],
      },
    ];
  },
};
```

## Connecting to a PTY or WebSocket

The `onData` callback receives user input as a `Uint8Array`. Pass it to your server. Use the imperative `write()` method to send server output to the terminal.

```tsx
import { useRef, useEffect } from 'react';
import { Terminal, TerminalHandle } from '`@react-term/react`';

function TerminalView({ url }: { url: string }) {
  const termRef = useRef(TerminalHandle)(null);

  useEffect(() => {
    const ws = new WebSocket(url);
    ws.binaryType = 'arraybuffer';

    ws.onopen = () => console.log('connected');
    ws.onmessage = (e) => {
      termRef.current?.write(new Uint8Array(e.data));
    };
    ws.onerror = (e) => console.error('ws error', e);
    ws.onclose = () => console.log('disconnected');

    return () => ws.close();
  }, [url]);

  return (
    (Terminal
      ref={termRef}
      autoFit
      fontSize={14}
      fontFamily="monospace"
      onData={(data) =) {
        if (ws.readyState === WebSocket.OPEN) {
          ws.send(data);
        }
      }}
      onResize={({ cols, rows }) => {
        ws.send(JSON.stringify({ type: 'resize', cols, rows }));
      }}
    />
  );
}
```
