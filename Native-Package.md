The `@react-term/native` package delivers terminal emulation for React Native applications. It reuses `@react-term/core` for VT parsing and buffer management, and adds a Skia-based declarative renderer, touch gesture handling, and hardware keyboard support. Source: [`packages/native/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/native/src).

## Component Layers

```mermaid
flowchart TD
  NT["NativeTerminal"] --> GH["GestureHandler"] & KH["KeyboardHandler"] & SR["SkiaRenderer"]
  NT --> VS["VTParser + BufferSet\n(`@react-term/core`)"]
  SR -->|RenderCommand[]| SC["`@shopify/react-native-skia`\nCanvas"]
  NT --> TS["TerminalSurface\n(low-level surface)"]
```

## NativeTerminal

[`NativeTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/NativeTerminal.tsx) is the top-level component. It uses `@react-term/core`'s `VTParser` and `BufferSet` directly (on the JS thread) and delegates rendering to `SkiaRenderer`.

```tsx
import { NativeTerminal, type NativeTerminalHandle } from '`@react-term/native`';
import { useRef } from 'react';

function App() {
  const termRef = useRef(NativeTerminalHandle)(null);

  return (
    (NativeTerminal
      ref={termRef}
      cols={80}
      rows={24}
      fontSize={14}
      fontFamily="Menlo"
      theme={{ background: '#1e1e1e', foreground: '#d4d4d4' }}
      scrollback={1000}
      onData={(data) =) pty.send(data)}
      onResize={({ cols, rows }) => pty.resize(cols, rows)}
      onRenderCommands={(commands) => skiaCanvasRef.current?.draw(commands)}
      style={{ flex: 1 }}
    />
  );
}
```

### NativeTerminalProps

| Prop | Type | Description |
|------|------|-------------|
| `cols` | `number` | Terminal columns (default 80) |
| `rows` | `number` | Terminal rows (default 24) |
| `fontSize` | `number` | Font size in points (default 14) |
| `fontFamily` | `string` | Font family (default `'Menlo'`) |
| `theme` | `Partial(Theme)` | Color theme |
| `scrollback` | `number` | Scrollback lines (default 1000) |
| `onData` | `(data: Uint8Array) => void` | Terminal output for PTY |
| `onResize` | `(size) => void` | Resize notification |
| `onRenderCommands` | `(commands: RenderCommand[]) => void` | Called each frame with Skia draw list |
| `style` | `Record(string, unknown)` | React Native style object |

### NativeTerminalHandle

| Method | Description |
|--------|-------------|
| `write(data)` | Write `string` or `Uint8Array` |
| `resize(cols, rows)` | Resize the grid |
| `focus()` | Focus keyboard input |
| `blur()` | Release keyboard focus |

## SkiaRenderer

[`SkiaRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/renderer/SkiaRenderer.ts) generates a declarative `RenderCommand[]` list each frame rather than issuing draw calls directly. This keeps all rendering logic pure TypeScript, testable without native dependencies.

Each command is one of:

| `type` | Fields | Purpose |
|--------|--------|--------|
| `rect` | `x, y, width, height, color, opacity?` | Cell background, cursor, selection |
| `text` | `x, y, text, color, fontSize, fontFamily, bold?, italic?` | Glyph |
| `line` | `x, y, width, color` | Underline, strikethrough |

Consumers map the command list to `@shopify/react-native-skia` components or call `onRenderCommands` directly.

## GestureHandler

[`GestureHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/GestureHandler.ts) is a platform-agnostic class (shared from `@react-term/core`) that translates touch events into terminal actions.

```ts
import { GestureHandler, GestureState, type GestureConfig } from '`@react-term/native`';
```

`GestureState` enum values: `IDLE`, `TAPPING`, `DRAGGING`, `SELECTING`, `SCROLLING`.

The `GestureConfig` lets consumers tune tap thresholds, drag deadzone, and scroll sensitivity.

## KeyboardHandler

[`KeyboardHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/KeyboardHandler.ts) translates React Native key events (from a hidden `TextInput`) into VT escape sequences. Key names follow DOM `KeyboardEvent.key` conventions (e.g. `'Enter'`, `'ArrowUp'`, `'Backspace'`).

```ts
const kb = new KeyboardHandler((data) => pty.send(data));

kb.handleKeyPress('ArrowUp', { ctrl: false, alt: false, shift: false, meta: false });
kb.setApplicationCursorKeys(true); // DECCKM mode
```

`KeyModifiers` interface: `{ ctrl, alt, shift, meta }`.

## TerminalSurface

[`TerminalSurface`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/TerminalSurface.tsx) is a lower-level component that exposes the raw `SkiaRenderer` output without gesture or keyboard wiring. Use it when embedding the terminal inside a custom input layer.

## TurboModule Interface

[`NativeTerminalCore`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/turbo-module/NativeTerminalCore.ts) defines the `NativeTerminalCoreSpec` TurboModule interface for native JSI bridge integration, enabling VT parsing to be offloaded to a native thread in future versions.
