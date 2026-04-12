---
title: Strength Degradation
type: concept
domain: "Structural Engineering"
sources: ["aci-2001-damage-constitutive-model-rc-fatigue"]
tags: [strength, degradation, fatigue, material-behavior]
last_updated: 2026-04-12
---

## Overview

Strength degradation under fatigue loading refers to the progressive reduction in material strength with increasing number of load cycles. Both concrete and reinforcing steel experience this phenomenon, though through different mechanisms. Understanding and modeling strength degradation is essential for predicting fatigue life of reinforced concrete structures.

## Concrete Strength Degradation

### Uniaxial Compressive Fatigue Strength
The Tepfers-Kutti relationship (Eq. 16) models the reduction in compressive strength:
log N_f = (1/beta) * (1 - f_max/f_cu) / (1 - f_min/f_max)
- beta ranges from 0.064 to 0.080 (average 0.072 adopted)
- f_max = cyclic peak stress, f_min = cyclic minimum stress
- f_cu = static cube compressive strength

### Uniaxial Tensile Fatigue Strength
A similar relationship (Eq. 17) based on Tepfers and Kutti:
log N_f = (1/beta) * (1 - (f_max - f_min)/(f_min(1 - f_min/f_t)))
- f_t = static tensile strength

### Biaxial Fatigue Strength
- Assumption: Fatigue strength in biaxial stress states has the same ratio to uniaxial fatigue strength as in static loading
- Two-dimensional fatigue envelope = uniaxial fatigue strength x static biaxial/axial strength ratio
- Supported by Leonard and Jeragh's (1982) biaxial compression fatigue tests

## Steel Strength Degradation

- Fatigue stress range related to number of cycles by: sigma_r = C_1 * N^{-alpha}
- Before fatigue strength reached: linear elastic stress-strain behavior
- At fatigue strength: brittle failure with complete loss of load-carrying capacity
- No intermediate degradation modeled for steel

## Stiffness Degradation

- Stiffness progressively reduces with load repetitions due to damage accumulation
- Modeled through damage variable omega in the constitutive stiffness matrix
- Reloading/unloading follows initial Young's modulus but with reduced effective stiffness

## Connections

- [[Damage Mechanics]] - Mechanism causing strength degradation
- [[Fatigue Loading]] - Loading condition producing degradation
- [[Constitutive Modeling]] - Mathematical description of degraded behavior
- [[Continuum Damage Mechanics]] - Framework incorporating damage into strength models
- [[Reinforced Concrete]] - Material exhibiting strength degradation

## Key References

- Tepfers, R., and Kutti, T., "Fatigue of Strength of Plain, Ordinary, and Lightweight Concrete," ACI JOURNAL, 1979
- Leonard, A. T., and Jeragh, A. A., "Fatigue of Plain Concrete Subjected to Biaxial-Cyclical Loading," 1982
- Tilly, G. P., and Moss, D. S., "Long Endurance Fatigue of Steel Reinforcement," 1982