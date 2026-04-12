---
title: "Size Effect"
type: concept
domain: "Structural Engineering"
description: "The phenomenon where structural strength and failure behavior depend on the absolute size of the specimen or structure, even when geometry and loading are proportionally scaled. In concrete, this arises from the quasi-brittle nature of the material and the presence of a finite fracture process zone."
sources: [["zhang-2001-fatigue-size-effect-concrete"]]
related_concepts: ["Fatigue Life", "Flexural Fatigue", "Fracture Mechanics"]
tags: []
last_updated: 2026-04-12
---

## Overview

Size effect is one of the most important consequences of fracture mechanics in concrete structures. It refers to the observation that nominally identical structures of different sizes exhibit different strength-to-strength ratios when geometrically similar. This arises because concrete is a quasi-brittle material with a finite fracture process zone that does not scale with specimen size.

## Size Effect in Fatigue (from [[zhang-2001-fatigue-size-effect-concrete]])

Zhang, Li, and Stang (2001) demonstrated that size effect extends beyond monotonic loading into fatigue:

### Key Observations

1. **Absolute stress S-N curves are size dependent**: Under the same maximum flexural stress, larger beams have shorter fatigue lives. For example, at sigma_max = 5.3 MPa, fatigue life ranges from ~10^5 cycles (50 mm beam) to ~10^2 cycles (800 mm beam).

2. **Normalized S-N curves reverse the trend**: When stress is normalized by the modulus of rupture (MOR), larger beams exhibit longer fatigue life. This occurs because MOR itself is size dependent (decreases with increasing size for quasi-brittle materials).

3. **Critical crack length and CMOD are size dependent**: Both the critical crack length at monotonic peak load and at fatigue failure depend on beam size.

4. **Size effect in fatigue has two components**:
   - The same geometric/constitutive size effect present in monotonic loading (different initial crack lengths and openings for different beam sizes)
   - Additional size effect from differential bridging degradation during cycling (larger cracks in larger beams experience more bridging degradation)

### Design Implication

Beams designed according to size-effect law under monotonic loading will also exhibit adequate fatigue performance when evaluated on a normalized stress basis.

## Size Effect Under Monotonic Loading

Prior work on size effect in concrete (Bazant 1984, 1987, 1992; Li et al. 1998) established that:
- Flexural strength (MOR) decreases with increasing beam size
- This is due to the energy release rate increasing faster than the fracture toughness for larger structures
- The process zone length relative to beam size governs the severity of the size effect

## Connections

- [[Fatigue Life]] -- size effect manifests as different S-N curves for different beam sizes
- [[Flexural Fatigue]] -- the loading condition where size effect was studied
- [[Concrete]] -- the quasi-brittle material where size effect is most prominent
- [[Crack Bridging]] -- bridging degradation amplifies size effect in fatigue
- [[S-N Curve]] -- representation showing size-dependent fatigue performance
- [[Jun Zhang]], [[Victor C. Li]], [[Henrik Stang]] -- researchers who studied this phenomenon