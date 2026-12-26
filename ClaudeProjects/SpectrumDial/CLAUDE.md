# Spectrum Dial

A one-screen party guessing dial for phones, in `spectrum-dial.html` (inline CSS, SVG and vanilla JS).
Original name, card list and art; it is not a copy of any published game.

- Always landscape: in portrait the whole `.app` is rotated 90° with CSS, and `fromEvent()` undoes
  that rotation when turning a pointer position into a dial value.
- Dial values run 0 (left end) to 1 (right end). `W` is one scoring band's width; the target is five
  bands (2-3-4-3-2) drawn at the top and rotated into place. The cover hides it by rotating 180° out
  of the top-half clip.
- `PAIRS` holds the spectrum cards; `reroll()` deals from a shuffled deck so none repeat until it runs out.
- No saved state. The same page also exists as a Claude artifact.
