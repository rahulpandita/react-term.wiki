The [`@next_term/native`](https://github.com/rahulpandita/react-term/tree/main/packages/native) package provides a React Native terminal component backed by React Native Skia for rendering, with touch gesture recognition and hardware keyboard support.

## Component Architecture

```mermaid
flowchart TD
  NT["NativeTerminal\n(public API)"]
  TS["TerminalSurface\n(low-level canvas)"]
  GH["GestureHandler\n(touch input)"]
  KH["KeyboardHandler\n(hardware keys)"]
  SR["SkiaRenderer\n(draw commands)"]
  BS["BufferSet + VTParser\n(`@next_term/core`)"]

  NT --> TS
  NT --> GH
  NT --> KH
  TS --> SR
  BS --> SR
  KH -->|"VT sequences"| BS
  GH -->|"scroll / select"| NT
```

## NativeTerminal

[`NativeTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/NativeTerminal.tsx) is the primary React Native component.

```tsx
import { useRef } from 'react';
import { NativeTerminal, type NativeTerminalHandle } from '@next_term/native';

function App() {
  const ref = useRef<NativeTerminalHandle>(null);

  return (
    <NativeTerminal
      cols={80}
      rows={24}
      fontSize={14}
      onData={(data) => pty.write(data)}
      ref={ref}
    />
  );
}

ref.current?.write('\x1b[1mHello from native!\x1b[0m\r\n');
```

### NativeTerminalProps

| Prop | Type | Description |
|------|------|-------------|
| `cols` | `number` | Terminal width in columns |
| `rows` | `number` | Terminal height in rows |
| `fontSize` | `number` | Font size in pixels |
| `fontFamily` | `string` | Font family |
| `theme` | `Theme` | Color theme |
| `scrollback` | `number` | Scrollback buffer size |
| `onData` | `(data: Uint8Array) => void` | User input callback |
| `onResize` | `(size: { cols: number; rows: number }) => void` | Resize callback |
| `onRenderCommands` | `(cmds: RenderCommand[]) => void` | Raw render command hook |
| `style` | `Record<string, unknown>` | React Native style object |

### NativeTerminalHandle

```typescript
ref.current?.write(data);
ref.current?.resize(cols, rows);
ref.current?.focus();
ref.current?.blur();
```

## SkiaRenderer

[`SkiaRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/renderer/SkiaRenderer.ts) produces a declarative `RenderCommand[]` array from the terminal grid each frame. Skia then draws these commands on the native canvas.

Render command types:

| Type | Key Fields | Purpose |
|------|-----------|--------|
| `rect` | `x`, `y`, `width`, `height`, `color` | Background cell rectangle |
| `text` | `x`, `y`, `text`, `fontSize`, `fontFamily`, `bold`, `italic`, `color` | Glyph |
| `line` | `x`, `y`, `width`, `color` | Underline / strikethrough |

Supported attributes: `ATTR_BOLD`, `ATTR_ITALIC`, `ATTR_UNDERLINE`, `ATTR_STRIKETHROUGH`, `ATTR_INVERSE`.

## GestureHandler

`GestureHandler` recognizes touch gestures and translates them into terminal actions.

| Gesture | Action |
|---------|--------|
| Swipe up/down | Scroll viewport |
| Tap | Focus / place cursor |
| Long press | Start text selection |

`GestureConfig` supplies callbacks for scroll, tap, double-tap, long-press, pinch, and selection changes. `GestureState` values are `BEGAN`, `ACTIVE`, `END`, and `CANCELLED`.

## KeyboardHandler

[`KeyboardHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/KeyboardHandler.ts) maps React Native keyboard events to VT escape sequences. It is pure logic with no React Native dependencies.

```typescript
const kb = new KeyboardHandler((data) => pty.write(data));
kb.setApplicationCursorKeys(true); // DECCKM mode

const seq = kb.keyToSequence('ArrowUp', {
  ctrl: false, alt: false, shift: false, meta: false,
});
// seq = '\x1bOA' (application cursor keys mode)

kb.handleKeyPress('ArrowUp', {
  ctrl: false, alt: false, shift: false, meta: false,
}); // Sends the encoded sequence through the constructor callback.
```

`KeyModifiers`: `{ ctrl, alt, shift, meta }`.
