This guide covers installing react-term in an existing React project, configuring cross-origin isolation, and connecting the terminal to a PTY or WebSocket.

## Prerequisites

- **Node.js** 18 or later
- **A React project** (Vite, Next.js, or any bundler that supports Web Workers)
- **Cross-origin isolation** — required for `SharedArrayBuffer` and the off-main-thread architecture (see [[Getting Started#Configuration|Getting-Started#Configuration]] below)

**Browser requirements for full off-main-thread mode:**
- `SharedArrayBuffer` requires the page to be served with `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp` headers
- Without these headers, react-term automatically falls back to the main-thread Canvas 2D rendering mode — the terminal still works, but without the Worker performance benefits

**For the monorepo (contributors):**

```bash
corepack enable
pnpm install
```

## Installation

**React web projects:**

```bash
# npm
npm install `@next_term/react` `@next_term/web` `@next_term/core`

# yarn
yarn add `@next_term/react` `@next_term/web` `@next_term/core`

# pnpm
pnpm add `@next_term/react` `@next_term/web` `@next_term/core`
```

**React Native projects:**

```bash
npm install `@next_term/native` `@next_term/core`
# Peer dependency for the Skia renderer:
npm install `@shopify/react-native-skia`
```

**Minimal usage:**

```tsx
import { useRef } from 'react';
import { Terminal } from '`@next_term/react`';

function App() {
  const termRef = useRef(null);
  return (
    (Terminal
      ref={termRef}
      autoFit
      fontSize={14}
      onData={(data) =) console.log('input:', data)}
    />
  );
}
```

## Configuration

To enable `SharedArrayBuffer` (required for full off-main-thread performance), the page must be served with these HTTP headers:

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

> **Note:** These headers prevent loading cross-origin resources (iframes, scripts, images) without an explicit `crossorigin` attribute or `Cross-Origin-Resource-Policy` header on the resource. If your page loads third-party content, test carefully after enabling COEP.

## Connecting to a PTY or WebSocket

The `onData` callback receives a `Uint8Array` of the user's keyboard input. Write server output to the terminal via the imperative ref:

```tsx
import { useRef, useEffect } from 'react';
import { Terminal, type TerminalHandle } from '`@next_term/react`';

function SSHTerminal({ url }: { url: string }) {
  const termRef = useRef(TerminalHandle)(null);

  useEffect(() => {
    const ws = new WebSocket(url);
    ws.binaryType = 'arraybuffer';

    ws.onmessage = (e) => {
      termRef.current?.write(new Uint8Array(e.data));
    };

    return () => ws.close();
  }, [url]);

  function handleData(data: Uint8Array) {
    // Send keyboard input to the PTY
    ws.send(data);
  }

  return (
    (Terminal
      ref={termRef}
      autoFit
      fontSize={14}
      onData={handleData}
      onTitleChange={(t) =) (document.title = t)}
    />
  );
}
```

## Rendering Strategy Selection

react-term auto-selects the rendering strategy at startup:

| Condition | Strategy | Performance |
|-----------|----------|-------------|
| SAB + OffscreenCanvas available | Full Worker | Best — main thread idle |
| SAB available | Parser Worker + main-thread WebGL2 | Good |
| Neither | Main Thread Canvas 2D | Universal fallback |

To force a specific strategy, pass `renderMode` and/or `renderer` props to `Terminal`:

```tsx
// Force Canvas 2D on main thread (no workers, widest compatibility):
(Terminal renderMode="main" renderer="canvas2d" /)

// Force WebGL2 on main thread:
(Terminal renderMode="main" renderer="webgl" /)
```
