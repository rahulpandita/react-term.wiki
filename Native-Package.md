`@react-term/native` provides React Native components for rendering a terminal using React Native Skia.

Source: [`packages/native/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/native/src)

## Component Hierarchy

The following diagram shows how the native components layer together.

```mermaid
flowchart TD
  A[NativeTerminal] --> B[TerminalSurface]
  A --> C[GestureHandler]
  A --> D[KeyboardHandler]
  B --> E[SkiaRenderer]
  D --> F[TurboModule / NativeTerminalCoreSpec]
```

## NativeTerminal

[`NativeTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/NativeTerminal.tsx) is the top-level component. It composes `TerminalSurface`, `GestureHandler`, and `KeyboardHandler` into a touch-first terminal experience.

```tsx
import { NativeTerminal } from '`@react-term/native`';

(NativeTerminal
  cols={80}
  rows={24}
  fontSize={14}
  onData={(data) =) ptyProcess.write(data)}
/>
```

### NativeTerminalProps

| Prop | Type | Description |
|------|------|-------------|
| `cols` | `number` | Terminal columns |
| `rows` | `number` | Terminal rows |
| `fontSize` | `number` | Font size in points |
| `fontFamily` | `string` | Font family |
| `theme` | `Partial(Theme)` | Color theme |
| `onData` | `(data: Uint8Array) => void` | PTY input callback |
| `onResize` | `({ cols, rows }) => void` | Resize callback |

### NativeTerminalHandle

| Method | Description |
|--------|-------------|
| `write(data)` | Write bytes to the terminal |
| `focus()` | Show the software keyboard |
| `blur()` | Hide the software keyboard |

## TerminalSurface

`TerminalSurface` is the low-level rendering surface. It wraps `SkiaRenderer` and exposes a `TerminalSurfaceProps` interface for direct control when `NativeTerminal` is too opinionated.

## GestureHandler

`GestureHandler` translates touch events to terminal actions:

- Swipe to scroll
- Tap to position cursor / set focus
- Long-press for selection

Configuration is passed via `GestureConfig`. State transitions are tracked with the `GestureState` enum.

## KeyboardHandler

`KeyboardHandler` handles hardware keyboard input, translating native key events to VT sequences. `KeyModifiers` carries modifier key state (Shift, Ctrl, Alt, Meta).

## SkiaRenderer

[`SkiaRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/renderer/SkiaRenderer.ts) is the React Native Skia-based renderer. It reads from the `CellGrid` (from `@react-term/core`) and emits `RenderCommand` objects that are executed on the Skia canvas.

## TurboModule Interface

`NativeTerminalCoreSpec` is the TurboModule interface for bridging to native code. It enables the terminal to run the VT parser on the native thread when a TurboModule implementation is available, following the React Native New Architecture pattern.
