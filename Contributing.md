react-term uses a **pnpm monorepo** with [Biome]((biomejs.dev/redacted) for linting/formatting and [Vitest]((vitest.dev/redacted) for testing.

## Setup

```sh
git clone https://github.com/rahulpandita/react-term.git
cd react-term
pnpm install

# Optional: install pre-commit hooks
git config core.hooksPath .githooks
```

## Workspace Structure

| Directory | Package | Contents |
|-----------|---------|----------|
| `packages/core/` | `@next_term/core` | CellGrid, VTParser, Buffer, types |
| `packages/web/` | `@next_term/web` | WebTerminal, renderers, workers, addons |
| `packages/react/` | `@next_term/react` | `(Terminal)` and `(TerminalPane)` components |
| `packages/native/` | `@next_term/native` | React Native components and Skia renderer |
| `packages/demo/` | `@next_term/demo` | Local echo demo app |
| `packages/comparison/` | `@next_term/comparison` | Benchmark comparison app (react-term vs xterm.js) |

## Scripts

Run from the repository root:

| Script | Command | Description |
|--------|---------|-------------|
| Test | `pnpm test` | Run all tests with Vitest |
| Test (watch) | `pnpm test:watch` | Run tests in watch mode |
| Lint | `pnpm lint` | Check all TypeScript files with Biome |
| Lint fix | `pnpm lint:fix` | Auto-fix lint issues |
| Type check | `pnpm typecheck` | TypeScript type check across all packages |
| Build | `pnpm build` | Build all packages |
| Demo | `pnpm dev` | Start demo with local echo (no PTY) |
| Demo (PTY) | `pnpm start` | Start demo with a real PTY server |
| Benchmark | `pnpm bench` | Run parser benchmarks |
| Comparison | `pnpm --filter `@next_term/comparison` dev` | Start the react-term vs xterm.js comparison app |

## Tests

Tests live alongside source files at `packages/*/src/**/*.test.ts`. The Vitest configuration resolves package aliases:

```ts
// vitest.config.ts
{
  resolve: {
    alias: {
      '`@next_term/core`': 'packages/core/src/index.ts',
      '`@next_term/web`': 'packages/web/src/index.ts',
    }
  },
  include: ['packages/*/src/**/*.test.ts']
}
```

To run tests for a single package:

```sh
pnpm --filter `@next_term/core` test
```

## Code Style

- **Formatter and linter**: [Biome]((biomejs.dev/redacted) — configuration in [`biome.json`](https://github.com/rahulpandita/react-term/blob/main/biome.json)
- **Language**: TypeScript throughout; all public APIs are typed
- **Imports**: Use package aliases (`@next_term/core`) within the monorepo, not relative cross-package paths
- **No comments** unless the code needs clarification

Pre-commit hooks run `biome check` on staged `.ts`/`.tsx` files when configured.

## Pull Request Checklist

- [ ] `pnpm test` passes (all 1512+ tests)
- [ ] `pnpm typecheck` is clean
- [ ] `pnpm lint` reports 0 errors and 0 warnings
- [ ] New features include test coverage
- [ ] Breaking changes are documented in the PR description
