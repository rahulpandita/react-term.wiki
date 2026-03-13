The [`@react-term/native`](https://github.com/rahulpandita/react-term/tree/main/packages/native) package provides a React Native terminal component. It reuses `@react-term/core`'s VT parser and buffer management, and renders via a declarative `RenderCommand[]` list consumed by a `@shopify/react-native-skia` Canvas.

## Component Architecture

```mermaid
flowchart TD
  NT["NativeTerminal"] --> BS["BufferSet\n(`@react-term/core`)"]
  NT --> VP["VTParser\n(`@react-term/core`)"]
  NT --> SR["SkiaRenderer"]
  NT --> GH["GestureHandler"]
  NT --> KH["KeyboardHandler"]
  SR --> RC["RenderCommand[]"]
  RC --> SC["Skia Canvas\n(onRenderCommands)"]
  GH --> NT
  KH --> NT
```

## NativeTerminal

[`NativeTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/NativeTerminal.tsx) is the top-level React Native component.

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | 80 | Columns |
| `rows` | `number` | 24 | Rows |
| `fontSize` | `number` | 14 | Font size |
| `fontFamily` | `string` | `'Menlo'` | Font family |
| `theme` | `Partial(Theme)` | VS Code Dark+ | Color theme |
| `scrollback` | `number` | 1000 | Scrollback limit |
| `onData` | `(data: Uint8Array) => void` | — | PTY input callback |
| `onResize` | `(size) => void` | — | Resize callback |
| `onRenderCommands` | `(commands: RenderCommand[]) => void` | — | Called each frame with Skia draw commands |
| `style` | `Record(string, unknown)` | — | RCTView style |

### NativeTerminalHandle

```ts
interface NativeTerminalHandle {
  write(data: string | Uint8Array): void;
  resize(cols: number, rows: number): void;
  focus(): void;
  blur(): void;
}
```

## SkiaRenderer

[`SkiaRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/renderer/SkiaRenderer.ts) produces a declarative `RenderCommand[]` list each frame. Commands are designed to be consumed in a single pass by a Skia Canvas `onDraw` callback without native dependencies in the renderer itself, keeping rendering logic fully testable in JS.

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
  opacity?: number; // 0–1; used for selection and cursor overlays
}
```

Command types:

| Type | Usage |
|------|-------|
| `rect` | Cell backgrounds, cursor block, selection highlight |
| `text` | Glyph rendering at computed (x, y) position |
| `line` | Underline and strikethrough decorations |

Color computation uses a 256-entry palette built from the `Theme` (ANSI 0–15 from theme, 16–231 from the 6×6×6 color cube, 232–255 grayscale ramp), matching the web renderer's palette exactly.

## GestureHandler

[`GestureHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/GestureHandler.ts) translates touch events into terminal actions. It is initialized with `cellWidth` and `cellHeight` for pixel-to-cell coordinate mapping.

### GestureConfig

```ts
interface GestureConfig {
  onScroll?: (deltaRows: number) => void;
  onTap?: (row: number, col: number) => void;
  onDoubleTap?: (row: number, col: number) => void;
  onLongPress?: (row: number, col: number) => void;
  onPinch?: (scale: number) => void;
  onSelectionChange?: (sel: SelectionRange | null) => void;
}
```

## KeyboardHandler

[`KeyboardHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/KeyboardHandler.ts) translates React Native key events into VT escape sequences. It mirrors `@react-term/web`'s `InputHandler` key table exactly.

### Key Modifiers

```ts
interface KeyModifiers {
  ctrl: boolean;
  alt: boolean;
  shift: boolean;
  meta: boolean;
}
```

### Usage

Feed events from a hidden `TextInput`:

```ts
const keyboard = new KeyboardHandler((data) => {
  // Send to PTY
  onData(data);
});

// From TextInput onKeyPress
keyboard.handleKeyPress('ArrowUp', { ctrl: false, alt: false, shift: false, meta: false });

// From TextInput onChangeText (IME, paste)
keyboard.handleTextInput(text);
```

Supported special keys: Arrow keys, Enter, Backspace, Tab, Escape, Delete, Home, End, PageUp, PageDown, Insert, F1–F12. Ctrl+letter sends control characters (e.g. Ctrl+C → `\x03`). Alt+key adds an ESC prefix.

## TerminalSurface

[`TerminalSurface`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/TerminalSurface.tsx) is the low-level rendering surface that wraps a Skia Canvas and bridges the `RenderCommand[]` list to actual Skia draw calls. It is used internally by `NativeTerminal` but can be used standalone for custom rendering pipelines.

## TurboModule Interface

[`NativeTerminalCoreSpec`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/turbo-module/NativeTerminalCore.ts) defines a TurboModule interface for a future native implementation of the VT parser. Currently the parsing runs in JS; the spec is forward-looking for JSI-based performance optimization.
