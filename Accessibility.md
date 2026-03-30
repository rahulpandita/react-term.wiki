react-term provides screen reader support through a parallel accessibility DOM that mirrors the terminal's visible output. The implementation lives in [`packages/web/src/accessibility.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts).

## Architecture

`AccessibilityManager` creates and maintains two invisible DOM subtrees alongside the `(canvas)` element:

```mermaid
flowchart LR
  WM["WebTerminal"] --> AM["AccessibilityManager"]
  AM --> TC["treeContainer\ndiv[role=grid]"] & LR["liveRegion\ndiv[role=log]"]
  TC --> R0["div[role=row] row 0"] & R1["div[role=row] row 1"] & RN["..."] & RN2["div[role=row] row N"]
```

**Tree container** — a `div[role="grid"]` holding one `div[role="row"]` per terminal row. Each row element carries `aria-posinset` and `aria-setsize` attributes. It is positioned off-screen using `clip-path: inset(50%)` — invisible to sighted users but accessible to screen readers (unlike `display: none`).

**Live region** — a `div[role="log"]` with `aria-live="polite"` that accepts announcement strings. New `<span>` elements are appended for each announcement; the region is capped at 20 children to avoid unbounded growth.

## Update Throttling

`AccessibilityManager.update()` is safe to call on every render frame. It throttles DOM mutations to **10 Hz** (100 ms interval) using a `setTimeout` chain:

1. On the first call in a throttle window, `performUpdate()` runs immediately.
2. Further calls within the window set `updateScheduled = true`.
3. When the timeout fires, if `updateScheduled` is set, one more update is performed.

During `performUpdate()`, only **dirty rows** (`grid.isDirty(r)`) are synced. The `extractRowText` helper reads codepoints from the `CellGrid`, converts them to a string, and trims trailing whitespace before assigning to `el.textContent`.

## ARIA Attributes

| Element | Role | Attributes |
|---------|------|------------|
| Tree container | `grid` | `aria-label="Terminal output"`, `aria-readonly="true"` |
| Row elements | `row` | `aria-posinset="N"`, `aria-setsize="totalRows"` |
| Live region | `log` | `aria-live="polite"` or `"assertive"`, `aria-relevant="additions"` |

## API

```ts
const am = new AccessibilityManager(container, grid, rows, cols);

// Called automatically by WebTerminal on each render frame
am.update();

// Send an announcement to screen readers
am.announce('Bell', 'assertive');

// After resize — rebuilds row elements to match new dimensions
am.setGrid(newGrid, newRows, newCols);

// Clean up DOM
am.dispose();
```

## extractRowText

The exported `extractRowText` helper reads one row from a `CellGrid` into a plain string:

```ts
import { extractRowText } from '`@react-term/web`';

const text = extractRowText(grid, rowIndex);
// Trailing whitespace trimmed; non-printable codepoints rendered as space
```

The same function is used internally by `SearchAddon` and `WebLinksAddon` to extract row text for search and link detection.
