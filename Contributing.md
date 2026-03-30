## Repository Setup

```bash
git clone https://github.com/rahulpandita/react-term.git
cd react-term
pnpm install
```

The repository uses [pnpm workspaces]((pnpm.io/redacted) All packages live under `packages/`.

## Package Structure

| Package | Path | Purpose |
|---------|------|---------|
| `@react-term/core` | [`packages/core/`](https://github.com/rahulpandita/react-term/tree/main/packages/core) | VT parser, cell grid, buffer management |
| `@react-term/web` | [`packages/web/`](https://github.com/rahulpandita/react-term/tree/main/packages/web) | Canvas 2D/WebGL2 renderers, workers, addons |
| `@react-term/react` | [`packages/react/`](https://github.com/rahulpandita/react-term/tree/main/packages/react) | React components |
| `@react-term/native` | [`packages/native/`](https://github.com/rahulpandita/react-term/tree/main/packages/native) | React Native components |
| `@react-term/bench` | `packages/bench/` | Parser-level benchmarks (vitest bench) |
| `@react-term/e2e-bench` | `packages/e2e-bench/` | End-to-end Playwright benchmarks |

## pnpm Scripts

```bash
pnpm install          # Install all dependencies
pnpm test             # Run all unit tests (vitest)
pnpm lint             # Lint with Biome
pnpm lint:fix         # Lint and auto-fix
pnpm typecheck        # TypeScript type checking
pnpm dev              # Start demo (local echo, no PTY)
pnpm start            # Start demo with PTY server
```

## Running Tests

Tests use [vitest]((vitest.dev/redacted) configured in [`vitest.config.ts`](https://github.com/rahulpandita/react-term/blob/main/vitest.config.ts) at the repo root. Tests live alongside source files in `__tests__/` directories.

```bash
pnpm test                                   # All packages
pnpm --filter `@react-term/core` test         # Core only
pnpm --filter `@react-term/web` test          # Web only
```

When adding a new feature:

1. Write tests first in the appropriate `__tests__/` directory.
2. Run `pnpm test` to confirm they fail.
3. Implement the feature.
4. Run `pnpm test` again to confirm they pass.

## Code Style

[Biome]((biomejs.dev/redacted) enforces formatting and linting. Configuration is in [`biome.json`](https://github.com/rahulpandita/react-term/blob/main/biome.json).

```bash
pnpm lint        # Check
pnpm lint:fix    # Fix in place
```

A pre-commit hook runs `lint-staged` automatically. Install it once:

```bash
git config core.hooksPath .githooks
```

## CI Pipeline

The CI workflow (`.github/workflows/ci.yml`) runs on every pull request and push to `main`:

1. Install dependencies
2. TypeScript type check
3. Biome lint
4. Full test suite

## Benchmarks

**Parser benchmarks** — unit-level throughput via `vitest bench`. Includes vtebench-compatible scenarios for comparison with alacritty/vtebench:

```bash
pnpm --filter `@react-term/bench` bench
```

**End-to-end benchmarks** — Playwright-based, drives a Vite dev server and compares react-term against xterm.js:

```bash
pnpm --filter `@react-term/e2e-bench` bench
```

A benchmark CI workflow runs both suites in parallel and posts results to the GitHub Actions run page.

## Agentic Workflows

This repository uses several automated GitHub Copilot workflows:

- **Agentic Wiki Writer** — generates GitHub wiki pages from source code on PR merge
- **Daily Documentation Updater** — scans merged PRs and opens draft PRs to keep docs current
- **Daily Test Improver** — discovers untested code paths and opens draft PRs with new unit tests; also triggered by `/test-assist` comments
- **Daily Feature Improver** — implements new terminal protocol features using a test-first approach; also triggered by `/feature-assist` comments
