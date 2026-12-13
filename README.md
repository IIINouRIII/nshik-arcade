# NShik Arcade

Five browser toys and a machine-learning workbench, built with plain HTML, CSS, canvas and no libraries. No accounts, no ads, no build step.

**[Live arcade →](https://nshik-arcade-d5tix2.freebuff.site/)** · **[GitHub Pages →](https://iiinouriii.github.io/nshik-arcade/)**

| Page | What it is |
| --- | --- |
| **Neuro Lab** | A neuroevolution workbench: train, test, save. |
| Comet | A comet dodger with a daily seeded run. |
| Ring Out | A two-player duel for keyboard or touch. |
| Box Fit | A daily 3×3×3 packing puzzle. |
| Seed Press | A generative poster studio with PNG/SVG export. |
| Jelly | Soft-body blobs you can grab and throw. |

## Neuro Lab

![Neuro Lab training](docs/neuro.png)

A machine-learning workbench in one HTML file. Four experiments share one engine:

- **Reach** — 36 pilots learn to touch the light. Fitness rewards closing the distance and arriving early.
- **Duel** — 18 prey and 18 hunters co-evolve. Prey score by staying free; hunters score by tagging.
- **Collect** — six lights respawn; 36 pilots race to grab them.
- **Slalom** — five gates form a zig-zag course; 36 pilots learn to pass them in order.

Each policy is a tiny feed-forward net: **8 senses → 10 tanh units → 2 outputs** (turn, thrust) — **112 parameters**. Neuroevolution: 36 policies per generation, ranked by fitness, with elitism, tournament selection, uniform crossover and Gaussian mutation. No labels, no gradients, no server.

### Train

- **Seed** makes a run repeatable; **mutation** and **elites** shape the search; **speed** controls the clock.
- **Start / Pause**, **+1 gen**, **Reset**.
- **Batch** runs 1–60 generations at once. It uses the same engine, so the results match step-by-step runs.
- Metrics: best, mean, success and diversity; a fitness chart; a run log; **CSV** and full **JSON report** export.
- The champion's net (cyan excites, violet inhibits), live sensors, and the arena.

### Evaluate

- **16 held-out seeds** (1001–1016), never used for training.
- The champion and a random policy face the same layouts. The report shows success rate, mean score, a 95% confidence interval and a per-episode table.
- In Duel the other champion is the opponent. The hunters' test is the strong side; the prey's task is harder.

### Models

- **Save** the current champion in this browser; **load**, **export JSON**, **import**, **delete** or **share** it.
- **Share** copies a link with the weights in `#brain=…`; no server.
- Deep links: `#play` starts Reach, `#duel`, `#collect`, `#slalom`, `#eval`, `#models`.

### Controls

- `space` pause · `s` step · `f` batch · `e` export · buttons for the rest.
- The view tabs switch Train / Evaluate / Models.
- The experiment cards switch Reach / Duel / Collect / Slalom.

## Run

Open `index.html` in a browser. For a local server:

```bash
python -m http.server 8000
```

Then open <http://127.0.0.1:8000/>.

There is no build step and no dependency. Each page is one self-contained `index.html`.

## Layout

```
index.html            the arcade
comet/                ring-out/     pack-box/
poster/               jelly/        neuro/
docs/neuro.png        screenshot used above
```
