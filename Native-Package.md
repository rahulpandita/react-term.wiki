The [`@react-term/native`](https://github.com/rahulpandita/react-term/tree/main/packages/native) package provides a React Native terminal component. It uses `@react-term/core` for VT parsing and produces declarative `RenderCommand` objects for rendering with `@shopify/react-native-skia`.

## Component Architecture

```mermaid
flowchart TD
  NT["NativeTerminal\n(React component)"]
  TS["TerminalSurface\n(View / Fabric surface)"]
  SR["SkiaRenderer\n(RenderCommand generator)"]
  KH["KeyboardHandler\n(key events)"]
  GH["GestureHandler\n(touch gestures)"]
  Core["`@react-term/core`\n(BufferSet + VTParser)"]
  NT --> TS
  NT --> KH
  NT --> GH
  NT --> Core
  Core --> SR
  SR -->|"onRenderCommands"| App["Skia Canvas\n(consumer)"]
```

## NativeTerminal

[`NativeTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/NativeTerminal.tsx) is the top-level component. It wires together `BufferSet`, `VTParser`, `SkiaRenderer`, `GestureHandler`, and `KeyboardHandler`.

### NativeTerminalProps

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | `80` | Column count |
| `rows` | `number` | `24` | Row count |
| `fontSize` | `number` | `14` | Font size in points |
| `fontFamily` | `string` | `'Menlo'` | Font family |
| `theme` | `Partial(Theme)` | Default theme | Color theme |
| `scrollback` | `number` | `1000` | Scrollback line limit |
| `onData` | `(data: Uint8Array) => void` | — | User input; forward to PTY |
| `onResize` | `(size: {cols, rows}) => void` | — | Resize callback |
| `onRenderCommands` | `(commands: RenderCommand[]) => void` | — | Called each frame with Skia render commands |
| `style` | `Record(string, unknown)` | — | View style |

### NativeTerminalHandle

```ts
export interface NativeTerminalHandle {
  write(data: string | Uint8Array): void;
  resize(cols: number, rows: number): void;
  focus(): void;
  blur(): void;
}
```

## TerminalSurface

[`TerminalSurface`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/TerminalSurface.tsx) is a thin wrapper around the native View that hosts the GPU rendering surface. In a full React Native New Architecture setup this would be a Fabric component; currently it renders an `RCTView`-compatible element for JS-land testing.

Props: `width`, `height`, `accessibilityLabel`, `style`, `children`.

## SkiaRenderer

[`SkiaRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/renderer/SkiaRenderer.ts) translates a `CellGrid` into a flat array of `RenderCommand` objects for consumption by a Skia Canvas.

### RenderCommand

```ts
interface RenderCommand {
  type: 'rect' | 'text' | 'line';
  x: number;
  y: number;
  width?: number;
  height?: number;
  color: string;
  text?: string;
  fontSize?: number;
  fontFamily?: string;
  bold?: boolean;
  italic?: boolean;
  opacity?: number; // for selection/cursor overlay
}
```

Commands are generated in a single pass over all visible cells. The consumer (a Skia Canvas `onDraw` callback) renders them sequentially. This design keeps all rendering logic testable without native dependencies.

## GestureHandler

`GestureHandler` is re-exported from `@react-term/core` and is platform-agnostic:

```ts
import { GestureHandler, GestureState } from '`@react-term/native`';
```

`GestureState` enum:

| Value | Description |
|-------|-------------|
| `IDLE` | No active gesture |
| `TAP` | Single tap (cursor placement) |
| `DRAG` | Drag gesture (text selection) |
| `SCROLL` | Two-finger scroll (viewport scroll) |
| `PINCH` | Pinch gesture (font size adjustment) |

## KeyboardHandler

[`KeyboardHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/KeyboardHandler.ts) translates React Native keyboard events into VT escape sequences. It is fed events from a hidden `TextInput`.

```ts
const handler = new KeyboardHandler((data: Uint8Array) => pty.write(data));

// From TextInput's onKeyPress
handler.handleKeyPress('ArrowUp', { ctrl: false, alt: false, shift: false, meta: false });
handler.handleTextInput('hello');
```

`KeyModifiers`: `{ ctrl, alt, shift, meta: boolean }`.

Supports arrow keys (normal and application cursor modes), function keys F1–F12, Ctrl combinations, Alt (meta) prefix sequences, and special keys (Backspace, Delete, Home, End, Page Up/Down).

## TurboModule Interface

[`NativeTerminalCoreSpec`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/turbo-module/NativeTerminalCore.ts) defines the JSI contract for a future native C++ TurboModule that would handle VT parsing on a dedicated native thread with Metal/Vulkan rendering.

```ts
interface NativeTerminalCoreSpec {
  createTerminal(cols: number, rows: number, scrollback: number): number;
  destroyTerminal(handle: number): void;
  write(handle: number, data: string): void;
  resize(handle: number, cols: number, rows: number): void;
  getCursor(handle: number): { row: number; col: number; visible: boolean };
}
```

Until the native module is available, `NativeTerminal` uses `@react-term/core`'s JS implementation as a fallback.
