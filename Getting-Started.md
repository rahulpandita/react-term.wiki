This guide covers installing react-term into an existing React or React Native project, configuring the browser environment, and connecting the terminal to a PTY or WebSocket.

## Prerequisites

- **Node.js** 18 or later
- **pnpm** (for working with the monorepo): `npm install -g pnpm`
- **Browser** — full off-main-thread mode (SAB + WebGL2) requires cross-origin isolation headers (see [Configuration](#Configuration))
- **React Native** usage requires `@shopify/react-native-skia` for Skia rendering

## Installation

For a React (web) project:

```sh
npm install `@react-term/react` `@react-term/web` `@react-term/core`
# or
yarn add `@react-term/react` `@react-term/web` `@react-term/core`
# or
pnpm add `@react-term/react` `@react-term/web` `@react-term/core`
```

For React Native:

```sh
npm install `@react-term/native` `@react-term/core`
# or
yarn add `@react-term/native` `@react-term/core`
# or
pnpm add `@react-term/native` `@react-term/core`
```

## Configuration

SharedArrayBuffer requires [cross-origin isolation]((web.dev/redacted) Set these response headers on every page that embeds the terminal:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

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

Without these headers, react-term automatically falls back to Canvas 2D rendering on the main thread.

## Rendering Strategy Selection

react-term selects a strategy automatically at runtime. You can inspect or override it:

| Strategy | Auto-selected when | Override |
|----------|--------------------|----------|
| Full Worker | `crossOriginIsolated && OffscreenCanvas` | `renderMode="worker"` |
| Parser Worker | `crossOriginIsolated` | `useWorker={true}` |
| Main Thread | fallback | `renderMode="main"` |

## Connecting to a PTY / WebSocket

```tsx
import { useRef, useEffect } from 'react';
import { Terminal } from '`@react-term/react`';
import type { TerminalHandle } from '`@react-term/react`';

function TerminalApp() {
  const termRef = useRef(TerminalHandle)(null);

  useEffect(() => {
    const ws = new WebSocket('ws://localhost:3000/pty');

    ws.binaryType = 'arraybuffer';

    ws.onmessage = (e) => {
      // Forward PTY output to terminal
      termRef.current?.write(new Uint8Array(e.data));
    };

    return () => ws.close();
  }, []);

  return (
    (Terminal
      ref={termRef}
      autoFit
      onData={(data) =) {
        // Forward keyboard input to PTY
        ws.send(data);
      }}
      onResize={(cols, rows) => {
        // Notify PTY of resize
        ws.send(JSON.stringify({ type: 'resize', cols, rows }));
      }}
    />
  );
}
```
