---
title: "Extended ACI Deep Beam Fatigue Equations"
type: method
sources: [["aci-2000-deep-beams-fatigue-web-reinforcement"]]
last_updated: 2026-04-12
---

## Description

An analytical method that extends the ACI Code design equations for deep beams to account for fatigue loading effects. The approach modifies the concrete contribution ($V_c$) and web reinforcement contribution ($V_s$) to the shear strength by incorporating fatigue degradation models for both concrete and steel reinforcement.

## Theoretical Basis

The method integrates two established fatigue models into the ACI deep beam shear equations:

1. **Concrete fatigue model** (Tepfers & Kutti, 1979): Relates fatigue stress range to number of cycles via a logarithmic relationship with the material constant $\beta$.
2. **Steel fatigue model** (Tilly & Moss, 1982): Relates fatigue stress range to number of cycles via a power-law relationship with material constants $K$, $\delta$ (or $\alpha = 1/\delta$).

## Key Equations

- **Eq. (8)** -- Fatigue shear contribution of concrete ($V_{r,c}$): Modifies the ACI $V_c$ formula by replacing $\sqrt{f'_c}$ with $\sqrt{(1-\beta \log N) f'_c}$ and adjusting the aggregate interlock term for the minimum-to-maximum load ratio.
- **Eq. (10)** -- Fatigue shear contribution of web reinforcement ($V_{r,s}$): Modifies $V_s$ by incorporating the steel fatigue degradation factor $(1 - V_{min}/V_u)$ and the S-N power law $(N)^{-\alpha}$.
- **Eq. (11)** -- Total fatigue load range: $V_r = V_{r,c} + V_{r,s}$
- **Eq. (12)** -- Definition: $V_r = V_{max} - V_{min}$

## Calibrated Parameters

- $\alpha = 0.12$ (steel fatigue constant)
- $\beta = 0.059$ (concrete fatigue constant)

Calibrated using 24 beam tests (12 from the current study at a/h = 1.5, and 12 from the authors' previous study at a/h = 1.0).

## Validation

The extended equations predict approximately 77% of experimental fatigue strength on average (range: 70-94%), providing a reasonably safe and uniform safety margin for any number of load cycles.

## Limitations

- Calibrated only for a/h ratios of 1.0 and 1.5
- Conservative predictions may lead to over-design
- Does not address flexural fatigue failure mode

## Connections

- [[aci-2000-deep-beams-fatigue-web-reinforcement]] -- Source paper proposing this method
- [[Shear Strength]] -- Primary structural property predicted
- [[Deep Beams]] -- Structural element type
- [[S-N Curve]] -- Underlying fatigue model representation
- [[Fatigue Loading]] -- Loading condition addressed