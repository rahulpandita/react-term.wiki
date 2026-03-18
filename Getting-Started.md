This guide walks through installing react-term, configuring your server for `SharedArrayBuffer`, and connecting to a PTY or WebSocket.

## Prerequisites

- **Node.js** 18 or later
- **pnpm** 8+ (for working in the monorepo: `npm install -g pnpm`)
- **Browser** — Chrome 92+, Firefox 79+, or Safari 15.2+ for full SharedArrayBuffer support. react-term falls back gracefully on older browsers.

### SharedArrayBuffer requirements

Full off-main-thread mode requires `SharedArrayBuffer`, which is only available in [cross-origin isolated]((web.dev/redacted) contexts. Your page must be served with:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

Without these headers, react-term automatically falls back to single-threaded Canvas 2D rendering.

## Installation

### React (web)

```bash
# npm
npm install `@react-term/react` `@react-term/web` `@react-term/core`

# yarn
yarn add `@react-term/react` `@react-term/web` `@react-term/core`

# pnpm
pnpm add `@react-term/react` `@react-term/web` `@react-term/core`
```

### React Native

```bash
npm install `@react-term/native` `@react-term/core`
# Peer dependency for rendering:
npm install `@shopify/react-native-skia`
```

## Configuration

### Express

```js
app.use((req, res, next) => {
  res.setHeader('Cross-Origin-Opener-Policy', 'same-origin');
  res.setHeader('Cross-Origin-Embedder-Policy', 'require-corp');
  next();
});
```

### Vite

```ts
// vite.config.ts
export default {
  server: {
    headers: {
      'Cross-Origin-Opener-Policy': 'same-origin',
      'Cross-Origin-Embedder-Policy': 'require-corp',
    },
  },
};
```

Alternatively, use [`vite-plugin-cross-origin-isolation`]((www.npmjs.com/redacted) Next.js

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

## Rendering Strategies

react-term selects the rendering strategy automatically at startup. You can override with `renderMode` and `renderer` props.

| Strategy | When selected | Parser thread | Render thread |
|----------|--------------|--------------|---------------|
| Full Worker | SAB + OffscreenCanvas available | Web Worker | Render Worker |
| Parser Worker | SAB available, no OffscreenCanvas | Web Worker | Main thread (WebGL2) |
| Main Thread | No SAB (fallback) | Main thread | Main thread (Canvas 2D) |

See [[Rendering]] for a detailed description of each strategy.

## Connecting to a PTY / WebSocket

react-term is transport-agnostic. Use the `onData` callback to send keystrokes and call `write()` to display output.

```tsx
import { useRef, useEffect } from 'react';
import { Terminal, type TerminalHandle } from '`@react-term/react`';

function App() {
  const termRef = useRef(TerminalHandle)(null);

  useEffect(() => {
    const ws = new WebSocket('ws://localhost:3000/pty');
    ws.binaryType = 'arraybuffer';

    // Terminal output → display
    ws.onmessage = (e) => {
      termRef.current?.write(new Uint8Array(e.data));
    };

    // Terminal input → PTY
    return () => ws.close();
  }, []);

  const handleData = (data: Uint8Array) => {
    // Send keystrokes to the PTY
    // ws.send(data) — reference the ws from the effect above
  };

  return (
    (Terminal
      ref={termRef}
      autoFit
      onData={handleData}
      onTitleChange={(title) =) { document.title = title; }}
    />
  );
}
```

> **Note:** The `onData` callback receives raw bytes as `Uint8Array`. Pass them directly to your WebSocket or node-pty `write()` — no encoding conversion needed.
