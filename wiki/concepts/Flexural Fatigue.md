---
title: "Flexural Fatigue"
type: concept
domain: "Structural Engineering"
description: "Fatigue behavior of structural elements under cyclic bending (flexural) loading. Characterized by progressive crack growth from the tension face through the beam depth, governed by bridging degradation in the fracture process zone."
sources: [["zhang-2001-fatigue-size-effect-concrete"]]
related_concepts: ["Fatigue Life", "Size Effect", "Crack Bridging", "S-N Curve"]
tags: []
last_updated: 2026-04-12
---

## Overview

Flexural fatigue refers to the progressive deterioration and eventual failure of a structural element under repeated bending loads. For concrete beams, this involves the initiation and growth of a tensile crack from the bottom face upward through the beam depth, with aggregate bridging across the crack providing residual resistance that degrades under cyclic loading.

## Mechanism in Concrete

From [[zhang-2001-fatigue-size-effect-concrete]], the flexural fatigue process in concrete involves:

1. **Elastic stage**: Before first crack, behavior is linear elastic
2. **Fictitious crack development**: After tensile strength is reached at the extreme fiber, a process zone develops with aggregate bridging
3. **Cyclic bridging degradation**: Under repeated loading, aggregate bridging stress degrades logarithmically with cycle count, causing the crack to propagate
4. **Three-stage crack growth**:
   - Decelerated stage: Crack growth rate decreases as bridging is strongest
   - Steady-state stage: Constant crack growth rate
   - Accelerated stage: Rapid crack growth leading to failure

## Modeling Approach

The semianalytical model by Zhang, Li, and Stang (2001) treats the cracked beam section using:

- Force equilibrium across the critical section
- Moment equilibrium across the critical section
- Linear crack opening profile
- Cyclic bridging law: `sigma_N / sigma_1 = 1 - d * log(N)`
- Degradation factor: `d = d0 + gamma * w_max`

## Key Results

- S-N curves in flexural fatigue are approximately linear on semi-log scale
- Size effect in flexural fatigue is more complex than in monotonic loading
- Critical fatigue crack length is always less than monotonic critical crack length
- Envelope curve concept from compression fatigue does not apply to flexural fatigue

## Practical Applications

- Concrete bridges under traffic loading
- Offshore concrete structures under wave loading
- Concrete pavements under vehicular loading
- Airport pavements under aircraft loading
- Machine foundations under dynamic loading

## Connections

- [[Fatigue Life]] -- number of cycles to failure under flexural fatigue
- [[Size Effect]] -- flexural fatigue performance is size dependent
- [[Crack Bridging]] -- mechanism governing crack resistance in flexural fatigue
- [[S-N Curve]] -- representation of flexural fatigue performance
- [[Concrete]] -- material exhibiting flexural fatigue behavior
- [[Semianalytical Method]] -- modeling approach used