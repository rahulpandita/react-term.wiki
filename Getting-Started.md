This guide covers installing react-term, configuring cross-origin isolation headers, and connecting the terminal to a PTY or WebSocket.

## Prerequisites

- **Node.js** 18 or later
- **pnpm** 8 or later (for monorepo development)
- **Browser** with cross-origin isolation enabled (required for SharedArrayBuffer and full off-main-thread mode)

Cross-origin isolation is enabled by serving the page with these HTTP headers:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

Without these headers, react-term falls back to Canvas 2D rendering on the main thread — fully functional but without the performance benefits of the off-main-thread architecture.

## Installation

### Web (React)

```bash
npm install `@next_term/react` `@next_term/web` `@next_term/core`
# or
yarn add `@next_term/react` `@next_term/web` `@next_term/core`
# or
pnpm add `@next_term/react` `@next_term/web` `@next_term/core`
```

### React Native

```bash
npm install `@next_term/native` `@next_term/core`
# or
pnpm add `@next_term/native` `@next_term/core`
```

React Native also requires `react-native-skia` for the Skia renderer.

## Configuration

### Vite

```ts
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

### Express

```js
app.use((req, res, next) => {
  res.setHeader('Cross-Origin-Opener-Policy', 'same-origin');
  res.setHeader('Cross-Origin-Embedder-Policy', 'require-corp');
  next();
});
```

> **Note:** Third-party iframes and cross-origin resources must serve `Cross-Origin-Resource-Policy: cross-origin` or be loaded via a CORS proxy when COEP is active.

## Basic usage

```tsx
import { useRef, useEffect } from 'react';
import { Terminal } from '`@next_term/react`';
import type { TerminalHandle } from '`@next_term/react`';

function App() {
  const termRef = useRef(TerminalHandle)(null);

  useEffect(() => {
    // Write initial data
    termRef.current?.write('Welcome to react-term!\r\n');
  }, []);

  return (
    (Terminal
      ref={termRef}
      autoFit
      fontSize={14}
      onData={(data) =) {
        // Send user input to the PTY / WebSocket
        console.log('user input:', data);
      }}
      style={{ width: '100vw', height: '100vh' }}
    />
  );
}
```

## Connecting to a PTY / WebSocket

```tsx
import { useRef, useEffect } from 'react';
import { Terminal } from '`@next_term/react`';
import type { TerminalHandle } from '`@next_term/react`';

function PTYTerminal({ wsUrl }: { wsUrl: string }) {
  const termRef = useRef(TerminalHandle)(null);

  useEffect(() => {
    const ws = new WebSocket(wsUrl);
    ws.binaryType = 'arraybuffer';

    ws.onmessage = (event) => {
      // Feed PTY output into the terminal
      termRef.current?.write(new Uint8Array(event.data));
    };

    return () => ws.close();
  }, [wsUrl]);

  return (
    (Terminal
      ref={termRef}
      autoFit
      onData={(data) =) {
        // Send user keystrokes to the PTY
        if (ws.readyState === WebSocket.OPEN) {
          ws.send(data);
        }
      }}
      onResize={({ cols, rows }) => {
        // Notify the PTY server of the new size
        ws.send(JSON.stringify({ type: 'resize', cols, rows }));
      }}
      style={{ width: '100%', height: '100%' }}
    />
  );
}
```

## Rendering strategies

react-term auto-detects the best available strategy:

| Strategy | When selected | Performance |
|----------|--------------|-------------|
| Full Worker | SAB + OffscreenCanvas available | Best — parser and renderer off main thread |
| Parser Worker | SAB available, no OffscreenCanvas | Good — parser off main thread |
| Main Thread | No SAB (no cross-origin isolation) | Baseline — works everywhere |

See [[Rendering]] for detailed strategy configuration and the auto-detection flow.
