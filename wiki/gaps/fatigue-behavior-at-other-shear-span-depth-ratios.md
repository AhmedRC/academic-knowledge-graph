---
title: "Fatigue Behavior at Other Shear Span-Depth Ratios"
type: gap
status: open
sources: [["aci-2000-deep-beams-fatigue-web-reinforcement"]]
last_updated: 2026-04-12
---

## Description

The current study tested [[Deep Beams]] at shear span-depth ratios (a/h) of only 1.0 and 1.5. The fatigue behavior and the calibrated constants in the [[Extended ACI Deep Beam Fatigue Equations]] ($\alpha = 0.12$, $\beta = 0.059$) have not been verified for other a/h ratios such as 2.0, 2.5, or higher values that still qualify as deep beams per ACI 318.

## Why It Matters

Deep beams in practice can have a wide range of a/h ratios. The current design provisions (ACI 318-95) cover a/h < 2.0, but the fatigue-modified equations have been calibrated only for a limited range. Without experimental data at other ratios, designers cannot confidently apply the extended ACI equations to the full range of deep beam geometries encountered in practice.

## Proposed Investigation

- Test deep beams with a/h = 0.5, 2.0, and 2.5 under [[Fatigue Loading]]
- Vary [[Web Reinforcement]] arrangements for each a/h ratio
- Re-calibrate $\alpha$ and $\beta$ constants for the broader dataset
- Assess whether the linear $\log N$ relationship holds across all a/h ratios

## Connections

- [[aci-2000-deep-beams-fatigue-web-reinforcement]] -- Source identifying this gap
- [[Deep Beams]] -- Structural element type
- [[Shear Strength]] -- Property that varies with a/h
- [[Extended ACI Deep Beam Fatigue Equations]] -- Method requiring broader calibration