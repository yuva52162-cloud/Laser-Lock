# Technical Architecture

The project is intentionally dependency-free.

- **index.html** owns the welcome, instruction, game and result screens.
- **styles.css** owns layout, responsive behavior, color tokens and focus styles.
- **game.js** owns level data, timer state, mirror rotations, beam tracing, Canvas rendering and event handling.

The laser tracer advances one grid cell at a time. It checks bounds, the gate, blockers and mirrors. A visited-state set prevents an infinite reflection loop. Rendering reads the latest traced segments and draws the board, beam, mirrors and terminals.