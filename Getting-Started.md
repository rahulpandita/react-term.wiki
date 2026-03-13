This guide walks through installing react-term, configuring your server for SharedArrayBuffer support, and connecting to a PTY or WebSocket.

## Prerequisites

- **Node.js** 18 or later
- **pnpm** 10 or later (for monorepo development)
- A React project (Vite, Next.js, Create React App, etc.)
- **Browser requirements for SharedArrayBuffer**: Chrome 92+, Firefox 79+, Safari 15.2+

> **Note:** SharedArrayBuffer requires [cross-origin isolation]((developer.chrome.com/redacted) (`COOP`/`COEP` headers). Without it, react-term automatically falls back to the Canvas 2D main-thread strategy.

## Installation

### Web (React)

```bash
npm install `@react-term/react` `@react-term/web`
# or
yarn add `@react-term/react` `@react-term/web`
# or
pnpm add `@react-term/react` `@react-term/web`
```

### React Native

```bash
npm install `@react-term/native` `@react-term/core`
# Also required for Skia rendering:
npm install `@shopify/react-native-skia`
```

## Basic Usage

```tsx
import { useRef } from 'react';
import { Terminal } from '`@react-term/react`';
import type { TerminalHandle } from '`@react-term/react`';

function App() {
  const termRef = useRef(TerminalHandle)(null);

  return (
    (div style={{ width: '100vw', height: '100vh' }})
      (Terminal
        ref={termRef}
        autoFit
        fontSize={14}
        onData={(data) =) {
          // data is Uint8Array — send to PTY or WebSocket
          websocket.send(data);
        }}
      />
    (/div)
  );
}
```

## Configuration

SharedArrayBuffer requires the page to be served with cross-origin isolation headers. Without these headers, react-term falls back to Canvas 2D rendering on the main thread.

### Express

```js
app.use((req, res, next) => {
  res.setHeader('Cross-Origin-Opener-Policy', 'same-origin');
  res.setHeader('Cross-Origin-Embedder-Policy', 'require-corp');
  next();
});
```

### Vite

```js
// vite.config.ts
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

> **Warning:** Adding COEP/COOP headers can break third-party iframes and scripts that do not set `Cross-Origin-Resource-Policy`. Test your integrations before deploying.

## Rendering Strategies

react-term selects the best available strategy automatically based on browser feature detection:

| Strategy | When selected | Parser thread | Render thread |
|----------|--------------|---------------|---------------|
| **Full Worker** | SAB + OffscreenCanvas available | Web Worker | Web Worker |
| **Parser Worker** | SAB available, no OffscreenCanvas | Web Worker | Main thread |
| **Main Thread** | SAB unavailable (fallback) | Main thread | Main thread |

Force a specific strategy via props:

```tsx
(Terminal
  renderMode="main"       // always render on main thread
  renderer="canvas2d"    // always use Canvas 2D
  useWorker={false}      // parse on main thread
/)
```

## Connecting to a PTY or WebSocket

The `onData` callback receives raw `Uint8Array` bytes from keyboard input. Forward these to your backend:

```tsx
const ws = new WebSocket('wss://your-backend/pty');

// Terminal → PTY
(Terminal
  onData={(data) =) ws.send(data)}
  onResize={({ cols, rows }) => {
    ws.send(JSON.stringify({ type: 'resize', cols, rows }));
  }}
/>

// PTY → Terminal
ws.onmessage = (event) => {
  const data = new Uint8Array(
    typeof event.data === 'string'
      ? new TextEncoder().encode(event.data)
      : await event.data.arrayBuffer()
  );
  termRef.current?.write(data);
};
```
