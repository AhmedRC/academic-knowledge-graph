---
title: Damage Mechanics
type: concept
domain: "Structural Engineering"
sources: ["aci-2001-damage-constitutive-model-rc-fatigue"]
tags: [damage, microcracking, material-degradation, continuum-mechanics]
last_updated: 2026-04-12
---

## Overview

Damage mechanics is the study of how distributed microdefects (microvoids, microcracks) in a material accumulate and lead to progressive degradation of mechanical properties. In the context of concrete under fatigue loading, damage propagation is associated with the development and coalescence of microcracks, leading to stiffness reduction and eventual failure.

## Key Concepts

### Damage Variable (omega)
- A scalar or tensor variable ranging from 0 (undamaged) to 1 (fully damaged)
- Represents the density of microdefects in the material
- Modifies the effective stiffness of the material

### Effective Stress
- The stress carried by the undamaged portion of the material
- Related to the nominal (Cauchy) stress through the damage matrix: {sigma}_eff = [M(omega)]{sigma}
- For isotropic damage: [M(omega)] = (1/(1-omega))[I]

### Damage Accumulation Under Fatigue
- **Tensile damage** (Molinas-Vega et al., 1995):
  omega = alpha_0 + alpha_1 * sigma_rmax * sigma_rmin + alpha_2 * (sigma_rmax - sigma_rmin)^2
- **Compressive damage** (Oh, 1991):
  omega = a_3*(N/Nf)^3 + a_2*(N/Nf)^2 + a_1*(N/Nf)
- Both models capture nonlinear damage progression from early cycles to failure

### Stiffness Degradation
- The fatigue stiffness matrix incorporates damage: [D_f] = [D_1][M_1(omega)]^{-1}
- Progressive damage leads to decreasing stiffness with each load cycle
- Reloading/unloading follows elasticity principle with initial modulus but increased damage

## Connections

- [[Continuum Damage Mechanics]] - Formal mathematical framework for damage mechanics
- [[Constitutive Modeling]] - Damage mechanics informs constitutive relationships
- [[Strength Degradation]] - Observable consequence of damage accumulation
- [[Fatigue Loading]] - Primary mechanism driving damage accumulation
- [[Reinforced Concrete]] - Material where damage mechanics is applied

## Key References

- Kachanov, L. M., "Rupture Time under Creep Condition," 1961
- Lemaitre, J., *Course on Damage Mechanics*, 1992
- Molinas-Vega et al., "A Nonlinear Fatigue Damage Model for Concrete in Tension," 1995
- Oh, B. H., "Cumulative Damage Theory of Concrete under Variable-Amplitude Fatigue Loading," 1991