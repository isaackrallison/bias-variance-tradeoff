# Mixture Models & the Bias-Variance Tradeoff Lab

An interactive study guide for §3.5 and §4.7.6 of Kevin P. Murphy, *Probabilistic Machine Learning: An Introduction*
(mixture models: Gaussian mixtures, responsibilities and clustering, mixtures of Bernoullis; then the bias-variance tradeoff: bias, variance, MSE = variance + bias², MAP shrinkage, ridge regression and 0-1 loss).

**Live:** https://isaackrallison.github.io/bias-variance-tradeoff/

Every section has an **Explain it** box at four levels (Kid, High school, Undergrad, Grad / MLE), switchable globally from the top bar.

- **3.5 Mixture models:** run the generative story (Eqs. 3.94–3.97) one draw at a time. Roll the die for z, sample y, and watch a histogram colored by the hidden z fill in under the mixture density. Gaussian, uniform or Laplace components; a "hide z" switch shows what you actually observe.
- **3.5.1 Gaussian mixtures:** Figure 3.11 live. Drag three 2-D components, change weight, axis lengths and tilt, and switch between contours, a heat map and a 3-D surface. Hover to read p(y) and each component's share. Plus EM fits of K = 1–12 Gaussians to skewed, flat-topped and triangular targets, showing a GMM approximating a density that isn't a GMM.
- **3.5.1 Clustering with GMMs:** Figure 3.12 live. Drag K = 2–5 centers over 265 points colored by responsibilities r_nk (Eq. 3.99), soft (blended) or hard (argmax, Eq. 3.100, with decision regions). Click a point to see prior × likelihood ÷ evidence worked out. Step EM or fit to convergence. A K-means-limit switch (π = 1/K, Σ = I) turns the boundaries into perpendicular bisectors (Eq. 3.101).
- **3.5.2 Bernoulli mixtures:** Figure 3.13 in miniature. EM on 400 noisy 8×8 binary digits learns prototypes μ_k with weights π_k from noise, with duplicate prototypes when K exceeds the number of digit types. Draw your own image and read its responsibilities and log p(y|z=k) (Eq. 3.102).
- **Bridge (why the two readings are paired):** K is a complexity knob. A GMM is fit to 40 datasets for each K = 1–8, and the density error is split into integrated bias² and variance (the Fig. 4.25 experiment with mixtures in place of ridge regression). The best K grows with N.
- **4.7.6–4.7.6.1 Sampling distributions and bias:** 3,000 datasets show σ²_mle (÷N) centered at (N−1)/N and σ²_unb (÷(N−1)) at 1, with a "μ known" switch. The biased estimator has the lower MSE.
- **4.7.6.2 Variance:** x₁, the median and the mean race to the Cramér–Rao bound σ²/N: sampling distributions, plus variance vs N on log-log axes.
- **4.7.6.3–4.7.6.5 The tradeoff, MAP and ridge:** the original workbench (sampling distribution, dartboard for Fig. 4.26, 100 RBF ridge fits for Fig. 4.25, the live MSE = variance + bias² bar, the U-shaped tradeoff curve, and the one-line-at-a-time derivations of Eqs. 4.233–4.245), plus Figure 4.24(b): relative MSE vs N for κ₀ = 0–3 with adjustable θ₀ and σ.
- **4.7.6.6 Classification:** under 0-1 loss bias and variance combine multiplicatively. Move the average estimate across the ½ boundary and watch extra variance switch from hurting to helping, next to squared error, where it always hurts.
- A 45-question quiz tagged by level (plus the original 10-question scenario quiz that sets the plots) and a cheat sheet.

Single self-contained `index.html`, no build step. Loads Google Fonts and MathJax from cdnjs. All data are synthetic and generated in the page from fixed seeds. Every EM fit, Monte Carlo histogram and ridge fit is computed live in the browser; the §4.7.6 bias and variance readouts use the exact closed forms where they exist.
