This guide walks through installing react-term in an existing React project, configuring the required browser headers, and connecting to a PTY or WebSocket.

## Prerequisites

- **Node.js** 18 or later
- **pnpm** 10+ (used for the monorepo; any package manager works for consumer projects)
- **Browser** with SharedArrayBuffer support for full off-main-thread mode:
  - Chrome 92+, Firefox 79+, Safari 15.2+
  - The page must be served with **cross-origin isolation headers** (see [[Getting-Started#Configuration|Getting-Started#Configuration]])
  - Canvas 2D fallback works in all modern browsers without these headers

## Installation

For a React (web) project, install the React and web packages:

```bash
# npm
npm install `@next_term/react` `@next_term/web` `@next_term/core`

# yarn
yarn add `@next_term/react` `@next_term/web` `@next_term/core`

# pnpm
pnpm add `@next_term/react` `@next_term/web` `@next_term/core`
```

For a React Native project, install the native package:

```bash
npm install `@next_term/native` `@next_term/core`
```

## Basic Usage

```tsx
import { useRef } from 'react';
import { Terminal, type TerminalHandle } from '`@next_term/react`';

function App() {
  const termRef = useRef(TerminalHandle)(null);

  return (
    (Terminal
      ref={termRef}
      autoFit
      fontSize={14}
      fontFamily="'JetBrains Mono', monospace"
      onData={(data) =) {
        // Send user input to your PTY or WebSocket
        websocket.send(data);
      }}
    />
  );
}

// Receive output from your PTY and write it to the terminal
websocket.addEventListener('message', (e) => {
  termRef.current?.write(new Uint8Array(e.data));
});
```

## Configuration

SharedArrayBuffer requires cross-origin isolation. Add these HTTP headers to your server:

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

> **Note:** Without these headers, react-term falls back to main-thread Canvas 2D rendering. The terminal still works, but the VT parser and renderer run on the main thread.

## Rendering Strategies

react-term auto-selects the best strategy based on browser capabilities:

```mermaid
flowchart TD
  A["Browser environment"] --> B{"SharedArrayBuffer\navailable?"}
  B -->|Yes| C{"OffscreenCanvas\navailable?"}
  B -->|No| F["Main Thread\nCanvas 2D"]
  C -->|Yes| D["Full Worker\nParser + OffscreenCanvas"]
  C -->|No| E["Parser Worker\nParser Worker + Main Thread WebGL2"]
```

| Strategy | `useWorker` | `renderMode` | Result |
|----------|-------------|-------------|--------|
| Full Worker | `true` | `'auto'`/`'offscreen'` | Parser + renderer both off main thread |
| Parser Worker | `true` | `'main'` | Parser off main thread, renderer on main thread |
| Main Thread | `false` | `'main'` | Everything on main thread (Canvas 2D) |

To force a specific strategy:

```tsx
// Force Canvas 2D on main thread (max compatibility)
(Terminal renderMode="main" renderer="canvas2d" useWorker={false} /)

// Force full off-main-thread (fails if SAB/OffscreenCanvas unavailable)
(Terminal renderMode="offscreen" useWorker={true} /)
```

## Connecting to a PTY or WebSocket

```tsx
import { useRef, useEffect } from 'react';
import { Terminal, type TerminalHandle } from '`@next_term/react`';

function PtyTerminal({ wsUrl }: { wsUrl: string }) {
  const termRef = useRef(TerminalHandle)(null);

  useEffect(() => {
    const ws = new WebSocket(wsUrl);
    ws.binaryType = 'arraybuffer';

    ws.addEventListener('message', (e) => {
      termRef.current?.write(new Uint8Array(e.data));
    });

    return () => ws.close();
  }, [wsUrl]);

  return (
    (Terminal
      ref={termRef}
      autoFit
      onData={(data) =) {
        // data is Uint8Array of the user's keystrokes
        ws.send(data);
      }}
      onResize={({ cols, rows }) => {
        // Notify the PTY server of resize
        ws.send(JSON.stringify({ type: 'resize', cols, rows }));
      }}
    />
  );
}
```
