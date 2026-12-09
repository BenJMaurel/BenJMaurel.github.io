---
title: "Learning Pharmacokinetic Dynamics with Structured Neural ODEs for Precision Dosing"
date: 2026-11-14
weight: 1
tags: ["neural ODEs", "pharmacokinetics", "precision dosing", "optimal transport", "counterfactual prediction"]
author: ["Benjamin Maurel", "Agathe Guilloux", "Sarah Zohar", "Moreno Ursino", "Jean-Baptiste Woillard"]
description: "Submitted to npj Digital Medicine (2026). Preprint: arXiv:2602.03215."
summary: "Submitted to npj Digital Medicine (2026) · arXiv:2602.03215. Incorporates the structural principles of population PK models—not their equations—into latent neural ODEs for factual and counterfactual exposure prediction."
editPost:
    URL: "https://arxiv.org/abs/2602.03215"
    Text: "Submitted to npj Digital Medicine (2026) · arXiv:2602.03215"
buttons:
    - name: arXiv
      url: https://arxiv.org/abs/2602.03215
    - name: Code
      url: https://github.com/BenJMaurel/structured-neural-odes
---

---

##### Overview

A model that accurately predicts drug exposure (AUC) at the observed dose may fail when predicting exposure under a different dose or regimen. Population pharmacokinetic (PK) models answer dosing questions because of three structural properties rather than their specific compartmental equations: dynamics are generated from a patient state inferred from sparse samples; a dose acts on the state without altering the underlying vector field; and drug amounts are kept separate from treatment-invariant patient physiology.

We incorporate these principles directly into latent neural ODEs while learning the dynamics from data, developing two models suited to different dosing questions: a **dose-shift** model for single dose changes, and a **dose-event** model for arbitrary multi-dose regimens.

---

##### Main results

- **Real patients — factual exposure (tacrolimus after kidney transplantation, CHU Limoges):** from three blood samples (0, 1, and 3 h), a plain latent ODE predicts observed AUC comparably to clinical Bayesian estimators, with external validation on $N = 72$ patients (RMSPE 10.45% vs. 11.58% for it2B and 11.48% for MAP-BE/SAEM).
- **Alternative doses (simulation):** trained on pairs of visits at different doses, the **dose-shift** model moves the latent state while keeping the learned vector field dose-invariant. Training on visit pairs drove the main error drop (83.1% to 16.4%), and keeping the dose out of the vector field added roughly one further point over a dose-in-the-dynamics model (13.2% vs. 13.9% median error). Without predefined equations, it comes within about 3 points of a correctly specified MAP-BE (9.9%) and has less than half the error of a misspecified linear-elimination model (29.5%). Under a steady-state switch observed four days later, it reaches 12.3% vs. 37.5% for EB-VAE.
- **Unseen regimens (simulation):** the **dose-event** model splits the latent state into drug coordinates (incremented linearly by each administration) and physiology coordinates (unchanged by doses), handling loading, missed, extra, and rescheduled doses. Across unseen regimens it lowers median error vs. EB-VAE (10.9% vs. 14.4% sparse; 2.6% vs. 5.2% dense; 8.2% vs. 29.2% held-out fixed regimens; 12.3% vs. 32.4% under titrated arms).
- **Next monitoring occasion (real patients, $N = 32$):** supportive real-data check on 91 consecutive occasion pairs (median error 21.1% for dose-shift and 21.6% for dose-event vs. 24.5% for MAP-BE; patient-clustered bootstrap 95% CI $-10.6$ to $+2.5$ points, which includes 0, as dose and physiology evolve together between occasions).
