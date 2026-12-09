---
title: "Learning Dose Response from Confounded Treatment Records: Continuous-Time Bias, Identification, and Latent Neural CDEs Trained by SMC"
date: 2026-12-08
weight: 2
tags: ["causal inference", "neural CDEs", "sequential Monte Carlo", "marked point processes", "unmeasured confounding"]
author: ["Benjamin Maurel", "Moreno Ursino", "Agathe Guilloux"]
description: "Preprint in preparation (2026). Continuous-time bias, identification, and latent neural CDEs under unmeasured clinical confounding."
summary: "Preprint in preparation (2026, simulation & semi-synthetic MIMIC-IV). Pinpoints continuous-time bias when clinicians act on information beyond the chart, establishes whole-trajectory identification, and trains a latent neural CDE by persistent SMC wake–sleep."
editPost:
    URL: ""
    Text: "Preprint in preparation (2026)"
---

---

##### Overview

Learning individualised dosing from routine clinical records is confounded because clinicians continually adapt dose amounts and timing to evolving disease: escalating worsening patients causes unadjusted forecasters to learn an inverted dose response (*titration paradox*). Existing continuous-time causal methods (TE-CDE, SCIP-Net, and discrete-time RMSN, CRN, G-Net, Causal Transformer) assume the recorded chart $\mathcal{H}$ contains everything the clinician observed ($\mathcal{H} = \mathcal{F}$). In practice, clinicians also react to bedside signs, unrecorded assays, and true disease burden between sparse noisy scans ($\mathcal{H} \subsetneq \mathcal{F}$).

---

##### Key contributions

- **Continuous-time bias beyond the chart:** modelling dosing as a marked point process with Jacod's change of measure, we derive the exact bias of unadjusted forecasting under adaptive post-decision dosing and show that chart-based inverse probability weighting (IPW) retains an explicit residual covariance bias whenever $\mathcal{H} \subsetneq \mathcal{F}$.
- **Whole-trajectory identification and the $\lambda = 0$ debate:** we unify three regimes in which observing full trajectories during training—while predicting at test time from pre-decision history alone—identifies the causal forecast: chart-only dosing ($\mathcal{H} = \mathcal{F}$), dosing on true burden under known scan noise, and unmeasured physiology identified via pre-decision anchor scans (which we prove are necessary). We also derive the exact bias incurred when a latent model omits the clinician's dosing rule ($\lambda = 0$) and when pre-decision scans drive it to zero.
- **Persistent SMC wake–sleep (SMC-WS):** instantiates this weight-free estimator as a latent neural CDE inferring each training patient's latent state from their full observed course while predicting for new patients from pre-decision history alone, optionally incorporating a learned neural clinician policy head ($\lambda = 1$).
- **Empirical results (oncology simulations & semi-synthetic MIMIC-IV ICU):**
  - *Primary multiple myeloma (4 seeds):* cuts strictly in-support Q3D effect error from 1.78–2.48 to 1.08 g/L (four-regimen mean 1.25–1.64 to 0.87 g/L; ~90% of the confounding gap removed toward the 0.70 g/L oracle floor), identifies the right sign for 82–88% of patients ($r = 0.58\text{--}0.64$), and cuts decision regret four-fold (0.62 to 0.15 g/L). Factual RMSE ranks checkpoints inversely to causal accuracy.
  - *Unmeasured sensitivity & noisy-scan switch:* beats all six chart-only baselines under hidden drug sensitivity (0.86 vs. 1.36–11.1 g/L) and on noisy true-burden tumour dosing (learned policy $\lambda = 1$ with empirical-Bayes filtering reaches 0.732 Skill, matching exact-clinician control 0.726 and breaking 17–20 points past the infinite-data $\mathcal{H}=\mathcal{F}$ oracle at 0.90–0.93), while matching baselines under chart-only dosing.
  - *Semi-synthetic MIMIC-IV 3.1 ICU bolus benchmark (4,000 real stays, non-ODE outcomes):* on the identical unconstrained neural CDE, learned-policy SMC-WS ($\lambda = 1$) cuts hidden-confounding error by 39% vs. the best chart-only baseline (0.51 vs. 0.84; 0.66 without empirical-Bayes filtering) and 44% vs. unadjusted training (0.91), and stays ahead under a 4-way misspecified clinician (0.65 vs. 0.87–1.55).
  - *Scope:* static-physiology benchmarks degrade relative to sequential chart-only baselines under strong post-decision process noise, motivating latent SDE extensions.
