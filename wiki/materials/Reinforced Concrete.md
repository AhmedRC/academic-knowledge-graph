---
title: "Reinforced Concrete"
type: material
sources: [["aci-2000-deep-beams-fatigue-web-reinforcement"]]
last_updated: 2026-04-12
---

## Description

A composite construction material consisting of concrete reinforced with steel bars or mesh. Concrete provides compressive strength while steel reinforcement carries tensile forces. In the context of deep beams, the interaction between concrete struts, aggregate interlock, and reinforcement governs structural behavior under both static and fatigue loading.

## Properties in This Study

- **Concrete**: Designed compressive strength f'c = 40 MPa; maximum aggregate size 20 mm; slump approximately 100 mm
- **Main reinforcement**: High-strength deformed steel bars T22 (diameter 22 mm), yield strength 670 MPa; 2 bars top, 6 bars bottom
- **Web reinforcement (vertical)**: R10 and T10 bars (diameter 10 mm), yield strengths 480 MPa (R10) and 575 MPa (T10), spaced at 150 mm horizontally
- **Web reinforcement (inclined)**: T10 bars perpendicular to the diagonal strut, spaced at 150 mm horizontally

## Fatigue Behavior

Under [[Fatigue Loading]], reinforced concrete exhibits progressive degradation:

- **Concrete**: Compressive and tensile strengths decrease with load cycles following logarithmic S-N relationships (see [[Extended ACI Deep Beam Fatigue Equations]])
- **Steel reinforcement**: Fatigue stress range decreases with load cycles following a power-law S-N relationship
- **Composite action**: Shear transfer via compression struts and aggregate interlock degrades less than flexural capacity, leading to potential failure mode shifts under fatigue

## Connections

- [[aci-2000-deep-beams-fatigue-web-reinforcement]] -- Primary source
- [[Deep Beams]] -- Structural application studied
- [[Shear Strength]] -- Key mechanical property
- [[Diagonal Cracking]] -- Characteristic failure mode in RC deep beams
- [[Web Reinforcement]] -- Steel component resisting shear