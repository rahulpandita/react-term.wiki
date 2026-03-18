react-term maintains a parallel DOM alongside the canvas so screen readers can traverse terminal output without intercepting canvas rendering.

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) is instantiated by `WebTerminal` when accessibility support is enabled.

### ARIA structure

```html

(div role="grid" aria-label="Terminal output" aria-readonly="true")
  (div role="row" aria-posinset="1" aria-setsize="24")line 1 text…(/div)
  (div role="row" aria-posinset="2" aria-setsize="24")line 2 text…(/div)
  
(/div)


(div role="log" aria-live="polite" aria-relevant="additions")(/div)
```

The container is positioned absolutely at the top-left of the terminal with `width: 1px; height: 1px; overflow: hidden; opacity: 0; clip: rect(0 0 0 0); clipPath: inset(50%)`. This keeps it off-screen for sighted users while remaining traversable by screen readers — unlike `display: none`, which hides content from all users including assistive technology.

### Text extraction

The `extractRowText(grid, row)` function reads each cell's codepoint from the `CellGrid` and trims trailing whitespace, producing clean text for each row element. It is exported from both `accessibility.ts` and the `SearchAddon` (the latter for search indexing).

### Update throttling

Updates to the accessibility tree are throttled to **10 Hz** (100 ms intervals). When `scheduleUpdate()` is called (on each terminal flush), a `setTimeout` fires at most once per 100 ms to sync all row text content. This prevents excessive CPU usage on high-throughput terminal output.

### Live region

The `aria-live="polite"` region is used for announcements that should be read asynchronously without interrupting the current screen reader speech. New output appended to this region will be announced when the user pauses.

## Screen Reader Behavior

With the grid/row ARIA structure:

- Screen readers announce row count via `aria-setsize`
- Users can navigate row-by-row with virtual cursor
- `aria-readonly="true"` signals that the grid is display-only (input goes through the canvas / hidden textarea, not this DOM)
- Live region announces new output lines in polite mode

## Accessibility in React Native

The `@react-term/native` package does not include a dedicated accessibility layer. Consumers should implement platform-specific accessibility using React Native's `accessible`, `accessibilityLabel`, and `accessibilityRole` props on the wrapping container, feeding content from `SkiaRenderer`'s `RenderCommand[]` output.
