## Development Setup

react-term uses [pnpm]((pnpm.io/redacted)) workspaces.

```bash
git clone https://github.com/rahulpandita/react-term.git
cd react-term
pnpm install
```

## Package Structure

| Package | Path | Description |
|---------|------|-------------|
| `@react-term/core` | `packages/core/` | Cell grid, VT parser, buffer management |
| `@react-term/web` | `packages/web/` | Renderers, workers, addons, input handling |
| `@react-term/react` | `packages/react/` | React components |
| `@react-term/native` | `packages/native/` | React Native components |
| `@react-term/bench` | `packages/bench/` | Parser microbenchmarks |
| `@react-term/e2e-bench` | `packages/e2e-bench/` | End-to-end Playwright benchmarks |
| demo | `packages/demo/` | Local development demo app |

## Common Commands

```bash
pnpm test          # Run all tests (vitest)
pnpm lint          # Lint all packages (Biome)
pnpm lint:fix      # Lint and auto-fix
pnpm typecheck     # TypeScript type checking
pnpm dev           # Start demo (local echo)
pnpm start         # Start demo with PTY server
```

## Tests

Tests use [vitest]((vitest.dev/redacted)) and are colocated with source files:

```
packages/
  core/src/
    parser/
      index.ts          ← source
      index.test.ts     ← tests
    cell-grid.ts
    cell-grid.test.ts
  web/src/
    renderer.ts
    renderer.test.ts
```

The root [`vitest.config.ts`](https://github.com/rahulpandita/react-term/blob/main/vitest.config.ts) includes all `packages/*/src/**/*.test.ts` files and sets up path aliases for `@react-term/core` and `@react-term/web`.

Run a single package's tests:

```bash
pnpm --filter `@react-term/core` test
```

## Code Style

react-term uses [Biome]((biomejs.dev/redacted)) for formatting and linting. Configuration is in [`biome.json`](https://github.com/rahulpandita/react-term/blob/main/biome.json).

A pre-commit hook runs `lint-staged` before every commit. Install it once:

```bash
git config core.hooksPath .githooks
```

## CI Pipeline

The CI workflow (`.github/workflows/ci.yml`) runs on every pull request and push to `main`:

1. Install dependencies
2. TypeScript type check (`pnpm typecheck`)
3. Lint with Biome (`pnpm lint`)
4. Run the full test suite (`pnpm test`)

## Benchmarks

**`@react-term/bench`** — parser microbenchmarks via `vitest bench`. Includes vtebench-compatible scenarios (dense cells, light cells, Unicode, cursor motion, scrolling):

```bash
pnpm --filter `@react-term/bench` bench
```

**`@react-term/e2e-bench`** — end-to-end Playwright benchmarks comparing react-term against xterm.js. Results are written as JSON to `packages/e2e-bench/results/`:

```bash
pnpm --filter `@react-term/e2e-bench` bench
```

A benchmark CI workflow runs both suites in parallel and posts a throughput summary to the GitHub Actions run page.

## Agentic Workflows

This repository uses several automated workflows:

| Workflow | Trigger | Purpose |
|----------|---------|--------|
| Daily Documentation Updater | Daily / PR merge | Scans merged PRs and opens draft PRs to keep README up to date |
| Agentic Wiki Writer | PR merge / manual | Generates GitHub wiki pages from source using `.github/agentic-wiki/PAGES.md` |
| Daily Test Improver | Daily / `/test-assist` comment | Improves test coverage; opens draft PRs with new unit tests |
| Daily Feature Improver | Daily / `/feature-assist` comment | Implements terminal protocol features (OSC sequences, Kitty keyboard, etc.) |
