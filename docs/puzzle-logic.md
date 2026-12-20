# Puzzle Logic Reference

The grid uses seven columns and seven rows. The emitter starts with a beam moving right. Each step advances the beam by one cell.

Reflection rules:
- Slash (/): right → up, up → right, left → down, down → left.
- Backslash (\): right → down, down → right, left → up, up → left.

The tracer stops when it reaches the gate, hits a blocker, exits the grid or repeats a mirror-and-direction state. Reaching the gate sets power to 100%.