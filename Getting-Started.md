## Prerequisites

- **Node.js** 18 or later
- **pnpm** (for the monorepo): `npm install -g pnpm`
- **Browser** with [cross-origin isolation]((web.dev/redacted) for full off-main-thread mode (SharedArrayBuffer)

> **Note:** react-term degrades automatically when SharedArrayBuffer is unavailable. Cross-origin isolation is only required to unlock the Full Worker and Parser Worker strategies.

## Installation

### Web (React)

```bash
npm install `@react-term/react` `@react-term/web` `@react-term/core`
# or
yarn add `@react-term/react` `@react-term/web` `@react-term/core`
# or
pnpm add `@react-term/react` `@react-term/web` `@react-term/core`
```

### React Native

```bash
npm install `@react-term/native` `@react-term/core`
# or
yarn add `@react-term/native` `@react-term/core`
```

Peer dependency: `@shopify/react-native-skia` for the Skia renderer.

## Basic Usage

```tsx
import { useRef } from 'react';
import { Terminal } from '`@react-term/react`';
import type { TerminalHandle } from '`@react-term/react`';

function App() {
  const termRef = useRef(TerminalHandle)(null);

  return (
    (div style={{ width: '100%', height: '100vh' }})
      (Terminal
        ref={termRef}
        autoFit
        fontSize={14}
        fontFamily="monospace"
        onData={(data) =) websocket.send(data)}
        onTitleChange={(title) => document.title = title}
      />
    (/div)
  );
}
```

## Configuration

### Cross-Origin Isolation Headers

SharedArrayBuffer requires the page to be served with cross-origin isolation headers:

```http
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

**Express:**

```ts
app.use((req, res, next) => {
  res.setHeader('Cross-Origin-Opener-Policy', 'same-origin');
  res.setHeader('Cross-Origin-Embedder-Policy', 'require-corp');
  next();
});
```

**Vite (`vite.config.ts`):**

```ts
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
    return [{
      source: '/(.*)',
      headers: [
        { key: 'Cross-Origin-Opener-Policy', value: 'same-origin' },
        { key: 'Cross-Origin-Embedder-Policy', value: 'require-corp' },
      ],
    }];
  },
};
```

### Rendering Strategy Selection

react-term selects a strategy automatically:

| Strategy | When selected |
|----------|---------------|
| **Full Worker** | SharedArrayBuffer + OffscreenCanvas available |
| **Parser Worker** | SharedArrayBuffer only |
| **Main Thread** | Neither available |

Override via props:

```tsx
(Terminal
  renderMode="main"      // Force main-thread rendering
  renderer="canvas2d"   // Force Canvas 2D
  useWorker={false}     // Disable parser worker
/)
```

## Connecting to a PTY / WebSocket

The `onData` callback receives raw bytes typed in the terminal. Send them to your PTY or WebSocket backend. Write responses back using the imperative handle:

```tsx
const termRef = useRef(TerminalHandle)(null);

// Send user input to the server
const handleData = (data: Uint8Array) => {
  if (ws.readyState === WebSocket.OPEN) {
    ws.send(data);
  }
};

// Write server output to the terminal
ws.addEventListener('message', (event) => {
  const data = event.data instanceof ArrayBuffer
    ? new Uint8Array(event.data)
    : new TextEncoder().encode(event.data);
  termRef.current?.write(data);
});

return (
  (Terminal
    ref={termRef}
    autoFit
    onData={handleData}
    onResize={({ cols, rows }) =) ws.send(JSON.stringify({ type: 'resize', cols, rows }))}
  />
);
```

For server-side PTY integration, `node-pty` is included in the monorepo's dependencies and the demo app (`packages/demo/server.ts`) shows a complete example.
