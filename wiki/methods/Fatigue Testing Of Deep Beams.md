---
title: "Fatigue Testing Of Deep Beams"
type: method
sources: [["aci-2000-deep-beams-fatigue-web-reinforcement"]]
last_updated: 2026-04-12
---

## Description

Experimental method for evaluating the fatigue performance of reinforced concrete deep beams under cyclic loading. Involves subjecting deep beam specimens to repeated loads at specified load ranges (expressed as a percentage of ultimate static strength) and monitoring degradation over millions of cycles.

## Protocol

1. **Initial static loading**: Apply load in increments of 25 kN before cracking, then 50 kN after cracking. Record crack patterns, widths, deflections, and strains at each increment.
2. **Fatigue loading**: Apply cyclic load at approximately 1 Hz within a specified load range (e.g., 20-60%, 30-70%, or 30-80% of ultimate static strength).
3. **Data collection at log intervals**: Capture full experimental data at the 1st, 10th, 100th, 1000th, and subsequent log-scale cycle counts.
4. **Post-fatigue static test**: Beams surviving 2-3 million cycles are subsequently tested under static monotonic loading to failure.

## Key Measurements

- Midspan deflection (via LVDTs)
- Maximum crack width (via crack detector)
- Crack pattern progression (drawn on whitewashed beam surfaces)
- Strains (via strain gages)
- Number of cycles to failure

## Data Analysis

- S-N curves ([[S-N Curve]]) plotting fatigue strength vs. log of cycle count
- Three-phase degradation model: (1) initial rapid increase, (2) steady-state growth, (3) rapid increase to failure
- Extended ACI equation method modifying concrete and steel contributions for fatigue effects

## Applications

- Evaluating [[Deep Beams]] under [[Fatigue Loading]]
- Assessing effectiveness of [[Web Reinforcement]] arrangements under cyclic loads
- Calibrating predictive models for [[Shear Strength]] degradation

## Connections

- [[aci-2000-deep-beams-fatigue-web-reinforcement]] -- Primary source using this method
- [[Susanto Teng]] -- Lead researcher who developed and applied this protocol
- [[Fatigue Loading]] -- Loading condition
- [[Diagonal Cracking]] -- Failure mode monitored during testing