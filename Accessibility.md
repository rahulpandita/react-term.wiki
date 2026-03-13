react-term provides screen reader support via a parallel DOM approach, keeping an off-screen ARIA tree synchronized with the visible terminal content.

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) constructs and maintains an ARIA-annotated shadow DOM adjacent to the canvas element. It is instantiated by `WebTerminal` and updated after each render frame.

## ARIA Structure

The accessibility tree consists of two elements injected into the terminal container:

### Grid Container

A `(div)` with `role="grid"`, `aria-label="Terminal output"`, and `aria-readonly="true"` contains one child `(div)` per terminal row. Each row carries:

| Attribute | Value |
|-----------|-------|
| `role` | `row` |
| `aria-posinset` | Row number (1-based) |
| `aria-setsize` | Total row count |

Row elements are rebuilt when the terminal resizes. Row text content is updated only for dirty rows during each update cycle.

### Live Region

A separate `(div)` with `role="log"`, `aria-live="polite"`, and `aria-relevant="additions"` is used for announcements (e.g., bell, important output chunks). Up to 20 announcement `<span>` elements are retained; older entries are removed to prevent unbounded DOM growth.

## Off-Screen Placement

Both the grid container and live region are placed using a technique that keeps them accessible to screen readers while invisible to sighted users:

```css
position: absolute;
width: 1px;
height: 1px;
overflow: hidden;
opacity: 0;
pointer-events: none;
clip: rect(0 0 0 0);
clip-path: inset(50%);
white-space: nowrap;
```

This is preferred over `display: none` or `visibility: hidden`, both of which remove elements from the accessibility tree entirely.

## Update Throttling

Updates are throttled to **10 Hz** (100 ms interval) to prevent excessive CPU usage on fast-scrolling terminals. The throttle works as follows:

1. `update()` is called after each render frame.
2. If no timer is pending, `performUpdate()` runs immediately and a 100 ms timer starts.
3. If a timer is already pending, a flag is set. When the timer fires, if the flag is set, `update()` is called again.

This ensures at most one DOM update per 100 ms without dropping the final update.

## Row Text Extraction

The `extractRowText()` helper reads codepoints from a `CellGrid` row and assembles a string, replacing codepoints ≤ 0x20 (space and control characters) with a plain space. Trailing whitespace is trimmed for cleaner screen reader output:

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

## API

```ts
class AccessibilityManager {
  constructor(container: HTMLElement, grid: CellGrid, rows: number, cols: number)

  // Trigger a throttled update of dirty rows
  update(): void

  // Announce text to screen readers
  announce(text: string, priority?: 'polite' | 'assertive'): void

  // Rebuild row elements after resize
  setGrid(grid: CellGrid, rows: number, cols: number): void

  dispose(): void
}
```

## Enabling Accessibility

Accessibility support is built into `WebTerminal` and enabled automatically. No additional configuration is required. The manager is disposed when the terminal is disposed, removing both the grid container and live region from the DOM.
