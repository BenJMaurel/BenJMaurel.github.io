---
title: "Roto-Translation Equivariant YOLO for Aerial Images"
date: 2023-12-15
weight: 4
tags: ["geometric deep learning", "equivariant CNNs", "object detection", "aerial imagery"]
author: ["Benjamin Maurel", "Samy Blusseau", "Santiago Velasco-Forero", "T. Petrisor"]
description: "Published at NeurIPS 2023 Workshop on Symmetry and Geometry in Neural Representations (NeurReps), Extended Abstract Track."
summary: "NeurIPS 2023 Workshop NeurReps (Extended Abstract Track) · HAL hal-04300007. Rebuilds YOLOv8 with group-equivariant convolutions over ℤ² × C₈, improving aerial object-detection transfer with 4.8× fewer parameters."
editPost:
    URL: "https://hal.science/hal-04300007"
    Text: "NeurIPS 2023 Workshop NeurReps · HAL hal-04300007"
buttons:
    - name: Paper (HAL)
      url: https://hal.science/hal-04300007
---

---

##### Overview

Aerial and satellite scenes have no canonical orientation, yet standard object detectors spend capacity re-learning rotated copies of the same objects. Conducted during a research internship at Thales Research & Technology with Mines Paris (PSL), this work rebuilds every block of YOLOv8—including the detection head—using $\mathbb{Z}^2 \times C_8$ group convolutions (`escnn`).

---

##### Main results

- **Equivariant architecture:** the classification head integrates out the group dimension for rotation invariance, while the bounding-box head stays equivariant by cyclically shifting box-side predictions across group channels.
- **Rotated MNIST detection (OD-MNIST, trained unrotated and tested rotated):** Eq-YOLO reaches mAP50 0.93 with 0.4M parameters, compared to 0.89 for YOLOv8n with 3.4M parameters.
- **Cross-dataset aerial transfer (trained on xView, tested on a distinct drone dataset):** car AP50 improves from 0.66 to 0.75 and truck AP50 from 0.15 to 0.32, using 2.8M vs. 12M parameters (4.8× fewer), at the trade-off of slower CPU inference (252 vs. 149 ms).
