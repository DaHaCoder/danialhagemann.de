---
layout:         post
tab:	        physics
categories:     Quantum-Mechanics
<!-- category:       Quantum Mechanics -->
title:          The Schrödinger Equation
date:           2022-08-26  05:10:00 +0200
---

This is the time dependent Schrödinger equation with `\I`.

$$\I \hbar \frac{\partial}{\partial t} \Psi(\boldsymbol{r},t) = \biggl(- \frac{\hbar^2}{2m} \boldsymbol{\nabla}^2 + \hat{V}(\boldsymbol{r}) \biggr) \Psi(\boldsymbol{r},t).$$

This is the time dependent Schrödinger equation with `\mathrm{i}`.

$$\mathrm{i} \hbar \frac{\partial}{\partial t} \Psi(\boldsymbol{r},t) = \biggl(- \frac{\hbar^2}{2m} \boldsymbol{\nabla}^2 + \hat{V}(\boldsymbol{r}) \biggr) \Psi(\boldsymbol{r},t).$$

Maybe, the macro for the complex numbers, `"\\C":"\\mathbb{C}"` works ... $\C$.

This is an example for an animation to derive the formula of the radioactive decay (maybe more particle physics than quantum mechanics).

### Interactive Vector Derivation (MWE: Radioactive Decay)

{% include motion-canvas.html src="/assets/animations/radioactive-decay.js" %}
