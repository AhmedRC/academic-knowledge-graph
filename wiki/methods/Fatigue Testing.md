---
title: "Fatigue Testing"
type: method
domain: "Structural Engineering"
description: "Experimental method for characterizing material or structural performance under cyclic loading, typically producing S-N curves relating stress amplitude to number of cycles to failure."
sources: [["zhang-2001-fatigue-size-effect-concrete"]]
related_methods: ["Semianalytical Method"]
tags: []
last_updated: 2026-04-12
---

## Overview

Fatigue testing involves subjecting specimens to repeated cyclic loading to determine their fatigue life and failure characteristics. For concrete, this typically involves three-point or four-point bending tests under load control with constant amplitude sinusoidal loading.

## Key Parameters

- **Maximum stress level** (sigma_max): Upper bound of cyclic stress
- **Minimum stress level** (sigma_min): Lower bound of cyclic stress; R-ratio = sigma_min / sigma_max
- **Frequency**: Rate of cyclic loading (typically 4-7 Hz for concrete)
- **Number of cycles to failure** (N): Fatigue life
- **Load control vs. displacement control**: Most concrete fatigue tests use load control

## Experimental Programs Cited in [[zhang-2001-fatigue-size-effect-concrete]]

### Zhang and Stang (1998a)
- Specimen: 420 x 100 x 100 mm plain concrete beams
- Span: 400 mm (three-point bending)
- Material: Rapid hardening cement, natural sand (max 4 mm), stone (max 8 mm)
- Mix proportion: 1:1.62:1.62:0.477 (cement:sand:stone:water)
- Curing: 2 months in water at 23 C, then 2 weeks in air
- Strength: f_c = 53.2 MPa, f_t = 5.20 MPa (28 days)
- Loading: Constant amplitude, minimum load = 0, frequency 4.5 Hz
- Machine: 250-kN Instron 8500

### Murdock and Kesler (1959)
- Specimen: 152.6 x 152.6 mm cross section
- Span: 1524 mm (third-point loading)
- Material: Type I Portland cement, river sand, river gravel (max 12 mm)
- Mix proportion: 1:2.7:3.9:0.52 (cement:sand:gravel:water)
- Curing: 7 days moist, then laboratory environment
- Strength: f_c ~ 31.03 MPa, f_t ~ 4.65 MPa (28 days)
- Loading: Constant amplitude, frequency 6-7 Hz

## Connections

- [[Semianalytical Method]] -- uses test data for model calibration and validation
- [[S-N Curve]] -- primary output of fatigue testing
- [[Flexural Fatigue]] -- specific loading mode
- [[Fatigue Life]] -- key outcome measured
- [[Concrete]] -- material under test