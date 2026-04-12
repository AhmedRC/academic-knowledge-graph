---
title: "Steel Fatigue Degradation Before Brittle Failure"
type: gap
status: open
domain: "Structural Engineering"
sources: ["aci-2001-damage-constitutive-model-rc-fatigue"]
tags: [steel-fatigue, progressive-degradation, reinforcement, constitutive-modeling]
last_updated: 2026-04-12
---

## Description

The current model assumes linear elastic behavior for reinforcing steel before reaching fatigue strength, at which point brittle failure occurs with complete loss of load-carrying capacity. This binary treatment (elastic then sudden failure) does not capture the progressive degradation that reinforcing steel actually undergoes during fatigue loading. A more realistic model would include gradual stiffness and strength degradation of steel prior to complete failure.

## Context

- The Tilly-Moss equation (Eq. 27-28) only relates fatigue stress range to number of cycles
- No intermediate degradation is modeled for steel between initial state and failure
- The assumption of perfect elasticity followed by sudden failure is a simplification

## Significance

A progressive steel degradation model would:
- Better capture the gradual transfer of load from steel to concrete as steel degrades
- Improve predictions of structural behavior near fatigue failure
- Enable more accurate assessment of remaining service life
- Better represent the physical reality of reinforcing bar fatigue

## Connections

- [[Reinforced Concrete]] - Composite system affected by steel degradation
- [[Constitutive Modeling]] - Requires steel constitutive model with progressive degradation
- [[Fatigue Loading]] - Condition causing steel fatigue
- [[Strength Degradation]] - Phenomenon that should be modeled for steel as well as concrete