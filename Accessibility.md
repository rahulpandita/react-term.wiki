react-term provides screen reader support through a parallel ARIA DOM that mirrors the terminal's visible content. This approach keeps the visual canvas layer unchanged while giving assistive technologies a navigable text representation.

## AccessibilityManager

**Source:** [`packages/web/src/accessibility.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts)

`AccessibilityManager` maintains an off-screen ARIA grid element that is accessible to screen readers but invisible to sighted users.

### DOM Structure

```html

(div role="grid" aria-label="Terminal output" aria-readonly="true")
  (div role="row" aria-posinset="1" aria-setsize="24")
    <span role="gridcell">text content of row 1…</span>
  (/div)
  
(/div)
```

The container uses `clip: rect(0 0 0 0)` and `clipPath: inset(50%)` rather than `display:none` or `visibility:hidden`. This renders the element invisible to sighted users while keeping it in the accessibility tree.

ARIA attributes on each row:
- `role="row"`
- `aria-posinset` — 1-based row index
- `aria-setsize` — total number of rows

### Throttled Updates

`update()` is called on every render frame but internally throttles DOM mutations to **10 Hz (100 ms)**. Only rows marked dirty in the `CellGrid` are updated, avoiding full redraws on every frame.

### Key Methods

| Method | Description |
|--------|-------------|
| `update()` | Called each render frame; applies throttled dirty-row updates |
| `setGrid(grid, rows, cols)` | Called on terminal resize to re-sync the ARIA grid |
| `dispose()` | Remove the ARIA container from the DOM |

`AccessibilityManager` is instantiated automatically by `WebTerminal` during initialization.

## Live Region

A `role="log"` element with `aria-live="polite"` is appended alongside the ARIA grid. It is used for programmatic announcements (e.g., connection status, bell events).

```ts
accessibilityManager.announce('Connected to server', 'polite');
accessibilityManager.announce('Session terminated', 'assertive');
```

The live region is capped at **20 child nodes** to prevent unbounded DOM growth. Oldest nodes are removed when the cap is exceeded.

## extractRowText Utility

```ts
extractRowText(grid: CellGrid, row: number): string
```

Extracts the plain text content of a single row from a `CellGrid`, trimming trailing whitespace. Used internally by `AccessibilityManager` to populate row elements.
