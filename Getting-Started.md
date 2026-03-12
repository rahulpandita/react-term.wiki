This guide covers installing react-term into an existing React or React Native project, configuring the browser headers required for full off-main-thread mode, and making a first connection to a PTY or WebSocket backend.

## Prerequisites

**Node.js** — v18 or later is recommended (required for `SharedArrayBuffer` support in modern bundlers).

**Package manager** — the monorepo uses [pnpm]((pnpm.io/redacted)). For consumer projects, npm, yarn, or pnpm all work.

**Browser requirements for SharedArrayBuffer** — full off-main-thread mode (Full Worker or Parser Worker strategy) requires [cross-origin isolation]((web.dev/redacted) Without it, react-term automatically falls back to Canvas 2D on the main thread.

Required response headers:
```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

## Installation

**Web (React):**

```bash
npm install `@react-term/react` `@react-term/web` `@react-term/core`
# or
yarn add `@react-term/react` `@react-term/web` `@react-term/core`
# or
pnpm add `@react-term/react` `@react-term/web` `@react-term/core`
```

**React Native:**

```bash
npm install `@react-term/native` `@react-term/core`
# or
yarn add `@react-term/native` `@react-term/core`
# or
pnpm add `@react-term/native` `@react-term/core`
```

## Configuration

SharedArrayBuffer requires cross-origin isolation. Set `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp` on every page that uses react-term.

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

> **Note:** If cross-origin isolation cannot be enabled (e.g. you embed third-party iframes), react-term falls back to Canvas 2D on the main thread automatically. No code changes are needed.

## Basic Usage

The minimal `Terminal` component renders into a container div. Pass `autoFit` to have it resize to the container, and handle `onData` to forward keystrokes to a PTY or WebSocket.

```tsx
import { useRef } from 'react';
import { Terminal } from '`@react-term/react`';
import type { TerminalHandle } from '`@react-term/react`';

export function TerminalPage() {
  const termRef = useRef(TerminalHandle)(null);

  // Connect to a WebSocket PTY:
  useEffect(() => {
    const ws = new WebSocket('wss://your-pty-server/ws');

    ws.onmessage = (e) => {
      // Convert Blob or ArrayBuffer to Uint8Array and write:
      e.data.arrayBuffer().then((buf: ArrayBuffer) => {
        termRef.current?.write(new Uint8Array(buf));
      });
    };

    return () => ws.close();
  }, []);

  return (
    (div style={{ width: '100vw', height: '100vh' }})
      (Terminal
        ref={termRef}
        autoFit
        fontSize={14}
        onData={(data) =) ws.send(data)}
        onResize={({ cols, rows }) => ws.send(JSON.stringify({ type: 'resize', cols, rows }))}
      />
    (/div)
  );
}
```

## Rendering Strategy Selection

react-term selects a rendering strategy automatically based on browser capabilities:

| Strategy | When selected | Location |
|----------|--------------|----------|
| **Full Worker** | SAB + OffscreenCanvas both available | Parser + renderer in Web Workers |
| **Parser Worker** | SAB available, no OffscreenCanvas | Parser in Worker, renderer on main thread |
| **Main Thread** | No SAB | Everything on main thread (Canvas 2D) |

To override:

```tsx
(Terminal
  renderMode="main"     // Force main thread rendering
  renderer="canvas2d"   // Force Canvas 2D backend
  useWorker={false}     // Disable parser worker
/)
```

## Monorepo Development

To work on react-term itself:

```bash
git clone https://github.com/rahulpandita/react-term.git
cd react-term
pnpm install       # Install all workspace dependencies
pnpm test          # Run all tests
pnpm dev           # Start the demo app (local echo, no PTY)
pnpm start         # Start the demo with a real PTY server
```
