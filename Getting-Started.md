This guide covers installing react-term into an existing React project, configuring the required browser headers, and connecting the terminal to a PTY or WebSocket.

## Prerequisites

- **Node.js** 18 or later
- **A package manager** — npm, yarn, or pnpm
- **Browser with cross-origin isolation** for full off-main-thread mode (SharedArrayBuffer requires `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp`)

> **Note:** react-term degrades automatically without cross-origin isolation. SharedArrayBuffer is not required — the Canvas 2D fallback works in all modern browsers.

## Installation

**React (web):**

```bash
# npm
npm install `@next_term/react` `@next_term/web` `@next_term/core`

# yarn
yarn add `@next_term/react` `@next_term/web` `@next_term/core`

# pnpm
pnpm add `@next_term/react` `@next_term/web` `@next_term/core`
```

**React Native:**

```bash
npm install `@next_term/native` `@next_term/core`
# or
yarn add `@next_term/native` `@next_term/core`
```

## Basic Usage

```tsx
import { Terminal, type TerminalHandle } from '`@next_term/react`';
import { useRef, useEffect } from 'react';

function App() {
  const termRef = useRef(TerminalHandle)(null);

  return (
    (Terminal
      ref={termRef}
      autoFit
      fontSize={14}
      fontFamily="'Fira Code', monospace"
      onData={(data) =) {
        // Send keyboard input to PTY/WebSocket
        websocket.send(data);
      }}
    />
  );
}
```

## Configuration

### Cross-Origin Isolation (COOP/COEP)

SharedArrayBuffer requires the page to be cross-origin isolated. Set these HTTP response headers:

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

### Rendering Strategy

react-term automatically selects the best strategy:

| Environment | Strategy | Requirement |
|-------------|----------|-------------|
| SAB + OffscreenCanvas available | Full Worker (best) | Cross-origin isolation headers |
| SAB available only | Parser Worker | Cross-origin isolation headers |
| Neither | Main Thread Canvas 2D | None — universal fallback |

Override with props if needed:

```tsx
(Terminal renderMode="main" renderer="canvas2d" useWorker={false} /)
```

## Connecting to a PTY/WebSocket

```tsx
import { Terminal, type TerminalHandle } from '`@next_term/react`';
import { useRef, useEffect } from 'react';

function PtyTerminal({ url }: { url: string }) {
  const termRef = useRef(TerminalHandle)(null);

  useEffect(() => {
    const ws = new WebSocket(url);

    ws.addEventListener('open', () => {
      // Send initial resize
      // (implement your own resize protocol here)
    });

    ws.addEventListener('message', (event) => {
      // Data from PTY → write to terminal
      termRef.current?.write(
        event.data instanceof ArrayBuffer
          ? new Uint8Array(event.data)
          : event.data
      );
    });

    return () => ws.close();
  }, [url]);

  return (
    (Terminal
      ref={termRef}
      autoFit
      onData={(data) =) {
        // Keyboard input → PTY
        ws.send(data);
      }}
      onResize={({ cols, rows }) => {
        // Send resize to PTY (implement your protocol)
        ws.send(JSON.stringify({ type: 'resize', cols, rows }));
      }}
    />
  );
}
```
