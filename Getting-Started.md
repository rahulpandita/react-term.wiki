This guide walks through installing react-term into an existing React project and connecting it to a PTY or WebSocket.

## Prerequisites

| Requirement | Details |
|-------------|----------|
| Node.js | ≥ 18 recommended (for native ESM and `SharedArrayBuffer` in Node workers) |
| Package manager | npm, yarn, or pnpm |
| Browser | Modern Chromium, Firefox, or Safari; SharedArrayBuffer requires cross-origin isolation (see [Configuration](#configuration)) |
| React Native | Requires `@shopify/react-native-skia` peer dependency for the native package |

To work on the monorepo itself, pnpm is required:

```bash
npm install -g pnpm
```

## Installation

For a **React web** project:

```bash
# npm
npm install `@next_term/react` `@next_term/web`

# yarn
yarn add `@next_term/react` `@next_term/web`

# pnpm
pnpm add `@next_term/react` `@next_term/web`
```

For a **React Native** project:

```bash
pnpm add `@next_term/native` `@next_term/core`
# Install peer dependency for Skia rendering:
pnpm add `@shopify/react-native-skia`
```

## Minimal Usage

```tsx
import { useRef } from 'react';
import { Terminal, type TerminalHandle } from '`@next_term/react`';

export function MyTerminal() {
  const ref = useRef(TerminalHandle)(null);

  return (
    (div style={{ width: '100%', height: '400px' }})
      (Terminal
        ref={ref}
        autoFit
        fontSize={14}
        onData={(data) =) {
          // Send user input to your PTY / WebSocket
          pty.write(data);
        }}
      />
    (/div)
  );
}
```

## Configuration

SharedArrayBuffer (required for full off-main-thread mode) is only available in [cross-origin isolated]((developer.mozilla.org/redacted) contexts. You must serve your app with these HTTP response headers:

```http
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

Without these headers, react-term automatically falls back to the Canvas 2D main-thread renderer — everything still works, but the off-main-thread optimization is disabled.

## Rendering Strategy Selection

react-term picks a rendering strategy at startup based on browser capabilities:

```mermaid
flowchart TD
  A{SharedArrayBuffer\navailable?}
  B{OffscreenCanvas\navailable?}
  C[Full Worker Mode\nParser + Render workers]
  D[Parser Worker Mode\nWebGL2 on main thread]
  E[Main Thread Mode\nCanvas 2D fallback]

  A -- Yes --> B
  A -- No --> E
  B -- Yes --> C
  B -- No --> D
```

You can override the strategy via props:

```tsx
{/* Always render on main thread (useful for debugging) */}
(Terminal renderMode="main" renderer="canvas2d" /)

{/* Force WebGL2 on main thread, parser in worker */}
(Terminal renderMode="main" renderer="webgl" useWorker={true} /)
```

## Connecting to a PTY or WebSocket

Use the `onData` callback to receive user input and the `write` method to push PTY output into the terminal:

```tsx
import { useEffect, useRef } from 'react';
import { Terminal, type TerminalHandle } from '`@next_term/react`';

export function PtyTerminal() {
  const termRef = useRef(TerminalHandle)(null);

  useEffect(() => {
    const ws = new WebSocket('ws://localhost:8080');

    ws.binaryType = 'arraybuffer';

    ws.onopen = () => termRef.current?.focus();

    ws.onmessage = (event) => {
      // Push raw PTY bytes into the terminal
      const data = event.data instanceof ArrayBuffer
        ? new Uint8Array(event.data)
        : new TextEncoder().encode(event.data);
      termRef.current?.write(data);
    };

    return () => ws.close();
  }, []);

  return (
    (div style={{ width: '100vw', height: '100vh' }})
      (Terminal
        ref={termRef}
        autoFit
        onData={(data) =) ws.send(data)}
      />
    (/div)
  );
}
```

The `onResize` callback gives you the new column/row count whenever the terminal is resized — send this to the PTY process via `process.stdin` or a resize control message.
