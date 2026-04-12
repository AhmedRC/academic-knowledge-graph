---
title: "AI Brain Overview"
type: synthesis
tags: []
sources:
  - "[[aci-2000-deep-beams-fatigue-web-reinforcement]]"
  - "[[aci-2001-damage-constitutive-model-rc-fatigue]]"
  - "[[zhang-2001-fatigue-size-effect-concrete]]"
last_updated: 2026-04-12
---

# AI Brain Overview

This is a living synthesis of all academic papers ingested into the AI Brain wiki. It evolves with every new source, reflecting the current state of knowledge across the collection.

## Current State

3 papers ingested, all in the domain of **reinforced concrete fatigue behavior**. The collection spans experimental, numerical, and analytical approaches to understanding how RC and plain concrete structures respond to cyclic loading.

## Research Themes

### Fatigue Behavior of RC Deep Beams
The wiki covers experimental investigation of RC deep beams under fatigue loading ([[aci-2000-deep-beams-fatigue-web-reinforcement]]), examining how web reinforcement arrangements (vertical, inclined, or none) affect structural response. Key findings: fatigue life decreases with stress range, web reinforcement significantly improves fatigue performance, and inclined web reinforcement is most effective for controlling crack width under cyclic loading.

### Constitutive Modeling of Fatigue Damage
A numerical framework for predicting fatigue response of RC structures using continuum damage mechanics ([[aci-2001-damage-constitutive-model-rc-fatigue]]). The model combines uniaxial strength degradation with a 2D plane-stress damage model, validated against experimental deep beam data. It captures progressive stiffness degradation, strength envelope changes, and post-failure behavior.

### Size Effect on Concrete Fatigue
A semianalytical approach to predicting fatigue life across different structural sizes ([[zhang-2001-fatigue-size-effect-concrete]]). The study demonstrates that size effect exists in fatigue — larger specimens show lower fatigue strength at the same stress ratio — and provides a methodology based on fracture mechanics and crack bridging theory to account for this effect.

## Key Findings Across Sources

1. **Fatigue degrades both strength and stiffness** — All three papers confirm progressive degradation under cyclic loading. The damage model quantifies this via a damage variable D that increases monotonically with cycles.

2. **Web reinforcement type matters** — Inclined web reinforcement outperforms vertical-only for fatigue performance in deep beams, reducing crack widths and improving fatigue life.

3. **Size effect applies to fatigue** — Larger concrete specimens fail at fewer cycles at the same stress ratio. The S-N curve shifts downward with increasing beam depth.

4. **S-N curves are the primary characterization tool** — All three papers use S-N relationships to characterize fatigue behavior, but with different formulations (extended ACI, damage-based, and size-adjusted respectively).

5. **Numerical models can capture observed behavior** — The 2D damage constitutive model successfully predicts load-deflection response, crack patterns, and fatigue life in deep beams, though with some conservative assumptions.

## Contradictions Between Sources

1. **Fatigue failure mode in deep beams** — The experimental paper ([[aci-2000-deep-beams-fatigue-web-reinforcement]]) suggests that deep beams under fatigue fail in shear (diagonal cracking), while the analytical size effect paper ([[zhang-2001-fatigue-size-effect-concrete]]) primarily addresses flexural fatigue. This raises the question of whether shear or flexural fatigue dominates in deep beams, which remains unresolved.

2. **Conservatism of ACI fatigue predictions** — The extended ACI deep beam fatigue equations ([[aci-2000-deep-beams-fatigue-web-reinforcement]]) are noted to be conservative, while the damage model ([[aci-2001-damage-constitutive-model-rc-fatigue]]) aims for more precise prediction. The trade-off between conservative design equations and accurate modeling is an ongoing tension.

## Open Questions & Gaps

The wiki has identified 12 research gaps. The most critical are:

1. **Size effect in fatigue is under-studied** — Limited experimental data on how structural size affects fatigue life ([[lack-of-fatigue-size-effect-experiments]])
2. **Variable-amplitude loading is not validated** — Both the experimental study and the constitutive model only consider constant-amplitude fatigue ([[variable-amplitude-fatigue]], [[variable-amplitude-fatigue-in-deep-beams]])
3. **The 2D model needs 3D generalization** — The constitutive model is limited to plane stress conditions ([[2d-to-3d-fatigue-model-extension]])
4. **Bond-slip behavior under fatigue is ignored** — Perfect bond assumption needs relaxation for realistic modeling ([[bond-slip-fatigue-modeling]])