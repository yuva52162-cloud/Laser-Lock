# Game Design — G0019: Laser Lock

**Genre:** Puzzle · **Difficulty:** Medium

## Core loop
The player observes the emitter, gate, mirrors and blockers. Selecting a mirror rotates its reflective face by 90 degrees. The simulation traces the beam cell by cell and updates gate power immediately. A successful route opens the gate; running out of time ends the attempt.

## Design goals
1. Teach the reflection mechanic before introducing pressure.
2. Keep the whole puzzle visible on one screen.
3. Make every interactive mirror easy to identify and tap.
4. Give immediate visual feedback for every rotation.
5. Keep the objective and controls visible without a long tutorial.

## Visual language
Cyan represents the active laser, blue represents rotatable mirrors, muted steel represents blockers, amber marks the emitter and mint green marks the gate. Layered shadows, highlights and glow provide depth while the puzzle remains a readable 2D grid.

## Scope
Three levels, a timer, move counter, gate-power indicator, pause/reset, hints and result screens. The game uses no external game engine.