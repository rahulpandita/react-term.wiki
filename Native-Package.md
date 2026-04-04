The `@next_term/native` package provides terminal emulation for React Native. It uses `@next_term/core` for VT parsing and a Skia-based renderer that produces declarative render commands for `@shopify/react-native-skia`.

**Source:** [`packages/native/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/native/src)

## Component Architecture

```mermaid
flowchart TD
  App --> NT["NativeTerminal"]
  NT --> TS["TerminalSurface"]
  NT --> GH["GestureHandler"]
  NT --> KH["KeyboardHandler"]
  NT --> SR["SkiaRenderer"]
  SR --> RC["RenderCommand[]"]  
  RC --> SC["Skia Canvas\n(onDraw callback)"]
  GH --> NT
  KH --> NT
```

## NativeTerminal

[`NativeTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/NativeTerminal.tsx) is the top-level React Native component. It owns `BufferSet`, `VTParser`, `GestureHandler`, `KeyboardHandler`, and `SkiaRenderer`.

### Props (`NativeTerminalProps`)

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | `80` | Columns |
| `rows` | `number` | `24` | Rows |
| `fontSize` | `number` | `14` | Font size |
| `fontFamily` | `string` | `'Menlo'` | Font family |
| `theme` | `Partial(Theme)` | — | Color theme |
| `scrollback` | `number` | `1000` | Scrollback lines |
| `onData` | `(data: Uint8Array) => void` | — | User input callback |
| `onResize` | `(size) => void` | — | Resize callback |
| `onRenderCommands` | `(commands: RenderCommand[]) => void` | — | Called each frame with commands for the Skia Canvas |
| `style` | `Record(string, unknown)` | — | React Native style |

### Imperative Handle (`NativeTerminalHandle`)

```ts
interface NativeTerminalHandle {
  write(data: string | Uint8Array): void;
  resize(cols: number, rows: number): void;
  focus(): void;
  blur(): void;
}
```

## TerminalSurface

[`TerminalSurface`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/TerminalSurface.tsx) is a lower-level rendering surface component that accepts a pre-constructed `RenderCommand[]` array and a Skia canvas. Use this when you need direct control over the rendering pipeline without the full `NativeTerminal` component.

## SkiaRenderer

[`SkiaRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/renderer/SkiaRenderer.ts) reads the `CellGrid` and produces a `RenderCommand[]` list — a declarative description of all drawing operations needed to paint the terminal frame.

**`RenderCommand` type:**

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
  opacity?: number; // Used for cursor and selection overlay
}
```

This architecture keeps all rendering logic in pure JavaScript, fully testable without native dependencies.

## GestureHandler

[`GestureHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/GestureHandler.ts) translates React Native touch events into terminal actions (scroll, tap-to-focus, selection).

**`GestureState` enum:** `IDLE`, `SCROLLING`, `SELECTING`

**`GestureConfig`:** Configurable velocity thresholds and scroll sensitivity.

## KeyboardHandler

[`KeyboardHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/KeyboardHandler.ts) translates hardware keyboard events and IME text input into VT escape sequences, matching the encoding logic of `@next_term/web`'s `InputHandler`.

```ts
interface KeyModifiers {
  ctrl: boolean;
  alt: boolean;
  shift: boolean;
  meta: boolean;
}
```

Events are fed in from a hidden `TextInput` equivalent by the `NativeTerminal` component.

## TurboModule

The `turbo-module/` directory ([`packages/native/src/turbo-module/`](https://github.com/rahulpandita/react-term/tree/main/packages/native/src/turbo-module)) contains the `NativeTerminalCoreSpec` interface for a future JSI TurboModule that can offload VT parsing to a native thread.
