---
title: "Fracture Mechanics"
type: concept
domain: "Structural Engineering"
description: "The field concerned with the study of crack propagation in materials, using energy balance and stress intensity concepts. For concrete, nonlinear fracture mechanics with a process zone is required because the process zone is large relative to structural dimensions."
sources: [["zhang-2001-fatigue-size-effect-concrete"]]
related_concepts: ["Size Effect", "Crack Bridging", "Flexural Fatigue"]
tags: []
last_updated: 2026-04-12
---

## Overview

Fracture mechanics provides the theoretical framework for understanding crack growth and failure in concrete. Because concrete exhibits a large fracture process zone relative to structural dimensions, linear elastic fracture mechanics (LEFM) is inadequate, and nonlinear approaches incorporating the process zone (fictitious crack model, cohesive zone model) are required.

## Relevance to [[zhang-2001-fatigue-size-effect-concrete]]

The semianalytical model in this paper is grounded in fracture mechanics principles:

1. **Fictitious crack model** (Hillerborg et al. 1976): The crack is modeled with a stress-free zone and a process zone (fictitious crack) where bridging stresses act
2. **Process zone**: The region behind the crack tip where aggregate bridging provides residual tensile resistance
3. **Size effect**: The finite extent of the process zone relative to beam size gives rise to size-dependent behavior
4. **CMOD**: Crack mouth opening displacement serves as a measurable indicator of crack state

## Key Distinctions from LEFM

The Paris Law (Paris and Erdogan 1963) has been applied to concrete fatigue (Bazant and Xu 1991; Bazant and Schell 1993), but:

- LEFM assumes crack growth is governed by the stress intensity factor alone
- Concrete's large process zone makes LEFM-based approaches questionable
- The present model uses the physically-based cyclic bridging law instead
- The bridging law captures the fundamental mechanism of fatigue crack growth

## Connections

- [[Size Effect]] -- arises from the finite process zone in concrete fracture
- [[Crack Bridging]] -- mechanism active in the process zone
- [[Semianalytical Method]] -- uses fracture mechanics framework
- [[Flexural Fatigue]] -- application domain
- [[Concrete]] -- quasi-brittle material requiring nonlinear fracture mechanics