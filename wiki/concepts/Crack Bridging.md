---
title: "Crack Bridging"
type: concept
domain: "Fracture Mechanics"
description: "The mechanism by which aggregates (in plain concrete) or fibers (in FRC) bridge across a crack, providing residual tensile resistance after the matrix cracks. This bridging stress degrades under cyclic loading, which is the fundamental driver of fatigue crack growth."
sources: [["zhang-2001-fatigue-size-effect-concrete"]]
related_concepts: ["Fatigue Life", "Flexural Fatigue", "Size Effect"]
tags: []
last_updated: 2026-04-12
---

## Overview

Crack bridging is the primary toughening mechanism in concrete. When a crack forms, aggregates spanning the crack faces continue to carry tensile stress through friction, interlock, and bond at the aggregate-matrix interface. This bridging stress decreases with increasing crack width (monotonic softening) and further decreases with repeated loading (cyclic degradation).

## Monotonic Bridging Law

The aggregate bridging stress is modeled using the power-function relationship proposed by Stang (1992):

`sigma = sigma_t / (1 + (w/w0)^p)`

where:
- `sigma_t` = maximum bridging stress at w = 0 (equal to tensile strength)
- `w0` = crack width when stress drops to half of sigma_t (0.015 mm)
- `p` = shape factor (1.2)
- `w` = crack width

This model fits a wide range of experimental data for normal and high-strength concrete.

## Cyclic Bridging Degradation

Under cyclic loading, the bridging stress degrades logarithmically:

`sigma_N / sigma_1 = 1 - d * log(N)` for `d * log(N) < 1`
`sigma_N / sigma_1 = 0` for `d * log(N) >= 1`

The degradation factor `d` depends on maximum crack width:
`d = d0 + gamma * w_max`

where:
- `d0 = 0.08` for `w_max <= 0.016 mm`, `d0 = 0.14` for `w_max > 0.016 mm`
- `gamma = 4 mm^-1` for `w_max <= 0.016 mm`, `gamma = 0.12 mm^-1` for `w_max > 0.016 mm`

## Physical Mechanism of Degradation

The bridging degradation under cyclic loading is caused by:

1. **Bond crack growth**: Opening and growth of microcracks at aggregate-cement paste interfaces
2. **Reversed aggregate movement**: Sliding along interfaces during loading-unloading cycles
3. **Aggregate surface abrasion**: Wear of aggregate surfaces under repeated contact
4. **Interface damage**: Progressive deterioration of the weakest phase in concrete

## Role in Fatigue

Crack bridging degradation is the fundamental driver of fatigue crack growth in concrete:

- As bridging stress decreases with cycling, the crack must grow further to re-establish equilibrium
- The crack growth rate is controlled by how quickly bridging degrades
- Larger cracks (in larger beams) experience more bridging degradation, leading to faster crack growth and shorter fatigue life

## Connections

- [[Flexural Fatigue]] -- bridging degradation drives fatigue crack growth
- [[Fatigue Life]] -- bridging degradation rate controls fatigue life
- [[Size Effect]] -- differential bridging degradation across beam sizes causes size effect in fatigue
- [[Concrete]] -- material where aggregate bridging is the primary toughening mechanism
- [[Semianalytical Method]] -- uses bridging law as fundamental constitutive input
- [[Jun Zhang]], [[Henrik Stang]] -- researchers who characterized and modeled bridging behavior