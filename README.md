# Reading the Bias-Variance Tradeoff

An interactive visualization of bias, variance, and mean squared error, built alongside
§4.7.6 of Kevin P. Murphy, *Probabilistic Machine Learning: An Introduction*.

**Live:** https://isaackrallison.github.io/bias-variance-tradeoff/

- **Sampling distribution** — watch the distribution of θ̂ narrow (variance ↓) and slide off
  the truth (bias ↑) as you turn up the prior strength κ₀. Murphy's Figure 4.24(a), live.
- **Dartboard** — the same estimates as darts around a bullseye at θ*, which is the cartoon
  in Figure 4.26 with real numbers underneath it.
- **Ridge regression fits** — 100 RBF ridge fits per setting of λ; individual fits on the
  left (spread = variance), their average against the truth on the right (offset = bias).
  Figure 4.25.
- A live **MSE = variance + bias²** readout with a stacked bar, plus a U-shaped tradeoff
  curve showing where a biased estimator actually beats the MLE.
- **Breaking down the math** — eq. 4.238→4.242, 4.233→4.236, and 4.243→4.245 stepped
  through one line at a time, each with a note on what that line is doing and why.
- A ten-question quiz that can set the plots to the scenario each question describes.

All bias and variance figures are the exact closed forms; the histograms, dots, and ridge
fits are Monte Carlo from a seeded generator, so the picture is stable while you drag a slider.

Single self-contained `index.html` — no build step, no dependencies beyond Google Fonts.
