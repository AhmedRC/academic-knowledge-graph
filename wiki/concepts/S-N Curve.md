---
title: "S-N Curve"
type: concept
sources: [["aci-2000-deep-beams-fatigue-web-reinforcement"]]
last_updated: 2026-04-12
---

## Definition

The S-N curve (also called the Wohler curve or fatigue strength curve) is a graphical representation of the relationship between the stress or load range (S) and the number of cycles to failure (N). In fatigue analysis, it is typically plotted as fatigue strength versus log N.

## Application in Source Study

The paper demonstrates that the fatigue strength of [[Deep Beams]] varies linearly with $\log N$ (Fig. 11), regardless of the type of [[Web Reinforcement]] provided. This linear relationship supports the use of logarithmic fatigue models for both concrete and steel:

- **Concrete fatigue** (Tepfers-Kutti): $\log N = (1/\beta) \cdot [(f_{max} - f_{min})/(f_{max} - f_{min}/f_{cu})]$ -- a logarithmic relationship between stress range and number of cycles
- **Steel fatigue** (Tilly-Moss): $\sigma_r = C \cdot (N)^{-\alpha}$ -- a power-law (inverse log-linear) relationship between stress range and number of cycles

Both models are incorporated into the [[Extended ACI Deep Beam Fatigue Equations]].

## Three-Phase Degradation

The S-N behavior in deep beams shows three distinct phases:

1. **Initial phase** (first few cycles): Rapid increase in deflection and crack width
2. **Steady-state phase** (~5% to ~80-90% of fatigue life): Gradual, approximately linear increase on log scale
3. **Failure phase** (final ~10-20%): Rapid increase in deflection and crack width leading to failure

## Connections

- [[aci-2000-deep-beams-fatigue-web-reinforcement]] -- Primary source (Fig. 11)
- [[Fatigue Loading]] -- Loading condition represented by S-N curves
- [[Shear Strength]] -- Property plotted on the vertical axis
- [[Extended ACI Deep Beam Fatigue Equations]] -- Method incorporating S-N relationships