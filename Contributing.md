## Repository Setup

react-term is a [pnpm]((pnpm.io/redacted)) monorepo. Install pnpm if you don't have it:

```bash
npm install -g pnpm
```

Then clone and install:

```bash
git clone https://github.com/rahulpandita/react-term.git
cd react-term
pnpm install
```

## Workspace Structure

| Package | Path | Description |
|---------|------|-------------|
| `@react-term/core` | [`packages/core/`](https://github.com/rahulpandita/react-term/tree/main/packages/core) | CellGrid, VTParser, Buffer — platform-agnostic core |
| `@react-term/web` | [`packages/web/`](https://github.com/rahulpandita/react-term/tree/main/packages/web) | WebTerminal, renderers, workers, addons |
| `@react-term/react` | [`packages/react/`](https://github.com/rahulpandita/react-term/tree/main/packages/react) | Terminal and TerminalPane React components |
| `@react-term/native` | [`packages/native/`](https://github.com/rahulpandita/react-term/tree/main/packages/native) | NativeTerminal, SkiaRenderer, gesture/keyboard |
| `@react-term/demo` | [`packages/demo/`](https://github.com/rahulpandita/react-term/tree/main/packages/demo) | Vite demo app (local echo + optional PTY) |

## Running Tests

```bash
pnpm test          # Run all tests once (vitest run)
pnpm test:watch    # Re-run on file changes (vitest)
```

Tests are discovered by the pattern `packages/*/src/**/*.test.ts` (configured in [`vitest.config.ts`](https://github.com/rahulpandita/react-term/blob/main/vitest.config.ts)).

The `@react-term/core` and `@react-term/web` package aliases are resolved directly from source via the `resolve.alias` config, so no build step is required before running tests.

## Test Layout

| Package | Test files |
|---------|------------|
| `@react-term/core` | `packages/core/src/__tests__/` — parser, buffer, cell-grid, SGR compatibility, xterm/ghostty compat, e2e, integration |
| `@react-term/web` | `packages/web/src/__tests__/` — renderer, WebGL renderer, worker bridge, render bridge, input handler, fit/fit-addon, search addon, web-links addon, accessibility, keyboard compat, shared context, integration |
| `@react-term/native` | `packages/native/src/__tests__/` — Skia renderer, gesture handler, keyboard handler |

## Running the Demo

```bash
pnpm dev     # Start Vite dev server (local echo — no PTY required)
pnpm start   # Start demo with a real PTY server (requires node-pty)
```

The demo lives in [`packages/demo/`](https://github.com/rahulpandita/react-term/tree/main/packages/demo) and uses Vite.

## Adding Tests

- Place test files alongside source code in `src/__tests__/` within the relevant package.
- Follow the `*.test.ts` naming convention.
- Use `vitest` APIs (`describe`, `it`/`test`, `expect`, `vi`).
- The test environment uses `jsdom` for DOM APIs (browser globals like `SharedArrayBuffer`, `OffscreenCanvas`, and `Worker` are mocked where needed).

## Code Style

- **TypeScript** — strict mode; avoid `any`.
- **Modules** — use `.js` extensions in import paths (ES module interop).
- **Comments** — only comment code that needs clarification; avoid redundant comments.
- **No build step required** — the vitest alias config resolves packages from source directly.
- **Dependencies** — `@react-term/core` must have zero runtime dependencies; keep it platform-agnostic.
