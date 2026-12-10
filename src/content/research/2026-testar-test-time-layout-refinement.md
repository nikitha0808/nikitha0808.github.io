---
title: "Steer, Don't Retrain: Test-Time Aesthetic Refinement of Frozen Vision-Language Layout Generators"
date: 2026-11-08
published: "Nov 2026"
description: "TesTAR: better layouts from a frozen vision-language layout generator by learning only a small noise pattern on its input canvas, guided by JADE, a layout judge trained on design."
authors: ["Chirag Sehgal", "Nikitha SR", "Aradhya Neeraj Mathur", "Mayur Hemani", "Mausoom Sarkar"]
venue: "AAAI 2027"
category: "Conference paper"
selected: true
project: "https://testar.chirag17sehgal.workers.dev/"
figureCaption: "Overview of TesTAR. A learnable noise update is added to the blank canvas; the frozen layout generator proposes candidate layouts, which are rendered and scored by JADE, and the scores drive a policy-gradient update of the canvas noise."
figureAlt: "Diagram: learnable noise is added to a blank canvas, which the frozen layout generator takes along with design elements and a prompt to produce several candidate layouts. A renderer draws them, JADE scores each one, and the scores feed back to update the canvas noise. After N iterations the refined layout is produced."
bibtex: |
  @inproceedings{sehgal2027steer,
    title = {{Steer, Don't Retrain: Test-Time Aesthetic Refinement of Frozen Vision-Language Layout Generators}},
    author = {Sehgal, Chirag and SR, Nikitha and Mathur, Aradhya Neeraj and Hemani, Mayur and Sarkar, Mausoom},
    booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
    year = {2027}
  }
---

## Abstract

Large vision-language models (VLMs) have emerged as powerful graphic layout generators, yet they frequently produce unpresentable designs with failures including misalignment, content overlap, and disproportionate aspect ratios. We introduce TesTAR (Test-Time Aesthetic Refinement), a lightweight optimisation framework that steers a frozen pre-trained layout generator toward higher-quality outputs purely by modifying its input representation. At the core of TesTAR is JADE (Judge for Aesthetic Design Evaluation), a specialized aesthetic scoring model that provides guidance during inference. Specifically, TesTAR injects directional noise into a targeted set of visual canvas patches and optimizes this perturbation via policy gradients derived from JADE's evaluation of intermediate visual renders. This optimization loop refines the generated layouts in real time without updating a single parameter of the underlying generator. Across Crello, CGL, and WebUI benchmarks, TesTAR consistently outperforms state-of-the-art layout generation baselines in win-rate across multiple backbone models as judged by frontier VLMs along with JADE. Furthermore, controlled human evaluations demonstrate that JADE possesses a nuanced understanding of design aesthetics, outperforming proprietary multimodal models and serving as an effective reward signal for steering diverse VLMs.

_Chirag Sehgal and Nikitha SR contributed equally._
