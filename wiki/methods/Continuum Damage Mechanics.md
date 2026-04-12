---
title: Continuum Damage Mechanics
type: method
domain: "Structural Engineering"
sources: ["aci-2001-damage-constitutive-model-rc-fatigue"]
tags: [damage-mechanics, constitutive-modeling, fatigue, concrete]
last_updated: 2026-04-12
---

## Overview

Continuum Damage Mechanics (CDM) is a theoretical framework for modeling the progressive degradation of material properties due to microvoids and microcracks. Originally developed by Kachanov (1961) for creep rupture, it was later formalized by Lemaitre (1992). In CDM, the effect of distributed damage is represented through an effective stress concept and a damage variable that modifies the constitutive stiffness.

## Key Principles

1. **Effective Stress Concept**: The effective stress tensor accounts for the reduction in load-carrying area due to damage:
   {sigma}_eff = [M(omega)]{sigma}

2. **Damage Variable**: A scalar (or tensor) damage variable omega ranges from 0 (undamaged) to 1 (fully damaged), modifying the stiffness matrix:
   [M(omega)] = (1/(1-omega))[I]

3. **Strain Equivalence**: The damaged material under applied stress is equivalent to the undamaged material under effective stress, enabling derivation of the damaged constitutive relationship.

4. **Damage Accumulation**: Under fatigue loading, damage accumulates progressively with each load cycle, leading to stiffness degradation and eventual failure.

## Applications in This Paper

- [[aci-2001-damage-constitutive-model-rc-fatigue]] adopts CDM as the framework for modeling fatigue damage in concrete
- Tensile damage accumulation uses the Molinas-Vega et al. model (Eq. 22)
- Compressive damage accumulation uses the Oh model (Eq. 23)
- The fatigue stiffness matrix is derived as [D_f] = [D_1][M_1(omega)]^{-1}

## Connections

- [[Damage Mechanics]] - Broader concept encompassing CDM
- [[Constitutive Modeling]] - CDM provides constitutive relationships
- [[Finite Element Analysis]] - CDM models are implemented in FE codes
- [[Strength Degradation]] - Phenomenon modeled by CDM
- [[Fatigue Loading]] - Loading condition where CDM damage accumulates
- [[Reinforced Concrete]] - Material system where CDM is applied

## Key References

- Kachanov, L. M., "Rupture Time under Creep Condition," 1961
- Lemaitre, J., A., *Course on Damage Mechanics*, Springer-Verlag, 1992
- Molinas-Vega, I.; Bhatti, M. A.; and Nixon, W. F., "A Nonlinear Fatigue Damage Model for Concrete in Tension," *International Journal for Damage Mechanics*, V. 4, 1995
- Oh, B. H., "Cumulative Damage Theory of Concrete under Variable-Amplitude Fatigue Loading," *ACI Materials Journal*, V. 88, No. 1, 1991