---
title: "Flexural Fatigue Failure in Deep Beams"
type: gap
status: open
sources: [["aci-2000-deep-beams-fatigue-web-reinforcement"]]
last_updated: 2026-04-12
---

## Description

The study observed that [[Deep Beams]] with inclined [[Web Reinforcement]] (CI series) failed in flexure rather than shear under [[Fatigue Loading]], a shift from the shear failure mode observed under static loading. However, the ACI deep beam equations address only shear strength, so the extended fatigue equations cannot predict flexural fatigue failure. The CI beam results were marked as "N/A" in the comparison table (Table 3).

## Why It Matters

Flexural fatigue failure involves rupture of the main longitudinal reinforcement bars, which the current extended ACI equations do not address. If designers rely solely on the shear-based fatigue equations, they may not detect the governing flexural fatigue failure mode, leading to unconservative designs for beams with high web reinforcement ratios.

## Key Observations from Source

- Beam CI-ST (static) failed in combined shear-flexure
- Beams CI-36, CI-37, CI-38 (fatigue) all failed definitively in flexure
- Breakage of main flexural bars was observed in all fatigue beams that failed in flexure
- This shift occurs because fatigue damages flexural steel more severely than the shear capacity contributed by concrete struts and aggregate interlock

## Proposed Investigation

- Develop fatigue equations for the flexural capacity of deep beams
- Determine the conditions (web reinforcement ratio, load range, a/h) under which flexural fatigue governs
- Establish interaction diagrams for shear fatigue vs. flexural fatigue failure modes
- Investigate fatigue behavior of the main longitudinal reinforcement in deep beam configurations

## Connections

- [[aci-2000-deep-beams-fatigue-web-reinforcement]] -- Source identifying this gap
- [[Deep Beams]] -- Structural element where flexural fatigue can govern
- [[Web Reinforcement]] -- Higher amounts shift failure mode from shear to flexure
- [[Fatigue Loading]] -- Loading condition causing the mode shift