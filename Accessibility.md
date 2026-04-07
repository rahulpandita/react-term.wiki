react-term maintains a parallel DOM alongside the canvas that exposes terminal content to screen readers and assistive technologies via ARIA.

Source: [`packages/web/src/accessibility.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts)

## AccessibilityManager

`AccessibilityManager` constructs and updates a hidden DOM tree that mirrors the terminal's visible rows.

### Structure

```
(div role="grid" aria-label="Terminal" class="a11y-terminal")
  (div role="row")  
    <span role="gridcell">row text content</span>
  (/div)
  ...
  (div role="log" aria-live="polite" /)  
(/div)
```

The container is absolutely positioned off-screen with `clip`, `opacity: 0`, and `pointer-events: none`, making it invisible but accessible to screen readers.

### Update throttling

Row updates are batched and flushed at **10 Hz** (every 100 ms) to avoid overwhelming screen readers with rapid terminal output:

- `schedule()` marks that a flush is needed
- `flush()` rebuilds the text content of changed rows using `extractRowText(grid, row)`
- New output lines are also posted to the `aria-live` region with `role="log"` so screen readers announce them

### Row text extraction

`extractRowText(grid, row)` reads the Unicode codepoints from a `CellGrid` row and returns a string, collapsing null-width cells and trimming trailing whitespace.

### Lifecycle

```ts
const a11y = new AccessibilityManager(container, grid, cols, rows);

// Call when terminal content changes:
a11y.schedule();

// Teardown:
a11y.dispose();
```

`AccessibilityManager` is created by `WebTerminal` on construction and disposed automatically when `WebTerminal.dispose()` is called.

## Browser Support

Any browser that supports `role="grid"` and `aria-live` regions is supported. The parallel DOM approach works independently of the rendering strategy — Canvas 2D, WebGL2, and OffscreenCanvas modes all produce the same accessible output.
