# Card Games

Two solo card games in one page: Scoundrel (Zach Gage and Kurt Bieg) and solo Regicide
(Badgers from Mars). The games are in `index.html`: CSS, inline SVG art and vanilla JS.

- A card is a string, suit letter plus rank number (`S11`). Aces are 14 in Scoundrel, 1 in Regicide.
- `db.s` and `db.r` hold each game's state as plain JSON; `act()` snapshots it for undo, runs a
  move, saves and redraws. Scoundrel functions start with `s`, Regicide's with `r`.
- `crowns.html` is Twelve Crowns, Rahul's pass-the-phone team variant: four suits as classes, each with its
  own deck and hand, turns in a set order. Joining a combo skips that player's next turn. State is `db.g`;
  `V` is who is privately viewing a hand and is never saved, so a reload lands on the public screen.
  Public screens must only use public information (`mayJoin`), never what is in a hand. Saved under `twelve-crowns`.
- Phones held sideways get their own layout from one `(orientation:landscape) and (max-height:500px)`
  block in each page. A whole turn must fit 667x331 (small iPhone, Safari bars showing) without scrolling.
- Saved in localStorage under `two-solo-games`.
- `manifest.json` and the `icon-*.png` files let it be added to a phone's home screen.
- `tracker.html` is a separate boss tracker for playing Regicide in person (health, attack, blocked suit,
  Jokers, who has gone). It shares no code or saved data with the games; its art is a copy of `royal()`.
  Saved under `regicide-boss-tracker`. "One suit each" is Rahul's variant where every player owns a suit.
- The same page also exists as a Claude artifact, without the manifest, icon tags and tracker link.
