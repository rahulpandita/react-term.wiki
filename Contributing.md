react-term is a TypeScript monorepo managed with **pnpm workspaces**. This guide covers local setup, running tests, and code style expectations.

## Setup

```bash
# Clone the repository
git clone https://github.com/rahulpandita/react-term.git
cd react-term

# Install dependencies
pnpm install

# Set up pre-commit hooks (optional)
git config core.hooksPath .githooks
```

## Package Structure

| Package | Path | Description |
|---------|------|-------------|
| `@next_term/core` | `packages/core/` | Cell grid, VT parser, buffer management |
| `@next_term/web` | `packages/web/` | Renderers, workers, addons |
| `@next_term/react` | `packages/react/` | React components |
| `@next_term/native` | `packages/native/` | React Native components |
| Demo | `packages/demo/` | Local echo demo app |
| Benchmarks | `packages/bench/` | Parser benchmarks |
| E2E Benchmarks | `packages/e2e-bench/` | End-to-end benchmarks vs xterm.js |

## Common Commands

```bash
pnpm test          # Run all tests (vitest)
pnpm test:watch    # Watch mode
pnpm dev           # Start demo (local echo)
pnpm start         # Start demo with PTY server
pnpm build         # Build all packages
pnpm lint          # Lint all packages (Biome)
pnpm lint:fix      # Auto-fix lint issues
pnpm typecheck     # TypeScript type checking
pnpm bench         # Parser benchmarks
```

## Running Tests

Tests use [vitest]((vitest.dev/redacted) with jsdom. The test configuration is in [`vitest.config.ts`](https://github.com/rahulpandita/react-term/blob/main/vitest.config.ts):

```bash
# Run all tests
pnpm test

# Run tests for a specific package
pnpm --filter `@next_term/core` test
pnpm --filter `@next_term/web` test

# Run in watch mode
pnpm test:watch
```

Test files follow the pattern `packages/*/src/**/*.test.ts`. Package aliases (`@next_term/core`, `@next_term/web`) are resolved to their source directories in the test environment.

## Adding Tests

Place new test files adjacent to the source they test:

```
packages/web/src/renderer.ts
packages/web/src/__tests__/renderer.test.ts
```

Import from the package alias directly — the vitest config resolves these to the source:

```ts
import { Canvas2DRenderer } from '`@next_term/web`';
import { CellGrid } from '`@next_term/core`';
```

## Code Style

react-term uses [Biome]((biomejs.dev/redacted) for formatting and linting (configured in [`biome.json`](https://github.com/rahulpandita/react-term/blob/main/biome.json)):

```bash
pnpm lint        # Check
pnpm lint:fix    # Auto-fix
```

Pre-commit hooks run `biome check --write` on staged `.ts` and `.tsx` files via `lint-staged`.

Key style expectations:
- TypeScript strict mode is enabled across all packages
- Prefer explicit types over inferred ones for public APIs
- Comments should explain *why*, not *what*
- No `console.log` in production code (use `console.warn` for degradation notices only)
