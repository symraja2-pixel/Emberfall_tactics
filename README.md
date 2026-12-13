# Emberfall Tactics ⚔️

An original, complete turn-based tactics game that plays **offline** in a desktop browser.
Entry for make.fun "Make the best turn-based tactics game"
(https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600, closes Mon Dec 14 2026 21:00 PKT / 16:00 UTC).

## Play
Open `game/index.html` in Chrome. No network, no build step.

Hold the river fort: 5 heroes (Knight, Archer, Mage, Cleric, Scout) vs 6 raiders
(including an Ember Lord) on a 10×8 grid with forest, hills, river, road and fort terrain.

- **Grid + ranges:** click a hero — blue tiles are move range (BFS, terrain costs),
  red tiles are attack range; hills extend ranged units.
- **Turn order:** speed-ranked sidebar, live HP, active/dead states.
- **Terrain cover:** forest −3, hill −2, fort −4 damage; river blocks movement.
- **Abilities:** Shield Wall, Volley, Fireball splash, Heal, Dash.
- **Enemy AI:** raiders advance on the nearest hero and strike the weakest in range.
- **Ending:** victory/defeat overlay when one side falls; restart anytime.
- Mouse + keyboard (arrows/WASD, Enter, E end turn, Esc), WebAudio sound effects, battle log.

## Validate
`node main.ts` (Node 22.18+) checks deliverables and writes `out/dossier.md`.

## License
MIT — see LICENSE.

![make.fun](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)
![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/symraja2-pixel/Emberfall_tactics/rank.svg)
![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/symraja2-pixel/Emberfall_tactics/reward.svg)

Bounty: https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600
[Bounty on make.fun](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
