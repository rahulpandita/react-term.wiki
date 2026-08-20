react-term is a pnpm monorepo. All packages live under `packages/` and share a single `node_modules` tree.

## Setup

```bash
git clone https://github.com/rahulpandita/react-term.git
cd react-term
pnpm install
```

## Workspace Structure

| Directory | Package | Description |
|-----------|---------|-------------|
| [`packages/core`](https://github.com/rahulpandita/react-term/tree/main/packages/core) | `@next_term/core` | Cell grid, VT parser, buffer management, Unicode utilities |
| [`packages/web`](https://github.com/rahulpandita/react-term/tree/main/packages/web) | `@next_term/web` | WebTerminal, renderers, workers, addons |
| [`packages/react`](https://github.com/rahulpandita/react-term/tree/main/packages/react) | `@next_term/react` | React components |
| [`packages/native`](https://github.com/rahulpandita/react-term/tree/main/packages/native) | `@next_term/native` | React Native components |
| `packages/demo` | — | Development demo app |

## Common Commands

```bash
pnpm test           # Run all tests with Vitest
pnpm test:watch     # Watch mode
pnpm dev            # Start the demo and comparison apps
pnpm build          # Build all packages
pnpm lint           # Biome lint check
pnpm lint:fix       # Auto-fix lint issues
pnpm typecheck      # tsc --noEmit across all packages
pnpm bench          # Run benchmarks
```

## Tests

Tests live alongside source files as `*.test.ts` in `packages/*/src/__tests__/`. [Vitest](https://github.com/rahulpandita/react-term/blob/main/vitest.config.ts) is configured to include all `packages/*/src/**/*.test.ts` files.

Path aliases:
- `@next_term/core` → `packages/core/src/index.ts`
- `@next_term/web` → `packages/web/src/index.ts`

To add tests, create a `*.test.ts` file in the appropriate `__tests__/` directory and import via the package alias (e.g., `import { wcwidth } from '@next_term/core'`).

## Code Style

Formatting and linting are enforced by [Biome](https://biomejs.dev/), configured in [`biome.json`](https://github.com/rahulpandita/react-term/blob/main/biome.json). Biome runs automatically on staged files via lint-staged.

- TypeScript strict mode; all public APIs must be typed.
- Comments only where the code is non-obvious.
- Performance-sensitive paths (parser, renderers) should include benchmark verification before and after changes (see the `bench` script).
- Tests should cover edge cases explicitly — see [`wcwidth.test.ts`](https://github.com/rahulpandita/react-term/tree/main/packages/core/src/__tests__) and `parser-edge-cases.test.ts` for examples.
