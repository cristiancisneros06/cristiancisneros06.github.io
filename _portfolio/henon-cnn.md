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

**Multifractal analysis.** To characterize each attractor's invariant measure, I estimate its generalized dimensions D(q) from box-counting estimates of the mass exponents τ(q). I then get the singularity spectrum f(α) by a Legendre transform, and cross-check it with a nearest-neighbor (Badii–Politi) estimator. I don't smooth the spectra, so differences between classes aren't artifacts of the fitting. These spectra are among the statistics I compare against the networks' predictions. They don't pin down the dynamics on their own: for example, the information dimension D₁ fixes only the ratio λ₁/|λ₂| of the Lyapunov exponents, not the exponents themselves. I apply the same multifractal methods from my [earlier work on genomic point-sets](/portfolio/multifractal-genomic-point-sets/).

Alongside the histogram model, I'm training a sequence model on consecutive stretches of orbits. I compare both models' predictions across a grid of Hénon parameters against Lyapunov exponents, multifractal spectra, generalized exponents, and lacunarity.

<figure>
  <img src="/images/henon/pipeline.svg" alt="Pipeline: a Hénon orbit becomes either a 2-D histogram, augmented with torus automorphisms and nonlinear shears and passed to a histogram CNN, or time-ordered orbit windows passed to a sequence CNN; both models' predictions are compared with Lyapunov exponents, multifractal spectra, generalized exponents, and lacunarity">
  <figcaption>Pipeline overview.</figcaption>
</figure>
