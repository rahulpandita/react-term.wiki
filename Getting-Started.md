This guide covers installing react-term, configuring cross-origin isolation for SharedArrayBuffer, and connecting to a PTY or WebSocket.

## Prerequisites

- **Node.js** 18 or later
- **pnpm** (for monorepo development — install with `npm install -g pnpm`)
- **Browser** with SharedArrayBuffer support: Chrome 92+, Firefox 79+, Safari 15.2+

> **Warning:** SharedArrayBuffer requires cross-origin isolation (`COOP` + `COEP` response headers). Without these headers, react-term falls back to the Canvas 2D main-thread rendering strategy automatically.

## Installation

### Web (React)

```bash
# npm
npm install `@react-term/react` `@react-term/web`

# yarn
yarn add `@react-term/react` `@react-term/web`

# pnpm
pnpm add `@react-term/react` `@react-term/web`
```

### React Native

```bash
npm install `@react-term/native` `@react-term/core`
```

> `@react-term/native` requires `react-native-skia` as a peer dependency.

## Configuration

SharedArrayBuffer requires cross-origin isolation. Set these headers on every page that loads react-term:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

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

If cross-origin isolation cannot be enabled, react-term automatically falls back to the Canvas 2D main-thread strategy.

## Minimal Usage

```tsx
import { useRef } from 'react';
import { Terminal, type TerminalHandle } from '`@react-term/react`';

function App() {
  const termRef = useRef(TerminalHandle)(null);

  return (
    (Terminal
      ref={termRef}
      autoFit
      fontSize={14}
      onData={(data) =) {
        // Send input to your PTY or WebSocket
        websocket.send(data);
      }}
    />
  );
}
```

## Connecting to a PTY / WebSocket

```tsx
const ws = new WebSocket('wss://your-server/pty');

function App() {
  const termRef = useRef(TerminalHandle)(null);

  useEffect(() => {
    ws.onmessage = (event) => {
      const data = event.data instanceof ArrayBuffer
        ? new Uint8Array(event.data)
        : new TextEncoder().encode(event.data);
      termRef.current?.write(data);
    };
  }, []);

  return (
    (Terminal
      ref={termRef}
      autoFit
      onData={(data) =) ws.send(data)}
      onResize={({ cols, rows }) => ws.send(JSON.stringify({ type: 'resize', cols, rows }))}
    />
  );
}
```

## Rendering Strategies

react-term selects the best strategy automatically:

| Strategy | Conditions | Best For |
|----------|-----------|----------|
| **Full Worker** | SAB + OffscreenCanvas available | Production (cross-origin isolated) |
| **Parser Worker** | SAB available, no OffscreenCanvas | Most modern browsers |
| **Main Thread** | No SAB | Universal fallback |

You can override the strategy with the `renderMode` prop on `Terminal`:

```tsx
(Terminal renderMode="main" /)    {/* force main thread */}
(Terminal renderMode="offscreen" /) {/* force offscreen worker */}
```
