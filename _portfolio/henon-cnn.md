---
title: "CNN Classification of Invariant-Measure-Preserving Deformations of the Hénon Map"
excerpt: "June 2026 – present. How measure-preserving data augmentation changes what a convolutional neural network learns when classifying the Hénon map across parameter regimes."
collection: portfolio
permalink: /portfolio/henon-cnn/
---

A project with Dr. Gemunu Gunaratne at the University of Houston, ongoing since June 2026.

I train convolutional neural networks to tell apart chaotic Hénon attractors at nearby parameter values, using 2-D histograms of long orbits as input. I choose the classes so that some share a Lyapunov exponent while differing in other statistics. That lets me ask what the network actually picks up on: the attractor's geometry, its multifractal spectrum, its Lyapunov exponents, or some combination.

<figure class="half">
  <img src="/images/henon/attractor-a1.4-b0.3.png" alt="The Hénon attractor at a = 1.4, b = 0.3">
  <img src="/images/henon/attractor-a1.39-b0.32.png" alt="The Hénon attractor at a = 1.39, b = 0.32">
  <figcaption>The Hénon attractor at two nearby parameter values, with no augmentation applied.</figcaption>
</figure>

To separate geometry from the underlying invariant measure, I augment the training data with torus automorphisms and nonlinear shears. Torus automorphisms are integer-matrix maps applied mod 1, and the nonlinear shears are smooth deformations. Both scramble the attractor's shape while preserving the measure's local structure. I introduce them as a curriculum, gradually increasing their strength, and run control experiments to check that the network is learning real differences between classes.

<figure class="half">
  <img src="/images/henon/torus-automorphism-1.png" alt="A Hénon attractor histogram after a torus automorphism, wrapped onto the unit square">
  <img src="/images/henon/torus-automorphism-2.png" alt="A Hénon attractor histogram after a different torus automorphism, wrapped onto the unit square">
  <figcaption>Hénon attractors after torus automorphisms.</figcaption>
</figure>

Alongside the histogram model, I'm training a sequence model on consecutive stretches of orbits. I compare both models' predictions across a grid of Hénon parameters against Lyapunov exponents, multifractal spectra, generalized exponents, and lacunarity.

<figure>
  <img src="/images/henon/pipeline.svg" alt="Pipeline: a Hénon orbit becomes either a 2-D histogram, augmented with torus automorphisms and nonlinear shears and passed to a histogram CNN, or time-ordered orbit windows passed to a sequence CNN; both models' predictions are compared with Lyapunov exponents, multifractal spectra, generalized exponents, and lacunarity">
  <figcaption>Pipeline overview.</figcaption>
</figure>

<details markdown="1">
<summary style="font-size:1.3em; font-weight:bold; cursor:pointer; margin:1em 0 0.5em;">Dimension spectrum</summary>

Mass exponents τ(q), generalized dimensions D(q), and singularity spectra f(α), computed by box counting and a Legendre transform. These are preliminary results. Different numerical methods give different estimates, and how far they disagree depends on each attractor's geometry and on each method's own instabilities. For negative q, box counting becomes unstable: sparsely populated boxes dominate the sum, so it overestimates. The first figure has no error bars; it's only meant to show how the curves change with the parameters.

![τ(q), D(q), and f(α) for five Hénon parameter sets](/images/henon/spectra-comparison.png)

![τ(q), D(q), and f(α) with ±1σ error bars over five realizations, a = 1.4, b = 0.3](/images/henon/spectra-a1.4-b0.3.png)

![τ(q), D(q), and f(α) with ±1σ error bars over five realizations, a = 1.34, b = 0.34567](/images/henon/spectra-a1.34-b0.34567.png)

*Details & figures soon.*

</details>

<details markdown="1">
<summary style="font-size:1.3em; font-weight:bold; cursor:pointer; margin:1em 0 0.5em;">Lyapunov exponents and generalized exponents</summary>

![Largest Lyapunov exponent λ₁ of the Hénon map as a surface over the (a, b) parameter grid](/images/henon/lyapunov-grid.png)

![Generalized Lyapunov exponents L(q)/q for a = 1.4, b = 0.3](/images/henon/generalized-exponents-a1.4-b0.3.png)

*Details & figures soon.*

</details>

<details markdown="1">
<summary style="font-size:1.3em; font-weight:bold; cursor:pointer; margin:1em 0 0.5em;">Lacunarity</summary>

*Details & figures soon.*

</details>
