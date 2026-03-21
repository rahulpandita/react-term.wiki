react-term uses pnpm workspaces. All packages live under `packages/` and share a root `vitest` configuration and Biome linter.

## Setup

```bash
git clone https://github.com/rahulpandita/react-term.git
cd react-term
pnpm install
```

## Package Structure

| Directory | Package | Contents |
|-----------|---------|----------|
| [`packages/core`](https://github.com/rahulpandita/react-term/tree/main/packages/core) | `@react-term/core` | CellGrid, VTParser, Buffer, types |
| [`packages/web`](https://github.com/rahulpandita/react-term/tree/main/packages/web) | `@react-term/web` | WebTerminal, renderers, workers, addons |
| [`packages/react`](https://github.com/rahulpandita/react-term/tree/main/packages/react) | `@react-term/react` | Terminal, TerminalPane React components |
| [`packages/native`](https://github.com/rahulpandita/react-term/tree/main/packages/native) | `@react-term/native` | NativeTerminal, SkiaRenderer, input handlers |

## Scripts

Run from the repository root:

```bash
pnpm test          # Run all tests with vitest
pnpm lint          # Lint all packages with Biome
pnpm lint:fix      # Lint and auto-fix
pnpm typecheck     # TypeScript type checking
pnpm dev           # Start demo (local echo, no PTY server)
pnpm start         # Start demo with PTY server
```

## Tests

Tests use [vitest]((vitest.dev/redacted) with the configuration in [`vitest.config.ts`](https://github.com/rahulpandita/react-term/blob/main/vitest.config.ts).

The test pattern is `packages/*/src/**/*.test.ts`. Tests live in `packages/(pkg)/src/__tests__/` alongside source files.

```
packages/core/src/__tests__/
  parser.test.ts           # VTParser state machine, SGR, OSC callbacks
  cell-grid.test.ts        # CellGrid operations

packages/web/src/__tests__/
  renderer.test.ts
  webgl-renderer.test.ts
  worker-bridge.test.ts
  render-bridge.test.ts
  accessibility.test.ts
  search-addon.test.ts
  fit-addon.test.ts
  web-links-addon.test.ts
  integration.test.ts

packages/react/src/__tests__/
  Terminal.test.tsx
  TerminalPane.test.tsx

packages/native/src/__tests__/
  skia-renderer.test.ts
  gesture-handler.test.ts
  keyboard-handler.test.ts
```

Run a single package's tests:

```bash
pnpm --filter `@react-term/core` test
```

## Code Style

Linting and formatting use [Biome]((biomejs.dev/redacted) (`biome.json` in the repository root).

```bash
pnpm lint        # Check
pnpm lint:fix    # Fix automatically
```

Install the pre-commit hook once:

```bash
git config core.hooksPath .githooks
```

TypeScript strict mode is enabled via `tsconfig.base.json`.

## CI Pipeline

The CI workflow (`.github/workflows/ci.yml`) runs on every pull request and push to `main`:

1. Install dependencies with `pnpm install`
2. Type check with `pnpm typecheck`
3. Lint with `pnpm lint`
4. Run the full test suite with `pnpm test`

A benchmark CI workflow (`.github/workflows/benchmark.yml`) runs parser and end-to-end benchmarks and posts a throughput summary table to the Actions run page.

## Agentic Workflows

| Workflow | Trigger | Purpose |
|----------|---------|----------|
| Daily Documentation Updater | Daily / PR merge | Opens draft PRs to keep docs current |
| Agentic Wiki Writer | PR merge / manual | Generates GitHub wiki from `PAGES.md` |
| Daily Test Improver | Daily / `/test-assist` comment | Adds unit tests for untested code paths |
| Daily Feature Improver | Daily / `/feature-assist` comment | Incrementally adds terminal protocol features |
