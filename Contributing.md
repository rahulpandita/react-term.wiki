## Getting Started

```sh
git clone https://github.com/rahulpandita/react-term.git
cd react-term
pnpm install
pnpm typecheck        # type-check all packages
pnpm dev              # demo app with local echo
pnpm start            # demo app with PTY server
```

## Workspace Structure

| Directory | Contents |
|-----------|----------|
| `packages/core/` | Cell grid (SAB), VT parser, buffer management |
| `packages/web/` | Canvas 2D, WebGL2 renderers, Web Workers, addons |
| `packages/react/` | `Terminal` and `TerminalPane` React components |
| `packages/native/` | React Native component, Skia renderer, gesture/keyboard input |
| `packages/demo/` | Demo application |
| `packages/bench/` | Parser benchmarks (vitest bench) |
| `packages/e2e-bench/` | End-to-end Playwright benchmarks |

## Running Tests

```sh
# All packages
pnpm test

# Single package
pnpm --filter `@react-term/core` test
pnpm --filter `@react-term/web` test
```

Tests live alongside source files in each package directory. The vitest configuration is at [`vitest.config.ts`](https://github.com/rahulpandita/react-term/blob/main/vitest.config.ts).

## Code Style

react-term uses [Biome]((biomejs.dev/redacted) for formatting and linting, and TypeScript strict mode for type checking.

```sh
pnpm lint          # check for lint errors
pnpm lint:fix      # auto-fix lint errors
pnpm typecheck     # run tsc --noEmit across all packages
```

Install the pre-commit hook (runs lint-staged on staged files):

```sh
git config core.hooksPath .githooks
```

### Rules

- No `any` (TypeScript strict mode)
- Biome formatting is enforced — run `pnpm lint:fix` before committing
- Tests are required for new public APIs

## CI Pipeline

Every pull request runs:

1. `pnpm install`
2. `pnpm typecheck`
3. `pnpm lint`
4. `pnpm test`

A separate benchmark CI job runs both unit benchmarks (`@react-term/bench`) and end-to-end benchmarks (`@react-term/e2e-bench`) and posts a throughput comparison summary to the PR.

## Benchmarking

```sh
# Parser unit benchmarks
pnpm --filter `@react-term/bench` bench

# End-to-end benchmarks vs xterm.js
pnpm --filter `@react-term/e2e-bench` bench
```

Benchmark results are committed to `packages/bench/results/` and `packages/e2e-bench/results/` so regressions are visible in diffs.
