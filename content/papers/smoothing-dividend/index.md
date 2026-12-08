---
title: "The Smoothing Dividend: Expressivity, Generalization, and Continuous Causal Inference in Exposure-Driven Neural CDEs"
date: 2026-10-01
weight: 4
tags: ["neural CDEs", "generalization bounds", "rough paths", "Feynman-Kac", "physics-informed ML"]
author: ["Benjamin Maurel", "P. Chassat", "Agathe Guilloux", "Moreno Ursino"]
description: "Theory draft in progress (2026). Expressivity, generalization, and continuous causal inference for exposure-driven neural CDEs."
summary: "Theory draft in progress (2026). Analyzes which control path should drive a neural CDE—raw discrete interventions versus smooth physical exposure—and proves when an imperfect mechanistic surrogate beats sparse interpolation."
editPost:
    URL: ""
    Text: "Theory draft in progress (2026)"
---

---

##### Overview

In many scientific systems—drug dosing and plasma concentration, radiotherapy fractions and biologically effective dose, irrigation and soil moisture—the recorded input is a sparse log of discrete interventions while the causally active driver is a smooth physical path. Which path should drive a neural controlled differential equation (NCDE)?

---

##### Theoretical results (in development)

- **The Smoothing Dividend:** driving an NCDE with an interpolated discrete action log creates a dilemma between an irreducible approximation floor scaling with population heterogeneity and a Lipschitz constant that explodes with drug potency. Combined with 1-variation generalization bounds, generalization error grows exponentially in potency and heterogeneity; driving the NCDE with cumulative exposure $E_t = \int_0^t C_s\,ds$ avoids both penalties.
- **Decoupling Theorem:** characterizes an explicit error threshold below which an estimated—even misspecified—mechanistic surrogate provably outperforms linear interpolation of sparse measurements, providing a theoretical justification for hybrid surrogate-driven NCDEs at clinical sampling intervals ($\Delta t \ge 6\text{ h}$).
- **Continuous-time positivity collapse:** under deterministic exposure dynamics, observational and counterfactual path measures are mutually singular; introducing stochastic exposure dynamics enables a Girsanov change of measure and a Feynman–Kac PDE formulation.
