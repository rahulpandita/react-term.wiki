This guide covers installing react-term, configuring cross-origin isolation, and connecting to a PTY or WebSocket.

## Prerequisites

- **Node.js** 18 or later
- **pnpm** 8 or later (the monorepo uses pnpm workspaces; individual packages can be installed with npm or yarn in your project)
- **Browser requirements** for full off-main-thread mode:
  - `SharedArrayBuffer` requires [`crossOriginIsolated`]((developer.mozilla.org/redacted) — the page must be served with `COOP: same-origin` and `COEP: require-corp` headers
  - Without these headers react-term automatically falls back to the Canvas 2D main-thread renderer

## Installation

### React (web)

```sh
npm install `@next_term/react` `@next_term/web`
# or
yarn add `@next_term/react` `@next_term/web`
# or
pnpm add `@next_term/react` `@next_term/web`
```

### React Native

```sh
npm install `@next_term/native` `@next_term/core`
# also install the Skia peer dependency
npm install `@shopify/react-native-skia`
```

## Basic Usage

```tsx
import { Terminal } from '`@next_term/react`';

export function MyTerminal() {
  return (
    (Terminal
      cols={80}
      rows={24}
      autoFit
      fontSize={14}
      onData={(data) =) {
        // Send user keystrokes to your backend
        socket.send(data);
      }}
    />
  );
}
```

To write data into the terminal (e.g. from a WebSocket message):

```tsx
const ref = useRef(TerminalHandle)(null);

// In your WebSocket message handler:
socket.onmessage = (event) => {
  ref.current?.write(new Uint8Array(event.data));
};

(Terminal ref={ref} autoFit onData={(data) =) socket.send(data)} />
```

## Cross-Origin Isolation

`SharedArrayBuffer` requires the page to be cross-origin isolated. Without these headers the terminal falls back gracefully to Canvas 2D on the main thread, but you lose the off-main-thread VT parsing and WebGL2 rendering performance.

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

## Rendering Strategy Auto-Detection

react-term selects the rendering strategy automatically:

```mermaid
flowchart TD
  A[Start] --> B{SharedArrayBuffer\navailable?}
  B -->|Yes| C{OffscreenCanvas\navailable?}
  B -->|No| F[Canvas 2D\nMain Thread fallback]
  C -->|Yes| D[Full Worker\nParser + Render Workers]
  C -->|No| E[Parser Worker\nWebGL2 on main thread]
```

You can override the strategy:

```tsx
// Force main-thread rendering (useful for debugging)
(Terminal renderMode="main" renderer="canvas2d" /)

// Force WebGL2 on main thread
(Terminal renderMode="main" renderer="webgl" /)

// Disable worker parser
(Terminal useWorker={false} /)
```

## Connecting to a PTY

```tsx
import { useEffect, useRef } from 'react';
import { Terminal, type TerminalHandle } from '`@next_term/react`';

export function PtyTerminal({ socketUrl }: { socketUrl: string }) {
  const ref = useRef(TerminalHandle)(null);

  useEffect(() => {
    const ws = new WebSocket(socketUrl);
    ws.binaryType = 'arraybuffer';

    ws.onmessage = (event) => {
      ref.current?.write(new Uint8Array(event.data));
    };

    return () => ws.close();
  }, [socketUrl]);

  return (
    (Terminal
      ref={ref}
      autoFit
      onData={(data) =) {
        // Forward keystrokes to the PTY
        ws.send(data);
      }}
      onResize={({ cols, rows }) => {
        // Notify the PTY server of the new size
        ws.send(JSON.stringify({ type: 'resize', cols, rows }));
      }}
    />
  );
}
```
