## Monorepo Setup

react-term uses [pnpm workspaces]((pnpm.io/redacted) Enable corepack (ships with Node.js 16+) and install
corepack enable
pnpm install
```

**Workspace packages:**

| Directory | Package | Purpose |
|-----------|---------|--------|
| `packages/core/` | `@next_term/core` | Cell grid, VT parser, buffer management |
| `packages/web/` | `@next_term/web` | Browser renderers, workers, addons |
| `packages/react/` | `@next_term/react` | React components |
| `packages/native/` | `@next_term/native` | React Native components |
| `packages/demo/` | `@next_term/demo` | Local echo demo app (Vite) |
| `packages/bench/` | `@next_term/bench` | Parser unit benchmarks (vitest bench) |
| `packages/e2e-bench/` | `@next_term/e2e-bench` | E2E Playwright benchmarks vs xterm.js |

## Common Commands

```bash
pnpm test          # Run all tests (vitest)
pnpm lint          # Lint all packages with Biome
pnpm lint:fix      # Lint and auto-fix
pnpm typecheck     # TypeScript type checking across all packages
pnpm dev           # Start the demo app (local echo, port 5173)
pnpm start         # Start the demo app with a PTY server
```

## Running Tests

Tests use [vitest]((vitest.dev/redacted) with the configuration in [`vitest.config.ts`](https://github.com/rahulpandita/react-term/blob/main/vitest.config.ts) at the repo root.

```bash
# Run all tests
pnpm test

# Run tests for a specific package
pnpm --filter `@next_term/core` test
pnpm --filter `@next_term/web` test

# Watch mode
pnpm test --watch

# Run benchmarks
pnpm --filter `@next_term/bench` bench
pnpm --filter `@next_term/e2e-bench` bench
```

Test files are colocated in `__tests__/` subdirectories within each package's `src/` directory.

## Adding Tests

1. Create a `.test.ts` file in the relevant `__tests__/` directory
2. Import from the package's source directly (not the published package)
3. Use vitest's `describe`, `it`, `expect` API
4. For parser tests, construct a `BufferSet` and `VTParser`, call `parser.write(...)`, then assert on `CellGrid` state

```ts
import { describe, it, expect } from 'vitest';
import { BufferSet, CellGrid, VTParser } from '../../src/index.js';

describe('VTParser SGR', () => {
  it('sets bold attribute', () => {
    const grid = new CellGrid(80, 24);
    const bufferSet = new BufferSet(grid, { cols: 80, rows: 24, scrollback: 0 });
    const parser = new VTParser(bufferSet);
    parser.write('\x1b[1mA');
    // assert cell at (0,0) has bold flag
  });
});
```

## Code Style

react-term uses [Biome]((biomejs.dev/redacted) for formatting and linting, configured in [`biome.json`](https://github.com/rahulpandita/react-term/blob/main/biome.json).

- TypeScript throughout — no `.js` source files
- ES modules with explicit `.js` extensions in import paths
- No default exports for classes/functions (named exports only)
- Comments only where clarification is genuinely needed

**Pre-commit hook** — install once with:

```bash
git config core.hooksPath .githooks
```

This runs `lint-staged` before each commit, auto-fixing any Biome issues.

## CI Pipeline

The CI workflow (`.github/workflows/ci.yml`) runs on every pull request and push to `main`:

1. `pnpm install`
2. `pnpm typecheck`
3. `pnpm lint`
4. `pnpm test`

A separate benchmark workflow (`.github/workflows/benchmark.yml`) runs parser and E2E benchmarks and posts a throughput summary table to the workflow run page.

## Agentic Workflows

This repository uses automated agentic workflows:

- **Daily Documentation Updater** — scans merged PRs daily and opens a draft PR to update docs
- **Agentic Wiki Writer** — generates GitHub wiki pages from source code using `.github/agentic-wiki/PAGES.md`
- **Daily Test Improver** — discovers untested code paths and opens draft PRs with new tests
- **Daily Feature Improver** — implements modern terminal protocol features incrementally using a test-first approach
