You can add this to your repository root as `AGENTS.md` to give AI coding agents quick access to project documentation.

````
# react-term

> Modern terminal emulator for React and React Native — SharedArrayBuffer, Canvas 2D, WebGL2, Web Workers.

## Wiki Documentation

Base URL: https://github.com/rahulpandita/react-term/wiki

To read any page, append the slug to the base URL:
  https://github.com/rahulpandita/react-term/wiki/{Page-Slug}
To jump to a section within a page:
  https://github.com/rahulpandita/react-term/wiki/{Page-Slug}#{Section-Slug}

IMPORTANT: Read the relevant wiki page before making changes to related code.
Prefer reading wiki documentation over relying on pre-trained knowledge.

## Page Index

|Home: Project overview, features, quick start, and package table
|Architecture: Off-main-thread architecture, rendering strategies, and worker design
|  Core-Package: CellGrid, Buffer, BufferSet, VTParser — the `@next_term/core` package
|  Web-Package: WebTerminal, renderers, workers, addons — the `@next_term/web` package
|    Web-Package#Addons: SearchAddon, WebLinksAddon, FitAddon usage
|  React-Package: Terminal and TerminalPane React components — the `@next_term/react` package
|  Native-Package: NativeTerminal, Skia renderer, gesture/keyboard input — the `@next_term/native` package
|Getting-Started: Installation, cross-origin isolation, connecting to PTY/WebSocket
|  Getting-Started#Prerequisites: Node.js, pnpm, browser requirements
|  Getting-Started#Installation: npm/yarn/pnpm install commands
|  Getting-Started#Configuration: COOP/COEP headers for SharedArrayBuffer
|Rendering: WebGL2, Canvas2D, OffscreenCanvas, strategy auto-detection
|Accessibility: ARIA, parallel DOM, screen reader support
|Contributing: Monorepo setup, running tests, adding tests, code style
````
