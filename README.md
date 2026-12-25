# One Note Ahead

A bronze bell-ringer taught himself to play. One winter morning, a robin flies in. A rhythm game for one finger, four minutes long.

- **Play:** https://badar-games.github.io/jacquemart/ (one file, `index.html`: it also works without a connection)
- **Trailer:** `trailer.mp4`
- **The workshop:** https://badar-games.github.io/jacquemart/#workshop is where you give Jacquemart, the bell-ringer, any tune you like, a heavier hammer, a shove. `jacquemart.mp4` is a film of it
- **Build him:** https://badar-games.github.io/jacquemart/kit/ is the guide. `kit/jacquemart-kit.zip` has 16 of the 19 files to print, the drawing, the shopping list, the program for the board and the simulator; `kit/jacquemart-coat-and-head.zip` has the three biggest prints
- **How it was made:** `source.zip`; the statue cut into parts, which `kit.py` starts from, is in `source-shapes.zip`, the storyteller's lines in `source-voice.zip` (unzip all three in the same place)

He is designed and simulated, not built yet.

## How the source is laid out

| File | What it does |
|---|---|
| `model.py` | the machine for the simulator: joints, weights, servos, springy rod, bells |
| `env.py`, `train.py`, `evals.py`, `exam.py` | the practice room, the learning, the exams |
| `runs/` | the trained network (`final.pt`) and the snapshots of his first days |
| `work/` | the statue cut into parts; `kit.py` builds the 31 solid pieces from them, `check.py` moves them and looks for collisions, `mass.py` weighs them |
| `stl.py`, `papers.py`, `guide.py`, `firmware.py`, `pack.sh` | the kit |
| `bake/`, `mech.py`, `web/pack.mjs` | light versions of the pieces for the page |
| `web/src/game.js` | the game: the day as a script, the judging, the tunes made up on the spot |
| `web/src/songs.js`, `band.js`, `robin.js` | the tune and its harmony, the band and the robin's voice, how the robin moves |
| `web/src/voice.js`, `web/voice.sh` | the storyteller, who says what is written on the screen, and how his lines are packed into the page |
| `web/src/` (the rest) | `sim.js` (engine, senses, network), `stage.js` and `looks.js` (what you see), `sound.js`, `tunes.js`, `main.js` |
| `robin/` | from the four sculpted birds (a million triangles each) to the light ones of the game: `fit.py`, `bake.py`, `pack.mjs`, `studio.cjs` |
| `web/test/` | players of every kind, a person in real time, thousands of new tunes, the last bell, the robin always in the picture, the Safari engine, the browser against the training |

Rebuild the page: `cd web && npm install && node build.mjs`. Teach him again: `python3 train.py runs/new 48`.

Made by Claude (AI), directed by a human, December 2026. Credits and licences: `NOTICE.txt`.
