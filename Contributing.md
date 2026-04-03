react-term is a pnpm monorepo. This guide covers the development setup, workspace layout, testing, and code style.

## Prerequisites

- **Node.js** 18 or later
- **pnpm** 10 or later

```bash
npm install -g pnpm
```

## Setup

```bash
git clone https://github.com/rahulpandita/react-term.git
cd react-term
pnpm install
```

`pnpm install` installs all workspace dependencies and sets up the git hooks (`prepare` script runs `git config core.hooksPath .githooks`).

## Workspace Structure

```
react-term/
├── packages/
│   ├── core/     # `@next_term/core` — CellGrid, VTParser, buffer
│   ├── web/      # `@next_term/web` — renderers, workers, addons
│   ├── react/    # `@next_term/react` — React components
│   ├── native/   # `@next_term/native` — React Native components
│   └── demo/     # `@next_term/demo` — development demo app
├── vitest.config.ts
├── biome.json
├── tsconfig.base.json
└── pnpm-workspace.yaml
```

All packages are TypeScript-only (`.ts`/`.tsx` source, compiled to ESM).

## Development

**Run the demo app:**

```bash
pnpm dev          # Start demo (Vite dev server)
pnpm start        # Start demo + PTY server
```

**Type-check all packages:**

```bash
pnpm typecheck    # runs tsc -b
```

**Build all packages:**

```bash
pnpm build        # pnpm -r build
```

## Running Tests

Tests use [vitest]((vitest.dev/redacted) and run in a jsdom environment.

```bash
pnpm test         # Run all tests once
pnpm test:watch   # Run in watch mode
```

The vitest config (`vitest.config.ts`) includes all `packages/*/src/**/*.test.ts` files and sets up path aliases so `@next_term/core` and `@next_term/web` resolve to their source files directly (no build step required for tests).

### Test Layout

Tests live alongside source files in each package's `src/` directory:

```
packages/core/src/
  cell-grid.ts
  cell-grid.test.ts
  parser/
    index.ts
    index.test.ts
  buffer.ts
  buffer.test.ts
```

Each test file tests the module in the same directory. Test files import from `@next_term/core` and `@next_term/web` using the vitest path aliases.

## Adding Tests

1. Create a `*.test.ts` file next to the module you want to test.
2. Import the module using the `@next_term/*` alias.
3. Use vitest's `describe`, `it`, `expect` from `vitest`.

```ts
import { describe, it, expect } from 'vitest';
import { CellGrid } from '`@next_term/core`';

describe('CellGrid', () => {
  it('initializes with correct dimensions', () => {
    const grid = new CellGrid(80, 24);
    expect(grid.cols).toBe(80);
    expect(grid.rows).toBe(24);
  });
});
```

## Code Style

react-term uses [Biome]((biomejs.dev/redacted) for linting and formatting:

```bash
pnpm lint        # Check all packages
pnpm lint:fix    # Auto-fix issues
```

The configuration is in [`biome.json`](https://github.com/rahulpandita/react-term/blob/main/biome.json) at the repo root. Biome runs automatically on staged files via `lint-staged` (configured in `package.json`).

## CI Pipeline

CI runs on GitHub Actions:

- **Tests** — `pnpm test` across Node 18 and 20
- **Type check** — `pnpm typecheck`
- **Lint** — `pnpm lint`
- **Benchmarks** — parser throughput and E2E benchmarks on PR and main branch pushes
