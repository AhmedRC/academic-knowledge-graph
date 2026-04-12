---
title: "Size Effect on Fatigue in Bending of Concrete"
type: source
authors: ["Jun Zhang", "Victor C. Li", "Henrik Stang"]
year: 2001
journal: "Journal of Materials in Civil Engineering"
doi: ""
keywords: ["concrete", "fatigue", "size effect", "flexural fatigue", "crack bridging", "stress-crack-width relationship", "S-N curves", "fatigue crack growth", "fracture mechanics", "cyclic loading", "bridging degradation"]
domain: "Structural Engineering"
methodology: ["Semianalytical", "Experimental"]
source_file: "Papers/zhang2001.pdf"
tags: []
last_updated: 2026-04-12
---

## Abstract Summary

This paper presents a semianalytical method to predict fatigue behavior in flexure of concrete when the maximum flexural moment exceeds the first crack moment. The model is based on force equilibrium in the critical cracked section and relies on the cyclic bridging law (stress-crack-width relation under cyclic tensile load) as the fundamental constitutive relationship in tension. Eight series of beams with heights from 50 to 800 mm are analyzed. The model results demonstrate that fatigue performance in bending, expressed as maximum flexural stress versus fatigue life (S-N diagram), is strongly dependent on structural size. Under the same cyclic flexural stress levels, smaller beams exhibit longer fatigue life. Deformation characteristics (fatigue crack growth history and final fatigue crack length) are also size dependent. Good agreement between model predictions and experiments is obtained.

## Research Question

How does structural size affect the fatigue performance of plain concrete beams under cyclic bending load? Specifically, can a physics-based model incorporating cyclic crack bridging degradation predict the size dependence of fatigue life, crack growth, and critical crack length in concrete beams under flexural fatigue?

## Methodology

### Semianalytical Model
The model is based on force equilibrium in the critical cracked section of a simply supported rectangular beam under three-point bending. Key features:

1. **Constitutive relationships**: Uses a power-function softening relation (Stang 1992) for monotonic bridging and a logarithmic degradation model for cyclic bridging
2. **Assumptions**: Crack tip stress equals tensile strength; linear crack opening profile; linear elastic behavior outside fracture zone; properties outside fracture zone unchanged during fatigue
3. **Solution procedure**: Bisection iteration scheme to solve nonlinear equilibrium equations for each load cycle, tracking crack growth incrementally
4. **Cycle incrementation**: Uses 5-20 cycle increments with linear interpolation of crack length within each increment for computational efficiency

### Experimental Verification
- Fatigue bending tests by Zhang and Stang (1998a): plain concrete beams 420x100x100 mm, span 400 mm, frequency 4.5 Hz
- Fatigue bending tests by Murdock and Kesler (1959): plain concrete specimens 152.6x152.6 mm cross section, span 1524 mm, frequency 6-7 Hz

## Key Findings

1. **Size dependence of S-N curves**: Under the same maximum flexural stress, larger beams have shorter fatigue lives. For example, at 5.3 MPa maximum stress, fatigue life ranges from ~10^5 cycles (50 mm beam) to ~10^2 cycles (800 mm beam).

2. **Reversal when normalized by MOR**: When flexural stress is normalized by the modulus of rupture (MOR), the size effect reverses -- larger beams exhibit longer fatigue life because MOR itself is size dependent.

3. **Three-stage fatigue crack growth**: The model reproduces the experimentally observed decelerated, steady-state, and accelerated stages of crack growth, controlled by bridging stress degradation within the fracture zone.

4. **Size-dependent deformation**: Both critical crack length and critical CMOD at monotonic peak load are strongly size dependent. Fatigue crack growth history and final fatigue crack length are also size dependent.

5. **Diminishing size effect at lower loads**: At lower maximum cyclic load levels, the critical fatigue crack lengths between beams of different sizes converge, indicating diminishing size dependence.

6. **Envelope curve limitation**: The concept that the fatigue envelope coincides with the monotonic loading curve (valid for compression) is questionable for flexure/tension because bridging stress degradation reduces toughness with cycling.

7. **Design implication**: Beams designed according to the size-effect law under monotonic loading will also exhibit enhanced fatigue life when normalized by their respective MOR.

## Key Equations

1. **Total fatigue life decomposition**: `N_t = N_ci + N_cg` (Eq. 1), where `N_ci` = crack initiation life, `N_cg` = crack growth life

2. **Fatigue life when Mmax >= Mfc**: `N_t = N_cg` (Eq. 2)

3. **Aggregate bridging model** (Stang 1992): `sigma = sigma_t / (1 + (w/w0)^p)` (Eq. 3), with p = 1.2, w0 = 0.015 mm

4. **Cyclic bridging degradation law**: `sigma_N / sigma_1 = 1 - d*log(N)` for `d*log(N) < 1` (Eq. 4a), and `= 0` otherwise (Eq. 4b)

5. **Degradation factor**: `d = d0 + gamma*w_max` (Eq. 5), where d0 and gamma take different values for wmax <= 0.016 mm vs wmax > 0.016 mm

6. **First crack moment**: `M_fc = B*H^2*sigma_t / 6` (Eq. 6)

7. **Linear crack opening profile**: `w = delta*(1 - x/(alpha*H))` (Eq. 7)

8. **Force equilibrium** (Eqs. 8-9): Integral of stress over cracked and uncracked sections must balance; moment equilibrium condition

9. **CMOD expression** (Eq. 16): Based on superposition principle and modified Tada functions

## Notable Figures & Tables

- **Table 1**: Material parameters used in the model (E=30 GPa, sigma_t=5.2 MPa, sigma_c=53.22 MPa, p=1.2, w0=0.015 mm, d0 and gamma values)
- **Fig. 1**: Fatigue life components in bending (N_ci and N_cg)
- **Fig. 2**: Constitutive law of concrete in tension fatigue
- **Fig. 3**: Aggregate degradation coefficient d as function of maximum crack width
- **Fig. 4**: Stress-crack-width relationship after undergoing different numbers of cycles
- **Fig. 5**: Distribution of normal stress in critical cracked section
- **Fig. 6**: Flexural stress versus normalized crack length diagrams -- effect of beam height (monotonic)
- **Fig. 7**: Flexural stress versus CMOD diagrams -- effect of beam height (monotonic)
- **Fig. 8**: Effect of beam size on critical crack length and critical CMOD for monotonic loading
- **Fig. 9**: S-N curves showing effect of beam size (maximum flexural stress)
- **Fig. 10**: Size-effect law in fatigue showing typical fatigue life requirements
- **Fig. 11**: S-N curves normalized by MOR showing reversed size effect
- **Fig. 12**: Fatigue crack length vs. number of cycles showing effect of beam size
- **Fig. 13**: Effect of beam size on critical fatigue crack length
- **Fig. 14**: Comparisons between model predictions and experiments

## Limitations

1. Model addresses only the crack growth phase (N_cg), not the crack initiation phase (N_ci)
2. Assumes minimum flexural load equals zero; does not address general R-ratio effects
3. Relies on an empirical bridging model (Stang 1992) rather than a mechanism-based model of aggregate bridging
4. Limited to plain concrete; does not extend to fiber-reinforced concrete in this study
5. Additional experimental verification is needed, especially for CMOD and crack length at fatigue failure
6. A simple analytical expression for the size effect in fatigue is difficult to derive; the relationship varies with fatigue life requirements
7. The model assumes a single dominant crack; distributed microcracking prior to localization is not captured

## Future Work

- Additional experimental studies on size effect in fatigue to further verify model predictions
- Measurement and verification of deformation characteristics (CMOD, crack length) at fatigue failure
- Extension of the model to fiber-reinforced concrete
- Development of mechanism-based models for aggregate bridging degradation
- Investigation of minimum load level (R-ratio) effects on size dependence in fatigue
- Derivation of simplified size-effect expressions for practical design applications

## Connections

- [[Jun Zhang]] -- lead author and developer of the semianalytical fatigue model
- [[Victor C. Li]] -- co-author, director of ACE-MRL at University of Michigan
- [[Henrik Stang]] -- co-author, developer of the aggregate bridging model used in this study
- [[Semianalytical Method]] -- core analytical approach used in the paper
- [[Fatigue Testing]] -- experimental methodology for validation
- [[Concrete]] -- material studied
- [[Size Effect]] -- central concept of the paper
- [[Fatigue Life]] -- primary performance metric studied
- [[Flexural Fatigue]] -- loading condition analyzed
- [[Crack Bridging]] -- fundamental mechanism governing fatigue behavior
- [[S-N Curve]] -- representation of fatigue performance
- [[Fracture Mechanics]] -- theoretical framework

## Contradictions

- The envelope curve concept (widely accepted for compression fatigue) is questioned for flexure/tension fatigue, as bridging degradation means the monotonic curve cannot serve as an envelope
- Size effect conclusions reverse depending on whether results are presented in absolute stress or normalized by MOR: larger beams show shorter fatigue life with absolute stress but longer fatigue life when normalized

## Open Questions

- Can a unified size-effect expression be derived that accounts for different fatigue life requirements?
- How does the minimum load level (R-ratio) interact with size effect in fatigue?
- What is the relative contribution of crack initiation (N_ci) vs. crack growth (N_cg) to total fatigue life at different stress levels?
- How transferable are the bridging degradation parameters (d0, gamma) across different concrete mixes?