---
title: "Concrete"
type: material
category: "Construction Material"
description: "A composite material composed of cement paste, fine aggregates (sand), coarse aggregates (gravel/crushed stone), and water. Exhibits quasi-brittle fracture behavior with a large process zone."
sources: [["zhang-2001-fatigue-size-effect-concrete"]]
properties:
  typical_elastic_modulus: "30 GPa"
  typical_tensile_strength: "5.2 MPa"
  typical_compressive_strength: "31-53 MPa"
tags: []
last_updated: 2026-04-12
---

## Overview

Concrete is the most widely used construction material. From a fracture mechanics perspective, concrete is a quasi-brittle material characterized by a significant fracture process zone where aggregate bridging, microcracking, and other toughening mechanisms operate. This process zone gives rise to size effect in structural behavior.

## Material Phases and Fatigue Mechanism

Concrete's material phases can be broadly classified as:

- **Cement paste**: The binding matrix
- **Aggregates**: Fine (sand) and coarse (gravel/crushed stone) inert filler
- **Interfacial Transition Zone (ITZ)**: The region between aggregate and cement paste, generally the weakest phase

Under fatigue loading, the following microscopic changes occur:

1. Opening and growth of bond cracks at aggregate-cement paste interfaces
2. Reversed movement of aggregates along interfaces
3. Aggregate surface abrasion
4. Damage to aggregate-matrix interfaces under repeated loading

These microscopic changes lead to macroscopic degradation of aggregate bridging stress, which in turn drives fatigue crack growth.

## Key Properties from [[zhang-2001-fatigue-size-effect-concrete]]

| Parameter | Value |
|-----------|-------|
| Elastic modulus (E) | 30 GPa |
| Tensile strength (sigma_t) | 5.2 MPa |
| Compressive strength (sigma_c) | 53.22 MPa |
| Bridging shape factor (p) | 1.2 |
| Reference crack width (w0) | 0.015 mm |
| Degradation factor d0 | 0.08 (wmax <= 0.016 mm) / 0.14 (wmax > 0.016 mm) |
| Degradation slope gamma | 4 mm^-1 (wmax <= 0.016 mm) / 0.12 mm^-1 (wmax > 0.016 mm) |

## Fatigue Behavior

- Under cyclic tensile/flexural loading, aggregate bridging stress degrades logarithmically with number of cycles
- Three-stage fatigue crack growth: decelerated, steady-state, accelerated
- Fatigue life (S-N curves) is size dependent
- The fracture process zone gives rise to significant size effect in both monotonic and fatigue loading

## Connections

- [[Size Effect]] -- fundamental consequence of concrete's quasi-brittle nature
- [[Crack Bridging]] -- key toughening mechanism that degrades under fatigue
- [[Flexural Fatigue]] -- primary loading condition studied
- [[Fatigue Life]] -- performance metric for concrete under cyclic loading
- [[S-N Curve]] -- representation of fatigue performance
- [[Jun Zhang]], [[Victor C. Li]], [[Henrik Stang]] -- researchers who studied concrete fatigue in this paper