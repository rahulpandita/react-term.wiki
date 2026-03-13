## Repository Setup

react-term is a **pnpm monorepo** managed with pnpm workspaces.

```bash
# Clone
git clone https://github.com/rahulpandita/react-term.git
cd react-term

# Install dependencies
pnpm install
```

> **Note:** The `prepare` script (`git config core.hooksPath .githooks`) installs a pre-commit hook that runs `biome check` via `lint-staged` on staged TypeScript files.

## Package Structure

| Package | Path | Description |
|---------|------|-------------|
| `@react-term/core` | [`packages/core/`](https://github.com/rahulpandita/react-term/tree/main/packages/core) | CellGrid, VTParser, Buffer — no DOM dependency |
| `@react-term/web` | [`packages/web/`](https://github.com/rahulpandita/react-term/tree/main/packages/web) | WebTerminal, renderers, workers, addons |
| `@react-term/react` | [`packages/react/`](https://github.com/rahulpandita/react-term/tree/main/packages/react) | React Terminal and TerminalPane components |
| `@react-term/native` | [`packages/native/`](https://github.com/rahulpandita/react-term/tree/main/packages/native) | React Native, Skia renderer, touch/keyboard input |
| `@react-term/demo` | [`packages/demo/`](https://github.com/rahulpandita/react-term/tree/main/packages/demo) | Vite demo app with local echo and PTY server |

## Available Scripts

| Script | Command | Description |
|--------|---------|-------------|
| `pnpm test` | `vitest run` | Run all tests once |
| `pnpm test:watch` | `vitest` | Run tests in watch mode |
| `pnpm dev` | demo dev server | Start demo with local echo |
| `pnpm start` | demo + PTY server | Start demo with a real PTY (requires `node-pty`) |
| `pnpm build` | pnpm -r build | Build all packages |
| `pnpm lint` | `biome check packages/` | Lint all TypeScript source files |
| `pnpm lint:fix` | `biome check --write packages/` | Auto-fix lint issues |
| `pnpm typecheck` | `tsc -b` | Type-check all packages |

## Tests

Tests use [Vitest]((vitest.dev/redacted) with `jsdom` as the test environment. Test files live in `packages/*/src/__tests__/` and are matched by the glob `packages/*/src/**/*.test.ts`.

```bash
# Run all tests
pnpm test

# Run tests in watch mode
pnpm test:watch

# Run tests for a single package
pnpm --filter `@react-term/core` test
```

The [`vitest.config.ts`](https://github.com/rahulpandita/react-term/blob/main/vitest.config.ts) at the root configures path aliases so tests import `@react-term/core` and `@react-term/web` from their TypeScript source directly (no build step required for testing).

## Code Style

react-term uses [Biome]((biomejs.dev/redacted) for linting and formatting:

- **Indent style**: 2 spaces
- **Line width**: 100 characters
- **Quotes**: double quotes for strings
- **Rules**: `noUnusedVariables`, `noUnusedImports`, `noNonNullAssertion` are errors

Biome runs automatically on staged files via the pre-commit hook. Run it manually:

```bash
pnpm lint        # Check
pnpm lint:fix    # Auto-fix
```

Configuration is in [`biome.json`](https://github.com/rahulpandita/react-term/blob/main/biome.json).

## CI Pipeline

The GitHub Actions workflow (`.github/workflows/ci.yml`) runs on every pull request and push to `main`:

| Job | Command |
|-----|----------|
| Lint | `pnpm lint` |
| Typecheck | `pnpm typecheck` |
| Test | `pnpm test` |

All three jobs must pass before a PR can be merged.

## Adding Tests

1. Create `packages/(pkg)/src/__tests__/(feature).test.ts`
2. Import from relative paths or the aliased package name
3. Use Vitest's `describe` / `it` / `expect` API
4. Run `pnpm test` to verify

```ts
import { describe, it, expect } from 'vitest';
import { CellGrid } from '../cell-grid.js';

describe('CellGrid', () => {
  it('stores and retrieves a codepoint', () => {
    const grid = new CellGrid(80, 24);
    grid.setCell(0, 0, 0x41, 7, 0, 0);
    expect(grid.getCodepoint(0, 0)).toBe(0x41);
  });
});
```
