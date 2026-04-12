---
title: "Fatigue Loading"
type: concept
sources: [["aci-2000-deep-beams-fatigue-web-reinforcement"]]
last_updated: 2026-04-12
---

## Definition

Repeated cyclic loading applied to a structural element over many cycles (from hundreds to millions), leading to progressive material degradation and potential failure at stress levels below the static ultimate strength.

## Context in Deep Beams

In the study by [[Susanto Teng]] et al. (2000), [[Deep Beams]] were subjected to fatigue loading at load ranges expressed as a percentage of the ultimate static strength:

- **CO series** (no web reinforcement): 20-60% and 30-70% load ranges
- **CV series** (vertical web reinforcement): 20-50% and 20-70% load ranges
- **CI series** (inclined web reinforcement): 30-60%, 30-70%, and 30-80% load ranges

Load frequency was approximately 1 Hz. Tests ran up to 2-3 million cycles.

## Key Effects on Deep Beams

1. **Progressive stiffness degradation**: Shear stiffness decreases with each cycle, especially after diagonal cracking
2. **Increasing deflection and crack width**: Midspan deflection increases ~20% prior to fatigue failure
3. **Decreasing shear strength**: Fatigue strength decreases linearly with log N
4. **Failure mode shift**: Under fatigue, beams with inclined web reinforcement can shift from shear failure to flexural failure because fatigue damages flexural bars more severely than shear capacity
5. **Three-phase degradation**: (i) initial rapid damage, (ii) steady-state accumulation, (iii) rapid failure

## Fatigue Models Used

- **Concrete fatigue**: Tepfers-Kutti model (logarithmic) and Kakuta-Okamura-Kohno model
- **Steel fatigue**: Tilly-Moss model (power-law)

## Connections

- [[aci-2000-deep-beams-fatigue-web-reinforcement]] -- Primary source
- [[S-N Curve]] -- Representation of fatigue strength
- [[Shear Strength]] -- Property degraded by fatigue
- [[Web Reinforcement]] -- Mitigates fatigue degradation
- [[Fatigue Testing Of Deep Beams]] -- Experimental method