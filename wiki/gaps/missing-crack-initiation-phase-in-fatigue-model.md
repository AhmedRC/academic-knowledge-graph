---
title: "Missing Crack Initiation Phase in Fatigue Model"
type: gap
status: open
domain: "Structural Engineering"
description: "The semianalytical fatigue model only addresses the crack growth phase (N_cg) and does not account for the crack initiation phase (N_ci). When maximum load is below the first crack load, the total fatigue life includes both phases, but N_ci is not modeled."
sources: [["zhang-2001-fatigue-size-effect-concrete"]]
related_concepts: ["Fatigue Life", "Flexural Fatigue"]
tags: []
last_updated: 2026-04-12
---

## Gap Description

The model presented in Zhang, Li, and Stang (2001) focuses exclusively on the crack growth phase of fatigue life (N_cg), i.e., the case where M_max >= M_fc. However:

- When M_max < M_fc, total fatigue life is N_t = N_ci + N_cg
- The crack initiation phase (N_ci) is dependent on microcracking in the material, influenced by microstructure (water/cement ratio, aggregate properties, pore structure)
- N_ci is not modeled or predicted by the current approach
- For low stress levels, N_ci may dominate total fatigue life

## Why This Matters

- Many service conditions involve stress levels below the first crack load
- Ignoring N_ci may lead to non-conservative fatigue life predictions
- The relative importance of N_ci vs. N_cg changes with stress level
- A complete fatigue life model should address both phases

## Potential Research Directions

1. Develop models for microcrack initiation under cyclic loading
2. Characterize N_ci experimentally through acoustic emission or other monitoring techniques
3. Investigate the relative contributions of N_ci and N_cg across different stress levels and beam sizes
4. Integrate crack initiation models with the existing crack growth model

## Connections

- [[Fatigue Life]] -- incomplete without crack initiation phase
- [[Flexural Fatigue]] -- loading condition where crack initiation matters
- [[Semianalytical Method]] -- approach that could be extended to include N_ci
- [[zhang-2001-fatigue-size-effect-concrete]] -- source identifying this gap