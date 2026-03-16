react-term provides screen reader support through a parallel ARIA DOM maintained alongside the canvas-based rendering.

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) creates an off-screen accessibility tree that mirrors the terminal's `CellGrid` content.

### Structure

Two elements are appended to the terminal's container:

1. **Tree container** (`role="grid"`, `aria-label="Terminal output"`, `aria-readonly="true"`) — contains one `role="row"` element per terminal row, each with `aria-posinset` and `aria-setsize` attributes
2. **Live region** (`role="log"`, `aria-live="polite"`, `aria-relevant="additions"`) — used for announcements such as bell events and new output

Both elements are positioned off-screen using CSS clip techniques (`clip-path: inset(50%)`, `clip: rect(0 0 0 0)`) so they remain accessible to screen readers but invisible and non-interactive to sighted users.

### Update Throttling

Updates are throttled to **10 Hz** (every 100 ms) to avoid excessive CPU usage during high-throughput output. The `update()` method is safe to call on every render frame:

```ts
// Called by WebTerminal after each flush from the parser
accessibilityManager.update();
```

If another update is requested while a throttle timer is pending, the request is remembered and applied after the timer fires.

### Row Text Extraction

```ts
import { extractRowText } from '`@react-term/web`/accessibility';

const text = extractRowText(grid, row);
// Returns trimmed text content of the row
```

Trailing whitespace is trimmed before writing to the ARIA row element, producing cleaner output for screen readers.

### Lifecycle

```ts
// Instantiated by WebTerminal
const manager = new AccessibilityManager(container, grid, rows, cols);

// Called after terminal resize
manager.setGrid(newGrid, newRows, newCols);

// Called for priority announcements (e.g. bell)
manager.announce('Bell', 'assertive');

// Called on terminal dispose
manager.dispose();
```

`setGrid()` rebuilds row elements when the count changes and updates `aria-posinset` / `aria-setsize` attributes to match the new dimensions.

## ARIA Roles Reference

| Element | Role | Key Attributes |
|---------|------|----------------|
| Tree container | `grid` | `aria-label="Terminal output"`, `aria-readonly="true"` |
| Row elements | `row` | `aria-posinset`, `aria-setsize` |
| Live region | `log` | `aria-live="polite"`, `aria-relevant="additions"` |

> **Note:** The accessibility tree mirrors the current visible viewport, not scrollback. Screen readers read the visible 24 (or configured) rows.
