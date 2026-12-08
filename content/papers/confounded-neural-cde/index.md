---
title: "Learning Dose Response from Confounded Treatment Records: Continuous-Time Bias, Identification, and Latent Neural CDEs Trained by SMC"
date: 2026-12-02
weight: 2
tags: ["causal inference", "neural CDEs", "sequential Monte Carlo", "marked point processes", "unmeasured confounding"]
author: ["Benjamin Maurel", "Moreno Ursino", "Agathe Guilloux"]
description: "Preprint in preparation (2026). Continuous-time bias, identification, and latent neural CDEs under unmeasured confounding."
summary: "Preprint in preparation (2026, simulation). Derives the exact continuous-time bias when clinicians react to information missing from the chart, proves identification from whole trajectories, and trains a latent neural CDE by persistent SMC."
editPost:
    URL: ""
    Text: "Preprint in preparation (2026)"
---

---

##### Overview

When clinicians titrate treatment to disease severity, a forecaster trained on routine records learns an inverted dose response. Existing continuous-time causal baselines assume that the recorded chart $H$ contains everything the clinician observed ($H = F$). In practice, clinicians react to unrecorded bedside signs, true disease burden between noisy scans, or unmeasured physiology ($H \subsetneq F$).

---

##### Key contributions

- **Exact continuous-time bias (marked point processes):** using Jacod's change of measure, the discrepancy between factual regression and the causal forecast under a target regimen is exactly $\mathrm{Cov}(Y, \rho \mid H)$, where $\rho$ is the relative adherence likelihood. Weighting by recorded dosing is valid when $H = F$, but leaves an exact residual covariance bias when $H \subsetneq F$.
- **Identification from whole trajectories:** pre-decision history, future doses, and final outcomes alone do not identify the causal forecast. Training on whole trajectories—while predicting from pre-decision history only—recovers identification across three regimes, including an anchored latent model under unmeasured physiology.
- **Latent neural CDE trained by persistent SMC wake–sleep:** avoids propensity weights by integrating the learned response over the latent posterior $p(z \mid H)$.
- **Simulation results:** on a simulated multiple myeloma cohort (4 seeds), factual validation error ranks model checkpoints inversely to treatment-effect error (Spearman $-0.69$). The latent model identifies the direction of the best regimen's effect for 82–88% of patients (vs. 39–69% unadjusted) and cuts decision regret more than five-fold (0.84 to 0.15 g/L). When the chart is complete ($H = F$), it matches baselines as predicted by the theory.
