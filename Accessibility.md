react-term maintains a parallel, invisible DOM alongside the canvas that exposes terminal content to screen readers and assistive technologies.

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) builds and updates an ARIA grid that mirrors the visible terminal rows.

### Structure

```html
(div role="grid" aria-label="Terminal" style="position:absolute; clip:rect(0,0,0,0); opacity:0; pointer-events:none")
  (div role="row" aria-rowindex="1")row 1 text(/div)
  (div role="row" aria-rowindex="2")row 2 text(/div)
  ...
  (div role="log" aria-live="polite" aria-atomic="false")most recent output(/div)
(/div)
```

The container is positioned absolutely and clipped out of the visual viewport so it does not affect layout or interact with pointer events.

### Screen Reader Announcements

A live region (`role="log"`, `aria-live="polite"`) announces new terminal output. Updates are **throttled to 10 Hz** (100 ms minimum interval between flushes) to prevent screen readers from being overwhelmed during high-speed streaming.

`extractRowText(grid, row)` converts a row of cell codepoints to a string, trimming trailing spaces.

### Update Lifecycle

1. After each terminal flush the renderer calls `accessibilityManager.schedule()`
2. `schedule()` queues a microtask (or a 100 ms timeout) to call `flush()`
3. `flush()` rebuilds changed row elements and updates the live region with new content

### Usage

`AccessibilityManager` is created and owned by `WebTerminal`. It is activated when the terminal is attached to the DOM and disposed when the terminal is disposed. No configuration is required — it is always enabled.

```ts
// Internal usage in WebTerminal:
this.accessibilityManager = new AccessibilityManager(container);
// ...
this.accessibilityManager.schedule();
```

### ARIA Attributes Used

| Element | Role | Attribute | Value |
|---------|------|-----------|-------|
| Container | `grid` | `aria-label` | `"Terminal"` |
| Row | `row` | `aria-rowindex` | Row number (1-based) |
| Live region | `log` | `aria-live` | `"polite"` |
| Live region | — | `aria-atomic` | `"false"` |
