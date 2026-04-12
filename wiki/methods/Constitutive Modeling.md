---
title: Constitutive Modeling
type: method
domain: "Structural Engineering"
sources: ["aci-2001-damage-constitutive-model-rc-fatigue"]
tags: [constitutive-modeling, material-modeling, concrete, damage]
last_updated: 2026-04-12
---

## Overview

Constitutive modeling refers to the mathematical description of material behavior relating stress and strain (or their rates). For concrete under multiaxial stress states and cyclic loading, constitutive models must capture nonlinear response, cracking, crushing, and degradation of stiffness.

## Key Components in This Paper

### Strength Criterion
- A general three-dimensional strength criterion formulated in Haigh-Westergaard coordinates (xi, r, theta)
- Tensile and compressive meridians defined by Eq. (1) and (2)
- Piece-wise linear shape function in the deviatoric plane (Eq. 3a, 3b)

### Stress-Strain Relationship
- Equivalent uniaxial stress-strain model (Tasuji, Slate, and Nilson, 1978)
- Variable tangential Young's modulus derived in principal stress directions (Eq. 12)
- Variable tangential shear modulus (Eq. 14)
- Poisson's ratio treatment varies by stress state (Eq. 8a, 8b)

### Fatigue Constitutive Relationship
- Virgin constitutive relationship adjusted with fatigue damage accumulation
- Fatigue stiffness matrix: [D_f] = [D_1][M_1(omega)]^{-1}
- Reloading and unloading follow elasticity principle with initial Young's modulus

### Post-Failure Behavior
- Cracking: When fatigue tensile strength is reached, stress in the direction is released
- Crushing: When fatigue strength is reached with both principal stresses compressive, stresses are released in both directions

## Connections

- [[Continuum Damage Mechanics]] - Framework for incorporating damage into constitutive models
- [[Finite Element Analysis]] - Numerical implementation of constitutive models
- [[Reinforced Concrete]] - Material for which constitutive models are developed
- [[Fatigue Loading]] - Loading condition requiring specialized constitutive treatment
- [[Susanto Teng]] - Author who developed the strength criterion and constitutive model
- [[Fang Wang]] - Author who contributed to constitutive modeling work

## Key References

- Tasuji, M. E.; Slate, F. O.; and Nilson, A. H., "Stress-Strain Response and Fracture of Concrete in Biaxial Loading," ACI JOURNAL, 1978
- Kupfer, H. B., and Gerstle, K. H., "Behavior of Concrete under Biaxial Stresses," ASCE, 1973
- Liu, T. C. Y.; Nilson, A. H.; and Slate, F. O., "Stress-Strain Response and Fracture of Concrete in Uniaxial and Biaxial Compression," ACI JOURNAL, 1972