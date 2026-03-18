react-term is a pnpm monorepo. This guide covers local setup, the workspace structure, running tests, and contribution workflow.

## Setup

```bash
# Clone the repository
git clone https://github.com/rahulpandita/react-term.git
cd react-term

# Install all dependencies (pnpm workspaces)
pnpm install
```

## Workspace Structure

| Package | Path | Description |
|---------|------|-------------|
| `@react-term/core` | `packages/core/` | Cell grid, VT parser, buffer management |
| `@react-term/web` | `packages/web/` | Canvas 2D, WebGL2, workers, addons |
| `@react-term/react` | `packages/react/` | React components |
| `@react-term/native` | `packages/native/` | React Native components |
| `@react-term/demo` | `packages/demo/` | Local development demo |
| `@react-term/bench` | `packages/bench/` | Parser micro-benchmarks (vitest bench) |
| `@react-term/e2e-bench` | `packages/e2e-bench/` | End-to-end Playwright benchmarks |

## Common Commands

```bash
pnpm test          # Run full test suite (vitest)
pnpm lint          # Lint all packages with Biome
pnpm lint:fix      # Lint and auto-fix
pnpm typecheck     # TypeScript type checking
pnpm dev           # Start demo server (local echo)
pnpm start         # Start demo with PTY server
```

### Running tests for a single package

```bash
pnpm --filter `@react-term/core` test
pnpm --filter `@react-term/web` test
```

### Benchmarks

```bash
# Parser micro-benchmarks
pnpm --filter `@react-term/bench` bench

# End-to-end Playwright benchmarks
pnpm --filter `@react-term/e2e-bench` bench
```

## Test Layout

Tests live alongside source files at `packages/*/src/__tests__/`:

```
packages/
  core/src/__tests__/
    cell-grid.test.ts
    buffer.test.ts
    parser.test.ts      ← VTParser unit tests (939+ assertions)
  web/src/__tests__/
    renderer.test.ts
    worker-bridge.test.ts
    accessibility.test.ts
    ...
  react/src/__tests__/
    terminal.test.ts
  native/src/__tests__/
    ...
```

Vitest is configured in [`vitest.config.ts`](https://github.com/rahulpandita/react-term/blob/main/vitest.config.ts) with path aliases for `@react-term/core` and `@react-term/web`.

## Adding Tests

Follow existing patterns in `packages/*/src/__tests__/`. Each test file imports directly from the package source (no compiled output required — vitest resolves aliases via `vitest.config.ts`).

```ts
import { VTParser, BufferSet } from '`@react-term/core`';
import { describe, it, expect } from 'vitest';

describe('MyFeature', () => {
  it('does the right thing', () => {
    const bufferSet = new BufferSet(80, 24);
    const parser = new VTParser(bufferSet);
    // ...
  });
});
```

## Code Style

react-term uses [Biome]((biomejs.dev/redacted) for formatting and linting. Configuration is in [`biome.json`](https://github.com/rahulpandita/react-term/blob/main/biome.json).

- Run `pnpm lint:fix` before committing
- A pre-commit hook (`.githooks/pre-commit`) runs `lint-staged` automatically — install once with `git config core.hooksPath .githooks`

## CI Pipeline

The CI workflow (`.github/workflows/ci.yml`) runs on every pull request and push to `main`:

1. `pnpm install`
2. `pnpm typecheck`
3. `pnpm lint`
4. `pnpm test`

A separate benchmark CI workflow (`.github/workflows/benchmark.yml`) runs both benchmark suites in parallel and posts a throughput summary to the Actions run.

## Agentic Workflows

This repository uses automated AI workflows:

- **Daily Test Improver** — discovers untested code paths and opens draft PRs with new unit tests. Trigger on-demand via `/test-assist (instructions)` comment.
- **Daily Feature Improver** — implements terminal protocol features test-first (OSC sequences, DCS, etc.). Trigger on-demand via `/feature-assist (instructions)` comment. Tracks progress in the [Terminal Protocol Support Matrix](https://github.com/rahulpandita/react-term/issues/26).
- **Agentic Wiki Writer** — generates this wiki from source code on each PR merge.
