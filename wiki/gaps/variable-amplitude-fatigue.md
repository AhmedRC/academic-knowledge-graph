---
title: "Variable-Amplitude Fatigue Loading Effects"
type: gap
status: open
domain: "Structural Engineering"
sources: ["aci-2001-damage-constitutive-model-rc-fatigue"]
tags: [variable-amplitude, fatigue, loading, damage-accumulation]
last_updated: 2026-04-12
---

## Description

The current model and experimental verification focus on constant-amplitude fatigue loading, where the cyclic load range remains fixed throughout the fatigue life. Real structures typically experience variable-amplitude loading with varying stress ranges. The Oh compressive damage model (Eq. 23-24) provides an equivalent load cycle number approach for different stress levels, but this has not been validated for complex variable-amplitude loading spectra typical of real traffic or seismic loading.

## Context

- All six experimental beam tests used constant-amplitude cyclic loading
- The equivalent load cycle number (Eq. 24) allows interpolation between tabulated stress levels
- Real-world loading on bridges, offshore structures, and other RC elements is variable-amplitude
- The CEB-FIP Model Code (Reference 1) addresses variable-amplitude loading at a design level

## Significance

Extension to variable-amplitude loading would:
- Enable realistic assessment of structures under service conditions
- Allow cumulative damage analysis for traffic or wind loading spectra
- Improve fatigue life predictions for in-service structures
- Require validation against variable-amplitude fatigue test data

## Connections

- [[Fatigue Loading]] - Broader concept including variable-amplitude
- [[Damage Mechanics]] - Cumulative damage under variable loading
- [[Continuum Damage Mechanics]] - Framework for progressive damage under varying loads
- [[Deep Beam]] - Test specimens used only under constant-amplitude loading