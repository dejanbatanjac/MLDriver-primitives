# MLDriver primitives

Interactive explainer: **https://dejanbatanjac.github.io/MLDriver-primitives/** (English, `#sr` for Serbian).

It shows, on a made-up 2D score landscape, how five neuroevolution methods learn a race-car driver
from 20 trial cars per generation:

| | method | who votes | how the center moves | shape of the trials (σ) |
|---|---|---|---|---|
| M1 | Gaussian mutation, fixed σ | best 5, equally | jump to the best | circle, fixed |
| M2 | 1/5 success rule (Rechenberg 1973) | best 5, equally | jump to the best | circle, size adapts |
| M3 | OpenAI-ES (Salimans et al. 2017) | all 20, by rank (+/−) | estimated gradient + Adam | circle, fixed |
| M4 | sep-CMA-ES (Ros & Hansen 2008) | best 5, weighted | weighted mean | axis-aligned ellipse |
| M5 | CMA-ES (Hansen & Ostermeier 2001) | best 5, weighted | weighted mean | rotated ellipse (full covariance) |

The three primitives (shape of the trials, step of the center, who votes) are the same for every method;
the methods only differ in how they choose them. Switches show a crash in every generation and, for M3,
raw scores instead of ranks.

The landscape has 2 dimensions while the real network has 722 weights, so the page shows the mechanism,
not the speed of the methods. Part of the MLDriver project.

Single file, no dependencies: open `index.html` in a browser.
