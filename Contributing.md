Contributions are welcome. This document covers monorepo setup, the development workflow, testing, and code style.

## Monorepo Structure

```
react-term/
├── packages/
│   ├── core/       — `@react-term/core`  (cell grid, VT parser, buffer)
│   ├── web/        — `@react-term/web`   (renderers, workers, addons)
│   ├── react/      — `@react-term/react` (React components)
│   └── native/     — `@react-term/native` (React Native, Skia)
├── pnpm-workspace.yaml
├── package.json
├── tsconfig.base.json
├── biome.json
└── vitest.config.ts
```

Each package has its own `package.json`, `tsconfig.json`, `src/`, and `tests/` directories.

## Setup

```bash
# Install pnpm if needed
npm install -g pnpm

# Clone and install
git clone https://github.com/rahulpandita/react-term.git
cd react-term
pnpm install
```

Workspace symlinks are set up automatically by pnpm. You can import `@react-term/core` in `packages/web` without publishing.

## Development

```bash
# Start the demo app with hot-reload
pnpm dev

# Build all packages
pnpm build

# Run all tests
pnpm test

# Run tests for a specific package
cd packages/core && pnpm test
```

## Running Tests

Tests use [Vitest]((vitest.dev/redacted) configured at the repo root via [`vitest.config.ts`](https://github.com/rahulpandita/react-term/blob/main/vitest.config.ts).

```bash
# Run all tests once
pnpm test

# Watch mode
pnpm test --watch

# Coverage report
pnpm test --coverage
```

### Adding Tests

- Unit tests live in `packages/(name)/tests/`
- Name test files `*.test.ts` or `*.spec.ts`
- Use Vitest's `describe` / `it` / `expect` API
- `@react-term/core` tests do not need DOM globals; mark tests that require a browser environment with `@vitest-environment jsdom`

```ts
import { describe, it, expect } from 'vitest';
import { CellGrid } from '../src/cell-grid';

describe('CellGrid', () => {
  it('marks a row dirty after setCell', () => {
    const grid = new CellGrid(80, 24);
    grid.setCell(0, 0, 0x41, 0);
    expect(grid.isDirty(0)).toBe(true);
  });
});
```

## Code Style

This project uses [Biome]((biomejs.dev/redacted) for linting and formatting. Configuration is in [`biome.json`](https://github.com/rahulpandita/react-term/blob/main/biome.json).

```bash
# Check (lint + format check)
pnpx biome check .

# Fix auto-fixable issues
pnpx biome check --apply .
```

Key style conventions:

- TypeScript strict mode throughout
- No default exports except React components
- Prefer `const` and immutable patterns in hot paths
- Avoid allocations in the parser hot path (reuse buffers, use typed arrays)

## TypeScript

Root [`tsconfig.json`](https://github.com/rahulpandita/react-term/blob/main/tsconfig.json) extends [`tsconfig.base.json`](https://github.com/rahulpandita/react-term/blob/main/tsconfig.base.json). Each package's `tsconfig.json` extends the base.

Build references are used for incremental compilation:

```json
// packages/web/tsconfig.json
{
  "extends": "../../tsconfig.base.json",
  "references": [{ "path": "../core" }]
}
```

## CI Pipeline

CI runs on every pull request and push to `main`:

1. `pnpm install` — install dependencies
2. `pnpx biome check .` — lint and format check
3. `pnpm build` — compile all packages
4. `pnpm test` — run all tests

All checks must pass before merging.

## Pull Request Guidelines

- Target the `main` branch
- One logical change per PR
- Add or update tests for any behaviour change
- Update relevant wiki pages if the public API changes
- Pass all CI checks
