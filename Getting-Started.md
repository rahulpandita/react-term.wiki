## Prerequisites

- **Node.js** — v18 or later
- **Package manager** — npm, yarn, or pnpm (the monorepo uses pnpm)
- **Browser** — any modern browser for the Canvas 2D fallback; WebGL2 for hardware-accelerated rendering; cross-origin isolation headers for `SharedArrayBuffer` and full off-main-thread mode

> **Note:** SharedArrayBuffer requires `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp` headers. Without these, react-term automatically falls back to main-thread Canvas 2D.

## Installation

Install the React package and its peer dependency:

```bash
# npm
npm install `@react-term/react` `@react-term/web`

# yarn
yarn add `@react-term/react` `@react-term/web`

# pnpm
pnpm add `@react-term/react` `@react-term/web`
```

For React Native:

```bash
npm install `@react-term/native` `@react-term/core`
# or
yarn add `@react-term/native` `@react-term/core`
```

## Configuration

SharedArrayBuffer requires cross-origin isolation. Set these HTTP response headers on all pages that host the terminal:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

**Express**:
```js
app.use((req, res, next) => {
  res.setHeader('Cross-Origin-Opener-Policy', 'same-origin');
  res.setHeader('Cross-Origin-Embedder-Policy', 'require-corp');
  next();
});
```

**Vite** (`vite.config.ts`):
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

**Next.js** (`next.config.js`):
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

> **Warning:** If your page embeds third-party iframes or loads cross-origin resources without CORP headers, adding COEP may break those resources. Test thoroughly before deploying.

## Basic Usage

```tsx
import { Terminal, type TerminalHandle } from '`@react-term/react`';
import { useRef, useEffect } from 'react';

function App() {
  const termRef = useRef(TerminalHandle)(null);

  useEffect(() => {
    const ws = new WebSocket('ws://localhost:3000/pty');

    ws.onopen = () => {
      termRef.current?.write('\x1b[1;32mConnected\x1b[0m\r\n');
    };
    ws.onmessage = (e) => {
      // e.data may be a Blob or ArrayBuffer depending on your WebSocket config
      termRef.current?.write(new Uint8Array(e.data));
    };

    return () => ws.close();
  }, []);

  return (
    (Terminal
      ref={termRef}
      autoFit
      fontSize={14}
      onData={(data) =) ws.send(data)}
      onResize={({ cols, rows }) => ws.send(JSON.stringify({ type: 'resize', cols, rows }))}
      style={{ height: '100vh' }}
    />
  );
}
```

## Connecting to a PTY

The `onData` callback receives `Uint8Array` chunks whenever the user types or pastes. Forward these directly to your PTY or WebSocket:

```tsx
const encoder = new TextEncoder();

(Terminal
  onData={(data) =) {
    // data is already a Uint8Array — send directly
    ptySocket.send(data);
  }}
  onResize={({ cols, rows }) => {
    ptySocket.send(encoder.encode(`\x1b[8;${rows};${cols}t`));
  }}
/>
```

When PTY data arrives, write it to the terminal:

```ts
ptySocket.onmessage = (e) => {
  termRef.current?.write(e.data instanceof ArrayBuffer
    ? new Uint8Array(e.data)
    : e.data
  );
};
```

## Rendering Strategy Selection

react-term auto-selects the best available strategy:

1. **Full Worker** (SAB + OffscreenCanvas) — parser and renderer in separate workers; main thread free for React
2. **Parser Worker** (SAB only) — parser in worker, WebGL2 on main thread
3. **Main Thread** (fallback) — Canvas 2D on main thread; works in all browsers

Force a specific strategy with `renderMode` and `renderer` props:

```tsx
(Terminal renderer="canvas2d" renderMode="main" /)
```

See [[Rendering]] for full details on the decision tree and renderer internals.
