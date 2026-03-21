This guide walks through installing react-term, configuring your build environment, and connecting the terminal to a PTY or WebSocket.

## Prerequisites

- **Node.js** 18 or later
- **pnpm** 8 or later (for monorepo development; any package manager works for consumers)
- **Cross-origin isolation** — required for `SharedArrayBuffer` (full off-main-thread mode)

Cross-origin isolation requires your server to send:

```http
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

Without these headers, react-term automatically falls back to the Canvas 2D main-thread renderer.

## Installation

For a React web application:

```bash
npm install `@react-term/react` `@react-term/web` `@react-term/core`
# or
yarn add `@react-term/react` `@react-term/web` `@react-term/core`
# or
pnpm add `@react-term/react` `@react-term/web` `@react-term/core`
```

For a React Native application:

```bash
npm install `@react-term/native` `@react-term/core`
# Peer dependency for rendering:
npm install `@shopify/react-native-skia`
```

## Configuration

To enable `SharedArrayBuffer` (required for the Full Worker and Parser Worker rendering strategies), your server must send the COOP/COEP headers.

**Express:**

```js
app.use((req, res, next) => {
  res.setHeader('Cross-Origin-Opener-Policy', 'same-origin');
  res.setHeader('Cross-Origin-Embedder-Policy', 'require-corp');
  next();
});
```

**Vite (`vite.config.ts`):**

```ts
import { defineConfig } from 'vite';

export default defineConfig({
  server: {
    headers: {
      'Cross-Origin-Opener-Policy': 'same-origin',
      'Cross-Origin-Embedder-Policy': 'require-corp',
    },
  },
});
```

**Next.js (`next.config.js`):**

```js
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

> **Note:** If COOP/COEP headers cannot be set (e.g., on a static CDN), react-term automatically falls back to Canvas 2D rendering on the main thread.

For a full description of rendering strategies and how to force a specific mode, see [[Rendering]].

## Connecting to a PTY or WebSocket

Pass an `onData` callback to forward user input to your backend, and write received data back to the terminal:

```tsx
import { useRef, useEffect } from 'react';
import { Terminal } from '`@react-term/react`';
import type { TerminalHandle } from '`@react-term/react`';

function App() {
  const termRef = useRef(TerminalHandle)(null);

  useEffect(() => {
    const ws = new WebSocket('wss://your-server/pty');

    ws.onmessage = (event) => {
      if (event.data instanceof ArrayBuffer) {
        termRef.current?.write(new Uint8Array(event.data));
      } else {
        termRef.current?.write(event.data);
      }
    };

    return () => ws.close();
  }, []);

  return (
    (Terminal
      ref={termRef}
      autoFit
      onData={(data) =) ws.send(data)}
      onResize={({ cols, rows }) =>
        ws.send(JSON.stringify({ type: 'resize', cols, rows }))
      }
    />
  );
}
```
