The `@next_term/native` package provides terminal emulator components for React Native, using a Skia-based renderer, touch gesture recognition, and hardware keyboard support.

Source: [`packages/native/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/native/src)

## NativeTerminal

[`packages/native/src/NativeTerminal.tsx`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/NativeTerminal.tsx)

`NativeTerminal` is the top-level component. It wires together `BufferSet`, `VTParser`, `SkiaRenderer`, `GestureHandler`, and `KeyboardHandler` into a self-contained terminal view with its own `requestAnimationFrame`-driven render loop.

### NativeTerminalProps

| Prop | Type | Description |
|------|------|-------------|
| `cols` | `number` | Terminal columns |
| `rows` | `number` | Terminal rows |
| `fontSize` | `number` | Font size |
| `fontFamily` | `string` | Font family |
| `theme` | `Partial(Theme)` | Color theme |
| `scrollback` | `number` | Scrollback history lines |
| `onData` | `(data: Uint8Array) => void` | Called when terminal produces output |
| `onResize` | `(size: {cols, rows}) => void` | Called on resize |
| `onRenderCommands` | `(cmds: RenderCommand[]) => void` | Called each frame with Skia draw commands |
| `style` | `ViewStyle` | React Native style |

### NativeTerminalHandle (ref)

| Method | Description |
|--------|-------------|
| `write(data: string \| Uint8Array)` | Feed data to the VT parser |
| `resize(cols, rows)` | Resize the terminal |
| `focus()` | Request input focus |
| `blur()` | Release input focus |

## TerminalSurface

A lower-level rendering surface that accepts a `RenderCommand[]` array and paints it using React Native Skia. Use `TerminalSurface` when you need to manage the terminal logic separately from the rendering layer.

### TerminalSurfaceProps

| Prop | Type | Description |
|------|------|-------------|
| `commands` | `RenderCommand[]` | Draw commands produced by `SkiaRenderer` |
| `width` | `number` | Surface width in pixels |
| `height` | `number` | Surface height in pixels |

## GestureHandler

[`packages/native/src/input/`](https://github.com/rahulpandita/react-term/tree/main/packages/native/src/input)

`GestureHandler` translates touch events into terminal interactions: tap to position cursor, swipe to scroll, pinch-to-zoom.

### GestureState enum

| Value | Description |
|-------|-------------|
| `IDLE` | No active gesture |
| `TAPPING` | Single tap in progress |
| `SCROLLING` | Vertical swipe |
| `PINCHING` | Two-finger pinch |

### GestureConfig

| Option | Description |
|--------|-------------|
| `tapThreshold` | Maximum movement (px) before a tap becomes a scroll |
| `scrollSensitivity` | Multiplier applied to scroll velocity |

## KeyboardHandler

[`packages/native/src/input/KeyboardHandler.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/KeyboardHandler.ts)

`KeyboardHandler` maps DOM-style key names and modifier flags to VT escape sequences. It is pure TypeScript with no React Native dependencies.

```ts
handler.handleKeyPress('ArrowUp', { ctrl: false, alt: false, shift: false, meta: false });
handler.handleTextInput('A');
handler.setApplicationCursorKeys(true); // DECCKM — use application cursor key sequences
```

### KeyModifiers

```ts
interface KeyModifiers {
  ctrl: boolean;
  alt: boolean;
  shift: boolean;
  meta: boolean;
}
```

## SkiaRenderer

[`packages/native/src/renderer/SkiaRenderer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/renderer/SkiaRenderer.ts)

`SkiaRenderer` produces a declarative `RenderCommand[]` array each frame. `TerminalSurface` (or any consumer) interprets these commands and draws them with React Native Skia.

### RenderCommand types

| Type | Fields | Description |
|------|--------|-------------|
| `rect` | `x, y, width, height, color` | Filled rectangle (cell background) |
| `text` | `x, y, text, fontSize, fontFamily, bold?, italic?, color` | Text glyph |
| `line` | `x, y, width, color, opacity?` | Underline or strikethrough decoration |

`getCellSize()` returns `{ width, height }` in logical pixels, used by the layout system to compute terminal dimensions from available screen space.

## Component Architecture

```mermaid
flowchart TD
  NT["NativeTerminal"]
  BS["BufferSet\n(`@next_term/core`)"]
  VP["VTParser\n(`@next_term/core`)"]
  SR["SkiaRenderer"]
  GH["GestureHandler"]
  KH["KeyboardHandler"]
  TS["TerminalSurface\n(React Native Skia)"]
  NT --> BS
  NT --> VP
  NT --> SR
  NT --> GH
  NT --> KH
  SR -->|"RenderCommand[]"| TS
```
