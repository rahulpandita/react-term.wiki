The `@react-term/native` package provides React Native terminal components built on `@react-term/core`. It uses a declarative Skia rendering approach, a platform-agnostic gesture handler, and a VT-sequence keyboard handler.

Source: [`packages/native/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/native/src)

## Component and Class Overview

```mermaid
flowchart TD
  NT["NativeTerminal"] --> BS["BufferSet (`@react-term/core`)"]
  NT --> VT["VTParser (`@react-term/core`)"]
  NT --> SR["SkiaRenderer"]
  NT --> GH["GestureHandler (`@react-term/core`)"]
  NT --> KH["KeyboardHandler"]
  SR -->|RenderCommand[]| SC["Skia Canvas (react-native-skia)"]
  NT --> TS["TerminalSurface"]
```

## NativeTerminal

[`NativeTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/NativeTerminal.tsx) is the top-level React Native component. It manages the VT parsing loop, render loop (via `requestAnimationFrame`), and exposes an imperative ref.

Parsing runs synchronously on the JS thread (the same thread as the rest of the React Native JS runtime). On resize, a new `BufferSet` and `VTParser` are created.

### NativeTerminalProps

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | `80` | Terminal columns |
| `rows` | `number` | `24` | Terminal rows |
| `fontSize` | `number` | `14` | Font size in points |
| `fontFamily` | `string` | `'Menlo'` | Font family |
| `theme` | `Partial(Theme)` | VS Code Dark+ | Color theme |
| `scrollback` | `number` | `1000` | Max scrollback lines |
| `onData` | `(data: Uint8Array) => void` | — | Keystroke/input callback |
| `onResize` | `(size: {cols, rows}) => void` | — | Resize callback |
| `onRenderCommands` | `(commands: RenderCommand[]) => void` | — | Per-frame render commands for Skia Canvas |
| `style` | `Record(string, unknown)` | — | View style overrides |

### NativeTerminalHandle

| Method | Signature | Description |
|--------|-----------|-------------|
| `write` | `(data: string \| Uint8Array) => void` | Write bytes to the terminal |
| `resize` | `(cols: number, rows: number) => void` | Resize (creates new BufferSet + parser) |
| `focus` | `() => void` | Mark terminal as focused |
| `blur` | `() => void` | Mark terminal as blurred |

## TerminalSurface

[`TerminalSurface`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/TerminalSurface.tsx) is a thin wrapper that renders an `RCTView`-compatible element sized to the terminal's pixel dimensions. In production it would be replaced by a native Fabric component hosting a Metal/Vulkan GPU surface. Children (e.g. a Skia `(Canvas)`) are rendered inside it.

| Prop | Type | Description |
|------|------|-------------|
| `width` | `number` | Surface width in device-independent pixels |
| `height` | `number` | Surface height in device-independent pixels |
| `accessibilityLabel` | `string` | ARIA/VoiceOver label (default: `'Terminal'`) |
| `style` | `Record(string, unknown)` | Style overrides |
| `children` | `React.ReactNode` | Skia Canvas or other content |

## SkiaRenderer

[`SkiaRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/renderer/SkiaRenderer.ts) converts a `CellGrid` snapshot into a flat array of `RenderCommand` objects that a `@shopify/react-native-skia` `Canvas` can consume. This keeps all rendering logic pure TypeScript with no native dependencies, making it fully testable.

```ts
export interface RenderCommand {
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
  opacity?: number; // for selection overlay and cursor
}
```

The renderer builds a 256-color palette (matching the web renderer), resolves fg/bg colors including RGB values, and emits `'rect'` commands for backgrounds and `'text'` commands for each non-space character.

## GestureHandler

[`GestureHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/gesture-handler.ts) lives in `@react-term/core` and is re-exported from `@react-term/native`. It is platform-agnostic and handles all touch gesture translation with no React Native dependencies.

```ts
import { GestureHandler, GestureState } from '`@react-term/native`';
import type { GestureConfig } from '`@react-term/native`';

const handler = new GestureHandler(cellWidth, cellHeight, {
  onScroll: (deltaRows) => { /* scroll scrollback */ },
  onTap: (row, col) => { /* place cursor */ },
  onDoubleTap: (row, col) => { /* word selection */ },
  onLongPress: (row, col) => { /* enter selection mode */ },
  onPinch: (scale) => { /* adjust font size */ },
  onSelectionChange: (sel) => { /* update selection highlight */ },
});

// Feed gesture events:
handler.handlePan(translationX, translationY, velocityY, GestureState.ACTIVE);
handler.handleTap(x, y);
handler.handleLongPress(x, y);
handler.extendSelection(x, y); // during drag when selection is active
handler.handlePinch(scale, GestureState.END);
```

| Gesture | Behavior |
|---------|----------|
| Pan | Scrolls scrollback; fling physics based on release velocity |
| Tap | Triggers `onTap`; clears active selection |
| Double-tap | Triggers `onDoubleTap` (typically word selection) |
| Long press | Enters selection mode, initializes selection anchor |
| Pinch | Reports scale to `onPinch` (typically font size adjustment) |

## KeyboardHandler

[`KeyboardHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/KeyboardHandler.ts) translates React Native `TextInput` key events into VT escape sequences, matching the logic of `@react-term/web`'s `InputHandler`.

```ts
import { KeyboardHandler } from '`@react-term/native`';

const keyboard = new KeyboardHandler((data) => onData(data));

// From TextInput onKeyPress:
keyboard.handleKeyPress('ArrowUp', { ctrl: false, alt: false, shift: false, meta: false });

// From TextInput onChangeText (IME/paste):
keyboard.handleTextInput(text);

// Toggle application cursor keys mode (set by VTParser on DECCKM):
keyboard.setApplicationCursorKeys(true);
```

**Supported key sequences:** Enter, Backspace, Tab, Escape, Delete, Arrow keys (normal and application mode), Home, End, Page Up/Down, Insert, F1–F12, Ctrl+letter, Alt+key.

## TurboModule Interface

[`NativeTerminalCoreSpec`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/turbo-module/NativeTerminalCore.ts) defines the JSI TurboModule interface for a future native implementation of the VT parser. It is currently a placeholder that enables JSI-based interop when native modules are available.
