`@react-term/native` provides React Native terminal components built on Skia rendering and platform gesture/keyboard input.

**Source:** [`packages/native/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/native/src)

The diagram below shows how the native components layer together:

```mermaid
flowchart TD
  NT["NativeTerminal"]
  TS["TerminalSurface"]
  GH["GestureHandler"]
  KH["KeyboardHandler"]
  SR["SkiaRenderer"]
  CG["CellGrid"]
  VT["VTParser"]

  NT --> TS
  NT --> GH
  NT --> KH
  NT --> SR
  SR --> CG
  VT --> CG
  GH -->|"scroll / select"| NT
  KH -->|"VT sequences"| NT
  NT -->|"onData"| PTY["PTY / WebSocket"]
```

## NativeTerminal

[`NativeTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/NativeTerminal.tsx) is a `forwardRef` component that composes all native subcomponents into a ready-to-use terminal.

### Props (`NativeTerminalProps`)

| Prop | Type | Description |
|------|------|-------------|
| `cols` | `number` | Initial column count |
| `rows` | `number` | Initial row count |
| `fontSize` | `number` | Font size in logical pixels |
| `fontFamily` | `string` | Font family name |
| `theme` | `Theme` | Color theme |
| `onData` | `(data: Uint8Array) => void` | Called when user types; forward to PTY |
| `onResize` | `(cols, rows) => void` | Called on dimension change |
| `style` | `ViewStyle` | Style for the container View |

### Imperative Handle (`NativeTerminalHandle`)

| Method | Description |
|--------|-------------|
| `write(data)` | Send PTY output to the terminal |
| `resize(cols, rows)` | Resize to given dimensions |
| `focus()` | Request keyboard focus |

## TerminalSurface

[`TerminalSurface`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/TerminalSurface.tsx) is the low-level rendering surface. It accepts a `SkiaRenderer` instance and a `CellGrid` reference, and drives the Skia canvas paint cycle. Use `TerminalSurface` directly when you need full control over the component hierarchy or gesture handling.

## SkiaRenderer

[`SkiaRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/renderer/SkiaRenderer.ts) produces declarative `RenderCommand[]` arrays instead of issuing draw calls directly. Each render cycle, the renderer walks the `CellGrid` and emits commands that `TerminalSurface` passes to the Skia canvas.

```ts
interface RenderCommand {
  type: 'rect' | 'text';
  x: number;
  y: number;
  // ... color, text, font attributes
}
```

This declarative approach decouples the layout computation (in `SkiaRenderer`) from the Skia API surface, making it straightforward to test rendering output without a real canvas.

## GestureHandler

[`GestureHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/GestureHandler.ts) is re-exported from `@react-term/core`. It translates React Native touch events into terminal actions:

| Gesture | Action |
|---------|--------|
| Tap | Focus terminal |
| Pan (vertical) | Scroll scrollback |
| Long press | Begin text selection |
| Pinch | Adjust font size |

`GestureState` enum and `GestureConfig` type are also exported for customization.

## KeyboardHandler

[`KeyboardHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/KeyboardHandler.ts) translates hardware keyboard events to VT sequences:

```ts
const keyboard = new KeyboardHandler((data: Uint8Array) => ptyWrite(data));

// Dispatch a key press
keyboard.handleKeyPress('a', { ctrlKey: true });
```

`KeyModifiers` interface:

| Field | Type | Description |
|-------|------|-------------|
| `ctrlKey` | `boolean` | Control key held |
| `altKey` | `boolean` | Alt/Option key held |
| `shiftKey` | `boolean` | Shift key held |
| `metaKey` | `boolean` | Meta/Command key held |

## NativeTerminalCoreSpec (TurboModule)

`NativeTerminalCoreSpec` defines the TurboModule interface for optional native acceleration. When the native module is registered, heavy VT parsing work can be offloaded to a C++ TurboModule, following the React Native New Architecture patterns.
