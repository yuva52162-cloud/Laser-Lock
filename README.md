# Laser Lock — G0019

A browser-based, three-chamber laser reflection puzzle built with HTML5 Canvas, CSS and vanilla JavaScript.

## Play
Open the GitHub Pages site after deployment. Choose **Initialize Mission**, read the field manual, then rotate the blue mirror tiles until the cyan beam reaches the green security gate.

## Features
- Three playable puzzle chambers with increasing complexity.
- Rotatable mirrors, laser-path tracing and gate-power feedback.
- Countdown HUD, move counter, pause, reset, hints and win/lose screens.
- Responsive layout and pointer/touch controls for phones and tablets.
- Keyboard controls: arrow keys select mirrors, R rotates, Esc pauses.
- Canvas lighting, glow and layered tile shading for a 3D-inspired look.

## Run locally
Open `index.html` in a modern browser. No build step or package installation is required.

## Project files
- `index.html` — screens and interface structure.
- `styles.css` — responsive visual design.
- `game.js` — puzzle data, laser simulation, rendering and input.
- `docs/` — design, controls and test notes.
- `assets/` — vector reference artwork.

## Deployment
The GitHub Actions workflow in `.github/workflows/pages.yml` publishes the repository to GitHub Pages. In **Settings → Pages**, set the build and deployment source to **GitHub Actions** if GitHub asks for a source.

Made as a small, dependency-free HTML5 puzzle project.