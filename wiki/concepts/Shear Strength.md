---
title: "Shear Strength"
type: concept
sources: [["aci-2000-deep-beams-fatigue-web-reinforcement"]]
last_updated: 2026-04-12
---

## Definition

The maximum shear force that a structural member can resist before failure. In [[Deep Beams]], shear strength is governed by the combined contributions of concrete ($V_c$) and web reinforcement ($V_s$).

## ACI Deep Beam Shear Equation

The ACI Code shear strength for deep beams consists of two components:

$$V_n = V_c + V_s$$

Where:
- $V_c$ = concrete contribution (Eq. 7 in the source paper): depends on $\sqrt{f'_c}$, reinforcement ratio $\rho$, and moment-to-shear ratio $M_u/(V_u d)$
- $V_s$ = web reinforcement contribution: depends on bar areas, spacing, orientation, and yield strength

## Fatigue Effects on Shear Strength

Under [[Fatigue Loading]], shear strength progressively decreases:

- **Concrete contribution**: Reduces by factor $(1 - \beta \log N)$ applied to $\sqrt{f'_c}$
- **Steel contribution**: Reduces by factor $(N)^{-\alpha}$ applied to the stress range
- **Minimum load effect**: Higher minimum loads reduce the effective fatigue stress range

## Key Findings from Source Study

- Static shear strength: CO beams ~250-275 kN; CV beams ~412-450 kN; CI beams ~675 kN
- Fatigue shear strength decreases linearly with $\log N$
- [[Web Reinforcement]] significantly increases both static and fatigue shear strength
- Inclined web reinforcement provides the highest shear strength under fatigue

## Connections

- [[aci-2000-deep-beams-fatigue-web-reinforcement]] -- Primary source
- [[Deep Beams]] -- Structural element type
- [[Web Reinforcement]] -- Component contributing to shear strength
- [[Extended ACI Deep Beam Fatigue Equations]] -- Method for predicting fatigue shear strength
- [[Fatigue Loading]] -- Loading condition that degrades shear strength