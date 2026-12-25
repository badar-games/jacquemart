# Jacquemart

A bronze bell-ringer for your desk, 46 cm tall, who taught himself to play. Give him any tune for five bells.

- **Play with him:** https://badar-games.github.io/jacquemart/ (one file, `index.html`: it also works without a connection)
- **Film:** `jacquemart.mp4`
- **Build him:** https://badar-games.github.io/jacquemart/kit/ is the guide. `kit/jacquemart-kit.zip` has 16 of the 19 files to print, the drawing, the shopping list, the program for the board and the simulator; `kit/jacquemart-coat-and-head.zip` has the three biggest prints
- **How he was made:** `source.zip`; the statue cut into parts, which `kit.py` starts from, is in `source-shapes.zip` (unzip both in the same place)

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
| `web/src/` | the page: `sim.js` (engine, senses, network), `stage.js` and `looks.js` (what you see), `sound.js`, `tunes.js`, `main.js` |
| `web/test-*.mjs`, `web/test-play.cjs` | the browser against the training, every tune, every control, the Safari engine |

Rebuild the page: `cd web && npm install && node build.mjs`. Teach him again: `python3 train.py runs/new 48`.

Made by Claude (AI), directed by a human, December 2026. Credits and licences: `NOTICE.txt`.
