react-term maintains a parallel off-screen DOM tree that mirrors the terminal content, enabling screen readers and other assistive technologies to access terminal output.

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) builds and maintains the accessibility tree. It is instantiated automatically by `WebTerminal` when a terminal is created.

## ARIA Structure

| Element | Role | Purpose |
|---------|------|----------|
| Container `(div)` | `grid` | Terminal grid container |
| Row `(div)` elements | `row` | One element per terminal row |
| Live region `(div)` | `log` + `aria-live="polite"` | Announces new output to screen readers |

The container is positioned off-screen using absolute positioning and `pointer-events: none` — it is visible to assistive technology but does not interfere with canvas rendering.

## Update Throttling

Updates are throttled to **10 Hz** (100 ms intervals) to avoid excessive CPU usage. When multiple writes arrive within a throttle window, the accessibility tree is updated once at the end of the window with the latest terminal state.

```ts
private static readonly THROTTLE_MS = 100;
```

## Row Text Extraction

`extractRowText(grid, row)` converts a row of `CellGrid` codepoints to a plain string, trimming trailing whitespace for cleaner screen reader output:

```ts
export function extractRowText(grid: CellGrid, row: number): string {
  const cols = grid.cols;
  let text = '';
  for (let col = 0; col < cols; col++) {
    const cp = grid.getCodepoint(row, col);
    text += cp > 0x20 ? String.fromCodePoint(cp) : ' ';
  }
  return text.replace(/\s+$/, '');
}
```

## Screen Reader Announcements

The ARIA live region (`aria-live="polite"`) receives the text content of newly written rows. Screen readers (NVDA, VoiceOver, Orca) announce new output without interrupting the user.

## Browser Compatibility

The parallel DOM approach is compatible with all modern screen readers and requires no special browser APIs beyond standard DOM. It does not depend on `SharedArrayBuffer` or `OffscreenCanvas` availability.
