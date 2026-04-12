---
title: "Semianalytical Method"
type: method
domain: "Structural Engineering"
description: "A hybrid analytical-numerical approach where governing equations are derived from physical principles (e.g., force equilibrium, constitutive laws) and solved numerically for specific cases."
sources: [["zhang-2001-fatigue-size-effect-concrete"]]
related_methods: ["Finite Element Method", "Fracture Mechanics Analysis"]
tags: []
last_updated: 2026-04-12
---

## Overview

The semianalytical method combines analytical derivation of governing equations with numerical solution techniques. In the context of fatigue modeling of concrete, this approach derives equilibrium and compatibility equations from mechanics principles and then solves them using iterative numerical schemes.

## Application in [[zhang-2001-fatigue-size-effect-concrete]]

Zhang, Li, and Stang (2001) developed a semianalytical model for fatigue in bending of concrete based on:

1. **Force equilibrium** in the critical cracked section (horizontal force balance and moment balance)
2. **Constitutive laws**: Power-function aggregate bridging model (Stang 1992) for monotonic loading and logarithmic degradation model for cyclic loading
3. **Linear crack opening profile** assumption: `w = delta * (1 - x/(alpha*H))`
4. **Superposition principle** for CMOD calculation with modified Tada (1985) functions
5. **Bisection iteration** scheme for solving the nonlinear system at each load cycle

### Solution Procedure

- For each cycle increment, the fracture zone is divided into sections with different fatigue histories
- Bridging laws with appropriate cycle counts are applied in each section
- Crack length and CMOD are determined by solving equilibrium equations
- The procedure continues until load capacity drops with increasing crack length (fatigue failure)

## Advantages

- Physically grounded: based on measurable constitutive relationships
- Computationally efficient compared to full finite element analysis
- Provides insight into crack growth mechanisms and bridging degradation
- Captures size effect naturally through the equilibrium/geometry formulation

## Limitations

- Requires empirical input for bridging model parameters (d0, gamma, p, w0)
- Assumes single dominant crack; does not capture distributed microcracking
- Currently limited to simple geometries (rectangular beams under three-point bending)

## Connections

- [[Fatigue Testing]] -- provides experimental data for model calibration and validation
- [[Crack Bridging]] -- constitutive relationship at the core of the method
- [[Size Effect]] -- emerges naturally from the semianalytical formulation
- [[S-N Curve]] -- output of the fatigue model