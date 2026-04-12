---
title: "Extension to Three-Dimensional Fatigue Damage Model"
type: gap
status: open
domain: "Structural Engineering"
sources: ["aci-2001-damage-constitutive-model-rc-fatigue"]
tags: [3d-model, constitutive-modeling, fatigue, damage-mechanics]
last_updated: 2026-04-12
---

## Description

The current paper presents a two-dimensional (plane stress) damage constitutive model for reinforced concrete under fatigue loading. The authors note that the strength criterion is formulated as a general three-dimensional criterion (in Haigh-Westergaard coordinates), and the two-dimensional version is treated as a subset with appropriate stress components set to zero. However, the full extension to a general three-dimensional constitutive model for fatigue loading has not been developed.

## Context

- The three-dimensional strength criterion (Eq. 1-4) already exists
- Damage accumulation models (tension: Eq. 22, compression: Eq. 23) are uniaxial formulations extended to two dimensions
- The finite element implementation currently handles plane stress only
- Extension to 3D would require generalization of damage accumulation to three principal stress directions

## Significance

A three-dimensional fatigue damage model would enable analysis of:
- Shells and plates under combined loading
- Three-dimensional stress states in structural connections
- Complex geometries where plane stress assumptions are inadequate
- Bridge decks, offshore structures, and other 3D RC elements under fatigue

## Related Work

- Wang, F., "Nonlinear Finite Element Analysis of RC Plate and Shell Using Unified Strength Theory," PhD thesis, NTU, 1998 (3D static)
- Wang, F.; Teng, S.; and Fan, S. C., "Softened Damage Model for FE Analysis of Structural Concrete Deep Beams," ACI Structural Journal, 2001

## Connections

- [[Continuum Damage Mechanics]] - Framework that would be extended to 3D
- [[Constitutive Modeling]] - Requires 3D constitutive relationships
- [[Finite Element Analysis]] - Requires 3D element implementation
- [[Susanto Teng]] - Potential author for future 3D model development
- [[Fang Wang]] - Potential author for future 3D model development