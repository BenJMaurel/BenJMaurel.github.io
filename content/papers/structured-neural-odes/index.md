---
title: "Learning Pharmacokinetic Dynamics with Structured Neural ODEs for Precision Dosing"
date: 2026-11-14
weight: 1
tags: ["neural ODEs", "pharmacokinetics", "precision dosing", "optimal transport", "counterfactual prediction"]
author: ["Benjamin Maurel", "Agathe Guilloux", "Sarah Zohar", "Moreno Ursino", "Jean-Baptiste Woillard"]
description: "Submitted to npj Digital Medicine (2026). Preprint: arXiv:2602.03215."
summary: "Submitted to npj Digital Medicine (2026) · arXiv:2602.03215. Builds the structural principles of population PK models—not their equations—into latent neural ODEs for factual and counterfactual drug-exposure prediction."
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

Population pharmacokinetic (PK) models answer dosing questions because of three structural properties rather than their specific compartmental equations: dynamics are generated from a patient state inferred from sparse samples; a dose increments the drug state without altering the underlying vector field; and the latent state factorises into drug amounts and treatment-invariant patient physiology.

Putting the dose directly inside the ODE right-hand side, $\dot{z} = f(z, t, d)$, acts as a dose-dependent clearance and turns titrated prescribing into a channel for confounding by indication. We build the pharmacometric principles directly into latent neural ODEs while learning the dynamics from data.

---

##### Main results

- **Real patients (factual exposure, tacrolimus after kidney transplantation, CHU Limoges):** from three blood samples (0, 1, and 3 h), a probabilistic latent ODE predicts drug exposure (AUC) comparably to the Bayesian estimators used in clinical practice, with external validation on $N = 72$ patients (RMSPE 10.45% vs. 11.58% for it2B and 11.48% for MAP-BE/SAEM).
- **Alternative doses (simulation):** a **dose-shift** architecture transports the encoded patient state via a Bures–Wasserstein optimal-transport map (FiLM with positive scale) while keeping the vector field dose-invariant. Without being given any equations, it comes within about 3 points of a correctly specified MAP-BE at an alternative dose (13.2% vs. 9.9% median error), and has less than half the error of a misspecified linear-elimination model (29.5%).
- **General regimens (simulation):** a **dose-event** architecture splits the latent state into drug coordinates and physiology coordinates via a learned orthonormal basis, supporting loading, missed, extra, and rescheduled doses.
- **Next monitoring occasion (real patients, $N = 32$):** supportive real-data check on 91 consecutive occasion pairs (median error 21.1% vs. 24.5% for MAP-BE; patient-clustered bootstrap 95% CI $-10.6$ to $+2.5$ points, which includes 0, as dose and physiology evolve together between occasions).
