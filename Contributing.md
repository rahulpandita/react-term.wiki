## Repository Setup

react-term is a pnpm monorepo. Clone it and install dependencies:

```bash
git clone https://github.com/rahulpandita/react-term.git
cd react-term
pnpm install

# Set up pre-commit hooks (one-time)
git config core.hooksPath .githooks
```

## Workspace Structure

All packages live under [`packages/`](https://github.com/rahulpandita/react-term/tree/main/packages):

| Package | Path | Description |
|---------|------|-------------|
| `@next_term/core` | `packages/core/` | Cell grid, VT parser, buffer management |
| `@next_term/web` | `packages/web/` | Canvas 2D, WebGL2, workers, addons |
| `@next_term/react` | `packages/react/` | React Terminal and TerminalPane components |
| `@next_term/native` | `packages/native/` | React Native NativeTerminal, Skia renderer |
| `@next_term/bench` | `packages/bench/` | Vitest-based parser microbenchmarks |
| `@next_term/e2e-bench` | `packages/e2e-bench/` | Playwright E2E benchmarks (vs xterm.js) |
| `@next_term/demo` | `packages/demo/` | Local development demo app |

## Common Scripts

Run these from the repository root:

```bash
pnpm test          # Run all unit tests (vitest)
pnpm test:watch    # Watch mode
pnpm lint          # Lint all packages with Biome
pnpm lint:fix      # Auto-fix lint issues
pnpm typecheck     # TypeScript type checking (tsc -b)
pnpm build         # Build all packages
pnpm dev           # Start demo app (local echo, no PTY)
pnpm start         # Start demo app with PTY server
```

## Running Tests

Tests use [Vitest]((vitest.dev/redacted) and are discovered by the pattern `packages/*/src/**/*.test.ts`:

```bash
pnpm test
```

The [`vitest.config.ts`](https://github.com/rahulpandita/react-term/blob/main/vitest.config.ts) at the repo root sets up path aliases so tests can import `@next_term/core` and `@next_term/web` directly from source (no build required).

**Test layout:**

```
packages/
  core/src/__tests__/
    cell-grid.test.ts         # CellGrid cell packing and dirty tracking
    buffer.test.ts            # Buffer scroll regions and tab stops
    parser.test.ts            # VTParser state machine
    parser-commands.test.ts   # CSI / OSC / DCS command handling
    parser-edge-cases.test.ts # Edge cases and malformed sequences
    integration.test.ts       # End-to-end parse → cell grid scenarios
    e2e.test.ts               # Full terminal emulation scenarios
    xterm-compat.test.ts      # xterm.js compatibility
    ghostty-compat.test.ts    # Ghostty compatibility
    kitty-flags.test.ts       # Kitty keyboard protocol
    ...
  web/src/__tests__/
    webgl-renderer.test.ts    # WebGLRenderer unit tests
    ...
  native/src/__tests__/
    skia-renderer.test.ts     # SkiaRenderer render command output
    keyboard-handler.test.ts  # KeyboardHandler VT sequence generation
    gesture-handler.test.ts   # GestureHandler state machine
```

## Code Style

react-term uses [Biome]((biomejs.dev/redacted) for formatting and linting. The configuration is in [`biome.json`](https://github.com/rahulpandita/react-term/blob/main/biome.json) at the repo root:

| Setting | Value |
|---------|-------|
| Indent style | Spaces |
| Indent width | 2 |
| Line width | 100 |
| Unused variables | Error |
| Unused imports | Error |
| Non-null assertion (`!`) | Error |

```bash
pnpm lint        # Check
pnpm lint:fix    # Auto-fix
```

A pre-commit hook (`lint-staged`) runs Biome on staged `.ts` and `.tsx` files before each commit.

## Benchmarks

### Parser Microbenchmarks

The `@next_term/bench` package runs Vitest-based benchmarks that measure VT parser throughput across various input types (ASCII, SGR, CSI cursor motion, OSC, DCS, Kitty keyboard sequences):

```bash
pnpm --filter `@next_term/bench` bench
```

### E2E Benchmarks

The `@next_term/e2e-bench` package runs Playwright browser benchmarks that compare react-term against xterm.js (and optionally Ghostty) across multiple data scenarios.

```bash
# Start dev server + WebSocket replay server, then run Playwright
pnpm --filter `@next_term/e2e-bench` bench

# Or run headed for visual inspection
pnpm --filter `@next_term/e2e-bench` bench:headed
```

**Metrics collected per run:**

| Metric | Unit | Description |
|--------|------|-------------|
| `frameTimeP50` | ms | Median frame-to-frame interval — measures rendering smoothness |
| `frameTimeP99` | ms | 99th-percentile frame time — jank indicator |
| `timeToIdleMs` | ms | Time from last data byte to render idle (includes ~100–150 ms idle detection overhead) |
| `throughputMBps` | MB/s | Data throughput during the benchmark scenario |
| `totalTimeMs` | ms | Total scenario wall time |

A run is considered **stable** when the coefficient of variation (CV) across runs is below 10%.

**Multi-pane benchmarks** test scalability with 2, 4, 8, 16, and 32 simultaneous panes, measuring throughput and main-thread responsiveness (setTimeout delay) for each configuration.

## CI Pipeline

The GitHub Actions benchmark workflow (`.github/workflows/benchmark.yml`) runs E2E benchmarks on every PR and posts a comment with:

- Throughput comparison table (react-term vs xterm.js)
- Frame time p50/p99 tables
- Time-to-idle table
- Multi-pane scalability results

A benchmark run is considered passing when all scenarios are stable (CV < 10%) and react-term throughput meets or exceeds baseline.
