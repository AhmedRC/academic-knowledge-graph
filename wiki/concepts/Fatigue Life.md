---
title: "Fatigue Life"
type: concept
domain: "Structural Engineering"
description: "The number of load cycles a material or structure can sustain before failure under cyclic loading. For concrete, fatigue life is typically represented by S-N curves and is influenced by stress level, stress ratio, specimen size, and material properties."
sources: [["zhang-2001-fatigue-size-effect-concrete"]]
related_concepts: ["Size Effect", "S-N Curve", "Flexural Fatigue"]
tags: []
last_updated: 2026-04-12
---

## Overview

Fatigue life (N) is the total number of cycles a specimen or structure can endure before fatigue failure under a given cyclic loading condition. For concrete under cyclic bending, fatigue life is expressed through S-N (Wohler) curves relating maximum stress to number of cycles to failure.

## Components of Fatigue Life

From [[zhang-2001-fatigue-size-effect-concrete]]:

- **N_t** = Total fatigue life
- **N_ci** = Fatigue life component for crack initiation (when M_max < M_fc)
- **N_cg** = Fatigue life component for crack growth

When maximum bending moment exceeds the first crack moment (M_max >= M_fc):
`N_t = N_cg` -- only the crack growth phase contributes

When maximum bending moment is below the first crack moment (M_max < M_fc):
`N_t = N_ci + N_cg` -- both phases contribute

## Size Dependence

Fatigue life in bending is strongly size dependent:

- **Larger beams** have shorter fatigue lives under the same absolute maximum flexural stress
- **Larger beams** have longer fatigue lives when stress is normalized by MOR
- This dual nature of size effect in fatigue has important design implications

## Factors Affecting Fatigue Life

1. **Maximum stress level**: Higher stress -> shorter fatigue life (linear on semi-log S-N plot)
2. **Minimum stress level (R-ratio)**: Affects bridging degradation rate
3. **Specimen size**: Larger specimens -> shorter fatigue life at same absolute stress
4. **Material properties**: Tensile strength, bridging parameters, elastic modulus
5. **Crack bridging degradation**: Governed by the cyclic bridging law

## Connections

- [[Size Effect]] -- fatigue life is size dependent
- [[S-N Curve]] -- graphical representation of fatigue life
- [[Flexural Fatigue]] -- loading condition for fatigue life determination
- [[Crack Bridging]] -- degradation mechanism controlling fatigue crack growth life
- [[Concrete]] -- material whose fatigue life is studied