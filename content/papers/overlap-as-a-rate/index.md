---
title: "Overlap as a Rate: Off-Policy Evaluation of Dosing Regimens in Stochastic Pharmacokinetic Models"
date: 2026-12-03
weight: 3
tags: ["off-policy evaluation", "doubly robust estimation", "semiparametric efficiency", "stochastic differential equations", "pharmacometrics"]
author: ["Benjamin Maurel", "Moreno Ursino", "Agathe Guilloux", "P. Chassat"]
description: "Work in progress (2026). Semiparametric efficiency bounds and doubly robust correction of dosing simulations."
summary: "Work in progress (2026, theory & simulation). Quantifies before data collection how much observational trajectories reveal about a new dosing regimen in SDE pharmacokinetic models, and corrects misspecified simulations via doubly robust estimation."
editPost:
    URL: ""
    Text: "Work in progress (2026)"
---

---

##### Overview

Evaluating a new dosing regimen usually relies on simulating from a fitted population PK/PD model. Standard diagnostics check whether the model fits where patients were observed, not where the new regimen takes them. In stochastic (SDE) pharmacokinetic models, process noise creates small natural experiments where some patients on the observed regimen transiently visit drug states typical of the new regimen.

---

##### Key contributions

- **Pre-collection efficiency bound:** establishes the semiparametric efficiency limit for regular estimators of the target-regimen outcome. For linear Gaussian PK, the variance scales as $e^{\kappa^*/\sigma^2}$ (where $\kappa^*$ is the largest regimen-induced mean shift and $\sigma$ the process noise), so the dataset is worth roughly $n\,e^{-\kappa^*/\sigma^2}$ effective patients—a quantity computable before collecting data. Path-level Girsanov reweighting pays a strictly worse exponent that degrades under pulsed dosing and longer follow-up.
- **Doubly robust correction:** combines a value function (from backward regression / fitted-Q evaluation or a fitted population PK/PD simulator) with state-distribution ratio weights on one-step prediction errors. The estimator is consistent if either the outcome model or the PK state weights are right.
- **Simulation results:** tested on oncology tumour-growth models and the UVA/Padova glucose–insulin simulator. When overlap suffices, the correction removes biases left by backward regression (9–34%) and repairs minimal glucose–insulin models that underestimate hypoglycaemia while passing standard predictive checks (bringing error within 4% of the effect with 90–100% coverage). Also tested under refitted residual noise and closed-loop state-dependent dosing; sparse sampling remains open.
