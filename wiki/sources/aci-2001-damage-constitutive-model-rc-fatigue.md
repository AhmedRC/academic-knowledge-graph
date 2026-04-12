---
title: "Finite Element Analysis of Reinforced Concrete Deep Beams under Fatigue Loading"
type: source
authors: ["Susanto Teng", "Fang Wang"]
year: 2001
journal: "ACI Structural Journal"
doi: ""
keywords: [beam, fatigue, reinforcement, strength, damage constitutive model, continuum damage mechanics, deep beam, finite element analysis]
domain: "Structural Engineering"
methodology: ["Numerical", "Analytical", "Experimental"]
source_file: "Papers/98-s30 (2).PDF"
tags: []
last_updated: 2026-04-12
---

## Abstract Summary

This paper presents a two-dimensional damage constitutive model for reinforced concrete structures under fatigue loading. The model establishes the two-dimensional strength envelope of concrete under fatigue loading by combining experimental results of uniaxial strength degradation with load repetitions and the ratios of two-dimensional strengths to uniaxial strengths under static loading. Deformational behavior with load repetitions is modeled using the concept of damage accumulation within the framework of continuum damage mechanics. Cracking is assumed to form when stress reaches the fatigue tensile strength, and reinforcing steel undergoes brittle failure when its fatigue strength is reached. The model is verified through numerical analysis of concrete deep beams with various web reinforcements under fatigue loading, showing reasonably accurate predictions.

## Research Question

How can the fatigue behavior of reinforced concrete structures be modeled using a two-dimensional damage constitutive model within the finite element framework, and can such a model accurately predict fatigue life, overall response, and failure patterns of RC deep beams?

## Methodology

1. **Strength Criterion**: A general three-dimensional strength criterion (proposed by the authors in prior work) is adopted, formulated in Haigh-Westergaard coordinates with tensile and compressive meridians and a piece-wise linear shape function in the deviatoric plane.
2. **Constitutive Relationship**: An equivalent uniaxial stress-strain relationship (Tasuji, Slate, and Nilson) is used, with variable tangential Young's modulus derived in principal stress directions.
3. **Fatigue Strength Degradation**: The Tepfers-Kutti relationship models uniaxial compressive fatigue strength; a similar form (Eq. 17) models tensile fatigue strength. Two-dimensional fatigue envelopes are constructed by multiplying uniaxial fatigue strengths by static biaxial strength ratios.
4. **Damage Accumulation**: Tensile damage uses the Molinas-Vega et al. model (Eq. 22); compressive damage uses the Oh model (Eq. 23). The effective stress tensor incorporates damage through the matrix [M(omega)] = (1/(1-omega))[I].
5. **Finite Element Implementation**: Nonlinear analysis for the virgin load cycle followed by cycle-specific analyses using the fatigue damage model. Load applied in steps with damage matrix updated per cycle count.
6. **Experimental Verification**: Six simply supported deep beams (175 x 800 x 3800 mm) with varying web reinforcement (none, vertical, inclined) tested under fatigue loading and compared with numerical predictions.

## Key Findings

- The proposed fatigue damage constitutive model gives reasonably accurate predictions of fatigue life for all six deep beams analyzed.
- Load-deflection curves at various load cycles agree well with experimental results, capturing stiffness degradation with load repetitions.
- Predicted failure modes matched experimental results for five out of six beams (the exception being Beam CI-36).
- The two-dimensional fatigue strength envelope, constructed by combining uniaxial fatigue degradation with static biaxial strength ratios, is a viable approach.
- Damage accumulation in principal stress directions (tensile via Molinas-Vega et al. model, compressive via Oh model) effectively simulates progressive deterioration.

## Key Equations

1. **Tensile meridian** (Eq. 1): $r_t = 0.633 \sqrt{3(-\xi/3 + 0.05)^{0.857}}$
2. **Compressive meridian** (Eq. 2): $r_c = 0.944 \sqrt{3(-\xi/3 + 0.05)^{0.724}}$
3. **Shape function in deviatoric plane** (Eq. 3a, 3b): Piece-wise linear formulas with demarcating angle theta_b (Eq. 4)
4. **Equivalent uniaxial stress-strain** (Eq. 5): Principal stress in terms of equivalent strain, elastic modulus, and secant modulus
5. **Variable tangential Young's modulus** (Eq. 12): Derived from the equivalent uniaxial relationship
6. **Fatigue compressive strength** (Eq. 16): Tepfers-Kutti relationship $\log N_f = (1/\beta)(1 - f_{max}/f_{cu})/(1 - f_{min}/f_{max})$
7. **Fatigue tensile strength** (Eq. 17): Based on Tepfers and Kutti
8. **Damage accumulation in tension** (Eq. 22): $\omega = \alpha_0 + \alpha_1 \sigma_{r,max} \sigma_{r,min} + \alpha_2 (\sigma_{r,max} - \sigma_{r,min})^2$
9. **Damage accumulation in compression** (Eq. 23): Oh's cubic polynomial in N/N_f
10. **Fatigue constitutive stiffness matrix** (Eq. 25): $[D_f] = [D_1][M_1(\omega)]^{-1}$
11. **Steel fatigue** (Eq. 28): $\sigma_r = C_1(N)^{-\alpha}$

## Notable Figures & Tables

- **Fig. 1**: Trajectories of strength criterion in deviatoric plane with different values of b
- **Fig. 2**: Two-dimensional locus of present criterion vs. Kupfer-Gerstle criterion
- **Fig. 3**: Typical fatigue stress-strain curve showing irreversible strain accumulation
- **Fig. 4**: Flow chart of finite element analysis for specific load cycle
- **Fig. 5**: Details of deep beam specimens (175 x 800 x 3800 mm)
- **Fig. 6**: Midspan load-deflection curves for deep beams (numerical vs. experimental)
- **Fig. 7**: Crack pattern at failure for Beams CO-26 and CV-27
- **Table 1**: Values of coefficients defining tensile damage evolution function
- **Table 2**: Values of constants defining compressive damage evolution function
- **Table 3**: Properties of beam specimens (a/h, f'c, cracking loads)
- **Table 4**: Fatigue life predictions and failure modes (numerical vs. experimental)

## Limitations

- The model assumes perfect bond between reinforcing steel and surrounding concrete, which may not hold at higher load cycles where bond degradation occurs.
- Only two-dimensional (plane stress) formulation is presented; extension to general three-dimensional problems requires further development.
- The model for steel fatigue assumes brittle failure (complete loss of load-carrying capacity) once fatigue strength is reached, with no intermediate degradation.
- Poisson's ratio treatment is simplified (0.2 for C-C and T-T, empirical for T-C).
- Only six beams were verified, and one beam (CI-36) showed discrepancy in predicted failure mode.
- The equivalent load cycle number approach (Eq. 24) for interpolating compressive damage constants may introduce approximation errors.

## Future Work

- Extension of the two-dimensional model to a general three-dimensional damage constitutive model for concrete under fatigue loading.
- Incorporation of bond-slip behavior between reinforcing steel and concrete.
- More refined modeling of steel fatigue including gradual degradation rather than abrupt brittle failure.
- Verification with a wider range of structural elements (slabs, shells, plate structures as mentioned by the authors).
- Investigation of variable-amplitude fatigue loading scenarios.

## Connections

- [[Susanto Teng]] - Lead author, associate professor at Nanyang Technological University
- [[Fang Wang]] - Co-author, post-doctoral research fellow at Nanyang Technological University
- [[Continuum Damage Mechanics]] - Theoretical framework adopted for damage accumulation
- [[Constitutive Modeling]] - Core methodology of the paper
- [[Finite Element Analysis]] - Numerical implementation method
- [[Reinforced Concrete]] - Primary material studied
- [[Fatigue Loading]] - Loading condition under investigation
- [[Damage Mechanics]] - Key concept in the constitutive model
- [[Strength Degradation]] - Central phenomenon modeled
- [[Deep Beam]] - Structural element used for experimental verification

## Contradictions

- Beam CI-36 showed different failure modes between numerical prediction (DS - diagonal splitting) and experimental result (FL - flexure), suggesting the model may not fully capture the transition between failure modes in beams with inclined web reinforcement at certain load ranges.
- The assumption that biaxial fatigue strength ratios match static biaxial strength ratios (Leonard and Jeragh's finding for compression only) is extended to tension-compression and tension-tension states without direct experimental validation.

## Open Questions

- How does the model perform for variable-amplitude fatigue loading rather than constant-amplitude cycling?
- What is the effect of bond degradation between steel and concrete at high cycle counts?
- Can the model be extended to three-dimensional stress states while maintaining computational efficiency?
- How sensitive are the predictions to the choice of damage accumulation model coefficients?
- Would a gradual steel degradation model improve predictions compared to the brittle failure assumption?