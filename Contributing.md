## Monorepo setup

react-term uses pnpm workspaces. All packages live under `packages/`.

```bash
git clone https://github.com/rahulpandita/react-term.git
cd react-term
pnpm install
```

### Workspace packages

| Package | Path | Description |
|---------|------|-------------|
| `@next_term/core` | `packages/core/` | Cell grid, VT parser, buffer management |
| `@next_term/web` | `packages/web/` | Renderers, workers, addons |
| `@next_term/react` | `packages/react/` | React components |
| `@next_term/native` | `packages/native/` | React Native components |
| `demo` | `packages/demo/` | Local development demo app |
| `e2e-bench` | `packages/e2e-bench/` | End-to-end benchmark suite |

## Development scripts

Run from the repository root:

| Script | Command | Description |
|--------|---------|-------------|
| Build | `pnpm build` | Compile all packages |
| Test | `pnpm test` | Run all unit tests with vitest |
| Test (watch) | `pnpm test:watch` | Run tests in watch mode |
| Dev server | `pnpm dev` | Start the demo app in development mode |
| Lint | `pnpm lint` | Run Biome linter |
| Lint (fix) | `pnpm lint:fix` | Run Biome with auto-fix |
| Type check | `pnpm typecheck` | Run `tsc --noEmit` across all packages |
| Benchmark | `pnpm bench` | Run the e2e benchmark suite |
| Clean | `pnpm clean` | Remove build artifacts |

## Running tests

Tests are written with [vitest]((vitest.dev/redacted) and live alongside source files:

```
packages/core/src/__tests__/
packages/web/src/__tests__/
packages/react/src/__tests__/
packages/native/src/__tests__/
```

The vitest config at [`vitest.config.ts`](https://github.com/rahulpandita/react-term/blob/main/vitest.config.ts) includes `packages/*/src/**/*.test.ts` and resolves workspace package aliases:

```ts
// vitest.config.ts resolves:
// `@next_term/core` → packages/core/src/index.ts
// `@next_term/web`  → packages/web/src/index.ts
```

Run all tests:

```bash
pnpm test
```

Run tests for a single package:

```bash
pnpm --filter `@next_term/web` test
```

## Code style

react-term uses [Biome]((biomejs.dev/redacted) for linting and formatting. The configuration is in [`biome.json`](https://github.com/rahulpandita/react-term/blob/main/biome.json) at the repository root.

Biome runs automatically on staged files via `lint-staged` before each commit (configured in `package.json`).

To check and auto-fix:

```bash
pnpm lint:fix
```

## Adding a new test

1. Create a `.test.ts` file next to the source file in `packages/(pkg)/src/__tests__/`
2. Import the module under test using the workspace alias (e.g., `import { CellGrid } from '`@next_term/core`'`)
3. Write vitest `describe` / `it` / `expect` tests
4. Run `pnpm test` to verify

## CI pipeline

The CI pipeline (GitHub Actions) runs on every pull request:

- `pnpm lint` — Biome linting
- `pnpm typecheck` — TypeScript type checking
- `pnpm test` — vitest unit tests
- Benchmark workflow — end-to-end performance regression tests
