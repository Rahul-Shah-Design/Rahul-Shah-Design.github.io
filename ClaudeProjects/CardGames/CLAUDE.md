# Card Games

Two solo card games in one page: Scoundrel (Zach Gage and Kurt Bieg) and solo Regicide
(Badgers from Mars). Everything is in `index.html`: CSS, inline SVG art and vanilla JS.

- A card is a string, suit letter plus rank number (`S11`). Aces are 14 in Scoundrel, 1 in Regicide.
- `db.s` and `db.r` hold each game's state as plain JSON; `act()` snapshots it for undo, runs a
  move, saves and redraws. Scoundrel functions start with `s`, Regicide's with `r`.
- Saved in localStorage under `two-solo-games`.
- `manifest.json` and the `icon-*.png` files let it be added to a phone's home screen.
- The same page also exists as a Claude artifact, without the manifest and icon tags.
