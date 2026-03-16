## Monorepo Setup

```bash
git clone https://github.com/rahulpandita/react-term.git
cd react-term
pnpm install
```

Install the pre-commit hook (runs `lint-staged` before each commit):

```bash
git config core.hooksPath .githooks
```

## Package Structure

| Package | Path | Description |
|---------|------|-------------|
| `@react-term/core` | `packages/core/` | Cell grid, VT parser, buffer management |
| `@react-term/web` | `packages/web/` | Canvas 2D, WebGL2, workers, addons |
| `@react-term/react` | `packages/react/` | React components |
| `@react-term/native` | `packages/native/` | React Native components |
| `@react-term/demo` | `packages/demo/` | Demo app (local echo + PTY server) |
| `@react-term/bench` | `packages/bench/` | Parser unit benchmarks (vitest bench) |
| `@react-term/e2e-bench` | `packages/e2e-bench/` | End-to-end Playwright benchmarks |

## Common Commands

```bash
pnpm test          # Run all unit tests (vitest)
pnpm test:watch    # Watch mode
pnpm lint          # Lint all packages with Biome
pnpm lint:fix      # Lint and auto-fix
pnpm typecheck     # TypeScript type checking
pnpm dev           # Start demo app (local echo)
pnpm start         # Start demo app with PTY server
pnpm build         # Build all packages
```

## Running Tests

Tests use [vitest]((vitest.dev/redacted) and are co-located with source in `packages/*/src/**/*.test.ts`.

```bash
pnpm test
```

The vitest config ([`vitest.config.ts`](https://github.com/rahulpandita/react-term/blob/main/vitest.config.ts)) resolves `@react-term/core` and `@react-term/web` path aliases so cross-package imports work without building first.

To run tests for a single package:

```bash
pnpm --filter `@react-term/core` test
```

## Benchmarking

Two benchmark packages measure different levels of performance:

### Unit benchmarks (`@react-term/bench`)

Parser benchmarks via `vitest bench`. Includes vtebench-compatible scenarios (dense cells, light cells, Unicode, cursor motion, scrolling):

```bash
pnpm --filter `@react-term/bench` bench
```

Slow scroll-region scenarios (2–4 s/iteration) are exported separately as `slowScenarios` for local profiling.

### End-to-end benchmarks (`@react-term/e2e-bench`)

Playwright benchmarks that drive a Vite dev server and compare react-term against xterm.js across multiple scenarios. Results are written as JSON to `packages/e2e-bench/results/`:

```bash
pnpm --filter `@react-term/e2e-bench` bench
```

A CI workflow (`.github/workflows/benchmark.yml`) runs both suites in parallel and posts a throughput summary table to the GitHub Actions run page.

## Code Style

The project uses [Biome]((biomejs.dev/redacted) for formatting and linting (`biome.json`). Biome runs on every commit via `lint-staged` and on every PR via CI.

```bash
pnpm lint          # Check
pnpm lint:fix      # Fix
```

## CI Pipeline

The CI workflow (`.github/workflows/ci.yml`) runs on every pull request and push to `main`:

1. Install dependencies (`pnpm install`)
2. Type-check (`pnpm typecheck`)
3. Lint with Biome (`pnpm lint`)
4. Run the full test suite (`pnpm test`)

## Agentic Workflows

- **Daily Documentation Updater** — runs every 24 hours, scans merged PRs, and opens draft PRs to keep documentation up to date
- **Agentic Wiki Writer** — generates GitHub wiki pages from source code using the template in `.github/agentic-wiki/PAGES.md`; triggered on PR merge or via workflow dispatch
- **Daily Test Improver** — runs daily to improve test coverage; can also be triggered with `/test-assist (instructions)` in a PR comment
