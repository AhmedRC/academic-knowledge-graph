---
title: "Envelope Curve Validity in Flexural Fatigue"
type: gap
status: open
domain: "Structural Engineering"
description: "The widely accepted concept that the fatigue envelope curve coincides with the monotonic loading curve is questioned for flexural and tensile fatigue of concrete. Bridging stress degradation in the fracture zone means the monotonic curve cannot serve as an envelope."
sources: [["zhang-2001-fatigue-size-effect-concrete"]]
related_concepts: ["Crack Bridging", "Flexural Fatigue", "Fatigue Life"]
tags: []
last_updated: 2026-04-12
---

## Gap Description

The envelope curve concept, widely accepted for fatigue in compression, states that the fatigue stress-strain envelope coincides with the monotonic loading curve (Otter and Naaman 1988; Kim and Kim 1996). However, Zhang, Li, and Stang (2001) argue this concept is questionable for fatigue in flexure or tension because:

1. **Bridging stress degradation exists in the fracture zone**: Under cyclic loading, aggregate bridging stress degrades with each cycle, reducing the effective toughness of the beam
2. **CMOD and crack length at fatigue failure are less than monotonic values**: Due to bridging degradation, the beam fails at a smaller deformation than would be reached under monotonic loading at the same load level
3. **Fatigue failure depends on both maximum and minimum load levels**: Because minimum load affects bridging degradation rate, the simple envelope concept cannot capture this interaction

## Implications

- Design methods based on monotonic envelope curves may be non-conservative for flexural fatigue
- The traditional approach of using monotonic toughness as an upper bound for fatigue capacity is not valid
- New design approaches need to account for the progressive loss of bridging capacity under cyclic loading

## Research Needed

1. Systematic experimental measurement of CMOD and crack length at fatigue failure vs. monotonic peak
2. Comparison of fatigue and monotonic load-deformation curves to confirm that fatigue failure occurs at lower deformation
3. Development of design guidelines that account for bridging degradation

## Connections

- [[Crack Bridging]] -- the mechanism that invalidates the envelope concept
- [[Flexural Fatigue]] -- loading condition where envelope curve is questioned
- [[Fatigue Life]] -- affected by the progressive degradation mechanism
- [[zhang-2001-fatigue-size-effect-concrete]] -- source identifying this gap