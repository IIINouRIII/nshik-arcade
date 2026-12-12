# NShik Arcade

Six small browser toys, built with plain HTML, CSS, canvas and no libraries. No accounts, no ads, no build step.

**[Live arcade →](https://nshik-arcade-d5tix2.freebuff.site/)** · **[GitHub Pages →](https://iiinouriii.github.io/nshik-arcade/)**

| Page | What it is |
| --- | --- |
| **Neuro** | Three neuroevolution experiments. Nothing is programmed. |
| Comet | A comet dodger with a daily seeded run. |
| Ring Out | A two-player duel for keyboard or touch. |
| Box Fit | A daily 3×3×3 packing puzzle. |
| Seed Press | A generative poster studio with PNG/SVG export. |
| Jelly | Soft-body blobs you can grab and throw. |

## Neuro

![Neuro in duel mode](docs/neuro.png)

A small lab with three experiments that share one engine:

- **Reach** — 36 pilots learn to touch the light. They start with random weights. Each generation keeps the ones that got closest, crosses their weights, and mutates the children.
- **Duel** — 18 prey and 18 hunters co-evolve. Prey score by staying free; hunters score by tagging them. The pressure never stops.
- **Collect** — six lights respawn around the arena. 36 pilots race to grab them, and the best collectors pass their weights on.

Each brain is a tiny feed-forward net: **8 senses → 10 hidden units (tanh) → 2 outputs** (turn and thrust). That is 100 weights, evolved with elitism, tournament selection, uniform crossover and Gaussian mutation. No training data, no API, no libraries.

The panel shows the selected champion's weights: cyan edges excite, violet edges inhibit. **Save brain** downloads the champion as JSON, including the architecture, the fitness and every weight.

**Watch brain** re-runs the champion and lights each neuron as it fires, so you can see the policy think. Training freezes while you watch; press Stop to continue where you left off.

**Share** copies a link with the champion's weights in the URL hash. Anyone who opens it gets the same brain in the showcase, with no server. Brain links use `#brain=…`.

### Controls

- `space` pause · `1` `2` `4` `8` speed · `m` switch experiment · `w` watch · `r` reset · `e` save brain
- Sliders: mutation strength. Buttons: pause, speed, reset, save, watch, share.
- `m` cycles through the three experiments.
- Deep links: `#play` starts Reach, `#duel` starts Duel, `#collect` starts Collect.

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
