---
title: Finite Element Analysis
type: method
domain: "Structural Engineering"
sources: ["aci-2001-damage-constitutive-model-rc-fatigue"]
tags: [finite-element, numerical-analysis, structural-analysis, concrete]
last_updated: 2026-04-12
---

## Overview

Finite Element Analysis (FEA) is a numerical method for solving complex structural problems by discretizing the domain into elements and solving governing equations. For reinforced concrete under fatigue loading, FEA must incorporate nonlinear material behavior, progressive damage, and cycle-by-cycle stiffness degradation.

## Implementation in This Paper

### Mesh and Elements
- 19 x 8 mesh of four-node quadrilateral elements for all beams
- Concentrated loads applied at top surface
- Supports represented by restrained nodes

### Analysis Procedure
1. **Virgin load cycle**: Nonlinear analysis using uniaxial stress-equivalent strain relationship (Eq. 12) to update tangential stiffness. Cracks recorded.
2. **Specific fatigue load cycles** (see Fig. 4 flowchart):
   - Lower bound of cyclic load range applied as first load step (elasticity matrix)
   - Second load step uses a nominal load increment with stiffness matrix [D_1]
   - Irreversible strains from load repetitions calculated (Eq. 18, 19)
   - Subsequent load steps update damage matrix per cycle count
   - Elasticity matrix uses initial Young's modulus
   - Crack checking against fatigue tensile strengths (Eq. 17)
   - Stiffness matrix transformed from principal to global coordinates (Eq. 15)

### Parameters
- Initial Young's modulus of concrete: 30 GPa
- Young's modulus of steel reinforcement: 210 GPa
- Load increment: 5% of experimental ultimate load
- Maximum iterations per load step: 20
- Equilibrium tolerance: 0.5%

## Connections

- [[Continuum Damage Mechanics]] - Damage model implemented within FEA framework
- [[Constitutive Modeling]] - Material models implemented as FEA subroutines
- [[Reinforced Concrete]] - Material system analyzed
- [[Deep Beam]] - Structural element analyzed
- [[Susanto Teng]] - Author implementing FEA
- [[Fang Wang]] - Author developing constitutive model for FEA

## Key References

- Wang, F.; Teng, S.; and Fan, S. C., "Softened Damage Model for Finite Element Analysis of Structural Concrete Deep Beams," ACI Structural Journal, 2001