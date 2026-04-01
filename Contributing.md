react-term is a pnpm monorepo. All packages live under [`packages/`](https://github.com/rahulpandita/react-term/tree/main/packages).

## Setup

```sh
git clone https://github.com/rahulpandita/react-term.git
cd react-term
pnpm install
```

The `prepare` script configures git hooks from `.githooks/`.

## Workspace Structure

| Directory | Package | Purpose |
|-----------|---------|----------|
| `packages/core/` | `@react-term/core` | Cell grid, VT parser, buffer management |
| `packages/web/` | `@react-term/web` | Renderers, workers, input, addons |
| `packages/react/` | `@react-term/react` | React components |
| `packages/native/` | `@react-term/native` | React Native components |
| `packages/demo/` | `@react-term/demo` | Development playground |
| `packages/bench/` | `@react-term/bench` | Performance benchmarks |
| `packages/e2e-bench/` | `@react-term/e2e-bench` | End-to-end benchmarks |

## Running Tests

```sh
# Run all tests once
pnpm test

# Watch mode
pnpm test:watch
```

Tests use [Vitest]((vitest.dev/redacted) configured via [`vitest.config.ts`](https://github.com/rahulpandita/react-term/blob/main/vitest.config.ts) at the repo root. Each package has its tests under `src/__tests__/`:

| Package | Test files (examples) |
|---------|-----------------------|
| `core` | `parser.test.ts`, `cell-grid.test.ts`, `buffer.test.ts`, `integration.test.ts` |
| `web` | `webgl-renderer.test.ts`, `renderer-rendering.test.ts`, `kitty-events.test.ts` |
| `react` | Component mount/integration tests |
| `native` | Gesture, keyboard, renderer tests |

## Running the Demo

```sh
pnpm dev
```

This starts the `@react-term/demo` Vite dev server.

## Building

```sh
# Build all packages
pnpm build

# Type-check
pnpm typecheck

# Clean build artifacts
pnpm clean
```

## Linting

react-term uses [Biome]((biomejs.dev/redacted) for formatting and linting:

```sh
# Check (no writes)
pnpm lint

# Auto-fix
pnpm lint:fix
```

## Adding Tests

1. Place test files in `packages/(package)/src/__tests__/`.
2. Use `describe` / `it` / `expect` from Vitest.
3. For parser tests, construct a `VTParser` + `CellGrid` + `Buffer` directly — no DOM required.
4. For `InputHandler` tests, mock the `onData` callback with `vi.fn()` and construct events as plain objects cast to `KeyboardEvent`.

## Performance Benchmarks

```sh
pnpm bench
```

Benchmarks live in `packages/bench/`. A CI benchmark workflow (`benchmark.yml`) runs automatically on PRs that touch performance-sensitive code.

## Code Style

- TypeScript strict mode throughout.
- Biome enforces formatting (tabs, double quotes) — run `pnpm lint:fix` before committing.
- Prefer pre-allocated typed arrays over object allocations in hot paths (see VTParser internals).
- Comment only code that needs clarification; avoid noise comments.
