---
title: "Overlap as a Rate: Off-Policy Evaluation of Dosing Regimens in Stochastic Pharmacokinetic Models"
date: 2026-12-08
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

Evaluating a new dosing regimen usually relies on simulating from a fitted population PK/PD model (g-computation) or backward regression (fitted-Q evaluation, FQE). Standard diagnostics check the model where observed patients went, not where the new regimen takes them. In pharmacokinetic models with process noise (SDEs), a dose shifts only the drift of the drug amounts, so process noise acts as a natural randomisation: some observed patients transiently visit drug states typical of the new regimen.

---

##### Key contributions

- **Pre-collection semiparametric efficiency bound:** no regular estimator beats standard error $\sqrt{V^*/n}$. For linear Gaussian PK, $V^*$ equals the known-model variance plus a price growing like $e^{\kappa^*/\sigma^2}$, where $\sigma$ is the process noise and $\kappa^*$ is the largest shift of the mean drug state caused by the regimen change (in units of the spread due to that noise). Equivalently, the data are worth about $n\,e^{-\kappa^*/\sigma^2}$ effective patients—computable from the PK model before any data are collected. Reweighting whole trajectories (Girsanov path weights) pays a strictly larger exponent $\kappa_{\mathrm{path}} \ge \kappa^*$ that explodes for pulsed dosing and grows linearly with follow-up.
- **Doubly robust state-weighted correction:** augments a plug-in value function (from cross-fitted FQE or from simulating a fitted population model, linked to Deep BSDE certificates) with state-distribution ratio weights on one-step prediction errors. The estimator has an exact product-bias identity, is asymptotically normal, and is efficient up to the time step.
- **Simulation results (IV oncology & UVA/Padova glucose–insulin):**
  - On IV daily pulses ($+10\%$), path weights keep 0.14% ESS while state weights keep 1.8%; on 14-day basal glucose ($+10\%$), path ESS drops from 12% to 0.3% while state weights keep 55%.
  - When weights keep a few tens of effective patients, the correction removes 9–34% biases left by FQE (and 17–24% on hyperglycaemia) and repairs MLE-fitted minimal glucose–insulin models that underestimate the rise in hypoglycaemia by 13–24% while passing their outcome predictive check in 16 of 20 datasets (bringing error within 4% of the effect, 90–100% coverage).
  - Extends in simulation to nonlinear Michaelis–Menten PK (linear noise approximation, within 2%), linear-PK measurement noise via Kalman filtering, refitting unknown $\sigma$ from PK residuals (within 0.03%), and closed-loop state-dependent dosing via cross-fitted exponential-tilting state ratios (ESS 1.7% vs. 0.6% fixed; 4.6% vs. 2.7% adaptive; 88–96% coverage). Sparse sampling and unmeasured confounding remain open.
