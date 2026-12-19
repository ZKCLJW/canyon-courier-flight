[![make.fun](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/c/best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/ZKCLJW/canyon-courier-flight/rank.svg)](https://make.fun/c/best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/ZKCLJW/canyon-courier-flight/reward.svg)](https://make.fun/c/best-flight-game-20261219-1200)

# Canyon Courier — a dawn mail run

A complete chase-view flight game for the make.fun "Make the best flight game"
bounty (`best-flight-game-20261219-1200`). You fly the little red mail plane
down a river canyon at dawn: thread eight golden rings strung over the water,
mind the crosswind off the rim and your fuel, then put her down on the short
strip before the sun clears the mesas.

## Play

Open `game/index.html` in a desktop browser (or serve `game/` with any static
server). No network, no build step, no assets — every mesa, cloud and gauge is
drawn in code, and the engine hum and ring chimes are synthesised with WebAudio.

- **← → / A D** bank, **↑ ↓ / W S** climb and dive
- **Shift / Control** throttle up and down, **P** pauses
- Rings pay 100 plus a dead-centre bonus, and every third ring in a streak
  pays extra; missing one breaks the streak
- Stall below 72 knots: nose down and add power
- Land on the lit strip slow and gentle — the touchdown is graded
  (GREASED IT / SMOOTH / FIRM / HARD), with a bonus for fuel remaining

The HUD carries airspeed, altitude, fuel and throttle gauges, a compass tape,
a live wind readout, score, ring count and distance to the next ring or the
runway. Title, flight, graded-landing and crash states are all in the one file;
press Space to fly the run again.

## Hand-in

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts   # writes out/game, out/screenshots, out/dossier.json
```

Node standard library only. Screenshots are real renders of the game's own
code via its `?shot=` scenes (rings / approach / title / landed).
