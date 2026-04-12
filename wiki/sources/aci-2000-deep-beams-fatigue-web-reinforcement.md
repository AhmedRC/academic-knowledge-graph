---
title: "Shear Strength of Concrete Deep Beams under Fatigue Loading"
type: source
authors: ["Susanto Teng", "Wei Ma", "Fang Wang"]
year: 2000
journal: "ACI Structural Journal"
doi: ""
keywords: ["beams", "crack deflection", "shear strength", "web reinforcement", "fatigue loading", "deep beams", "diagonal cracking", "reinforced concrete"]
domain: "Structural Engineering"
methodology: ["Experimental"]
source_file: "Papers/97-S60 (1).pdf"
tags: []
last_updated: 2026-04-12
---

## Abstract Summary

This paper presents an experimental investigation of 12 reinforced concrete deep beams subjected to fatigue loading. Three different arrangements of web reinforcement were tested: without web reinforcement, with vertical web reinforcement only, and with inclined web reinforcement. The tests revealed that web reinforcement arrangement significantly influences the structural response of deep beams under fatigue loading. With load repetitions, midspan deflection and maximum crack width increased while shear strength decreased. The authors showed that relevant ACI equations can be applied to deep beams under fatigue or repeated loading once the properties of concrete and reinforcement are adjusted to account for fatigue effects.

## Research Question

How do different arrangements of web reinforcement (none, vertical only, inclined) affect the behavior and shear strength of reinforced concrete deep beams under fatigue loading? Can the existing ACI deep beam design equations be extended to predict fatigue strength?

## Methodology

- **Specimens**: 12 simply supported deep beam specimens, all with dimensions 175 x 800 x 3800 mm and shear span-depth ratio (a/h) of 1.5
- **Web reinforcement types**: (1) no web reinforcement (CO series), (2) vertical web reinforcement only (CV series), (3) inclined web reinforcement (CI series)
- **Loading**: Static/monotonic tests to failure (control specimens) and fatigue loading at various load ranges (20-80% of ultimate static strength)
- **Load frequency**: Approximately 1 Hz
- **Data collection**: At 1st, 10th, 100th, 1000th cycles and so on per log scale -- crack patterns, crack widths, midspan deflections, strains
- **Materials**: Concrete designed for f'c = 40 MPa; high-strength deformed T22 bars for main reinforcement; R10 and T10 bars for web reinforcement
- **Extended ACI method**: Fatigue-modified ACI deep beam equations incorporating concrete fatigue strength (Tepfers-Kutti model) and steel fatigue strength (Tilly-Moss model)

## Key Findings

1. **Web reinforcement effectiveness**: Inclined web reinforcement was most effective in restraining crack development and deflections under both static and fatigue loading, followed by vertical web reinforcement. Beams with inclined web reinforcement also had the highest fatigue strength.
2. **Progressive degradation**: With increasing load cycles, new cracks formed, existing cracks extended, stiffness gradually decreased, deflection and crack width increased, and ultimate fatigue shear strength decreased.
3. **Load range effect**: Wider repeated/fatigue load ranges resulted in shorter fatigue life.
4. **Failure mode shift**: Repeated loading can alter the failure mode of deep beams from shear (diagonal splitting) to flexural failure, particularly for beams with inclined web reinforcement.
5. **Three-phase degradation**: Midspan deflection and maximum crack width vs. log N curves showed three distinct phases: (i) sharp initial increase, (ii) steady-state increase to ~80-90% of fatigue life, (iii) rapid increase leading to failure.
6. **Extended ACI equations**: The proposed extended ACI equations (Eq. 8-14) gave reasonably safe predictions of fatigue strength, averaging approximately 77% of experimental results with maximum ~94% and minimum ~70%.

## Key Equations

- **Eq. (4)**: Concrete fatigue stress range: $\sigma_r = (1 - \beta \log N)(1 - f_{min}/f_t) \cdot f_t$
- **Eq. (6)**: Steel fatigue stress range: $\sigma_r = C(N)^{-\alpha}$
- **Eq. (7)**: ACI concrete contribution to shear: $V_c = (3.5 - 2.5 M_u/(V_u d))(1.9\sqrt{f'_c} + 2500\rho V_u d/M_u)bd$
- **Eq. (8)**: Extended ACI fatigue shear contribution of concrete ($V_{r,c}$)
- **Eq. (10)**: Extended ACI fatigue shear contribution of web reinforcement ($V_{r,s}$)
- **Eq. (11)**: Total fatigue load range: $V_r = V_{r,c} + V_{r,s}$
- **Eq. (12)**: $V_r = V_{max} - V_{min}$
- **Calibrated constants**: $\alpha = 0.12$, $\beta = 0.059$

## Notable Figures & Tables

- **Fig. 1**: Details of deep beam specimens (dimensions, reinforcement layout)
- **Fig. 2**: Typical experimental setup
- **Fig. 3**: Crack patterns at failure for all beam types
- **Fig. 4**: Load vs. maximum crack width curves
- **Fig. 5**: Load vs. midspan deflection curves
- **Fig. 6-7**: Load vs. deflection/crack width for specific fatigue beams (CO-26, CI-36)
- **Fig. 8-9**: Midspan deflection and crack width at max load range vs. cycle number
- **Fig. 10**: Ratios of midspan deflection at cycle N to that at first cycle
- **Fig. 11**: Fatigue strength of deep beams (S-N diagram)
- **Fig. 12**: Ratios of predicted to experimental Vmax vs. number of cycles
- **Table 1**: Properties of beam specimens (notation, a/h, f'c, cracking loads)
- **Table 2**: Fatigue test results (load ranges, failure loads, cycles, failure modes)
- **Table 3**: Comparison of experimental results with predictions (static and extended ACI)

## Limitations

- Only one shear span-depth ratio (a/h = 1.5) was tested; results may not directly apply to other geometries
- Limited to 12 specimens from the current study plus 12 from a previous study (a/h = 1.0)
- Concrete compressive strength was designed for 40 MPa; behavior at other strength levels not verified
- Extended ACI equations predict conservatively (~77% of experimental on average), which may lead to overly conservative designs
- The study did not investigate variable amplitude fatigue loading
- No investigation of long-term (corrosion, creep) effects combined with fatigue

## Future Work

- Extend investigation to other shear span-depth ratios beyond 1.0 and 1.5
- Test deep beams with varying concrete compressive strengths under fatigue
- Investigate variable amplitude fatigue loading on deep beams
- Study combined effects of sustained load and fatigue on deep beams
- Refine the extended ACI equations to reduce conservatism while maintaining safety
- Explore finite element modeling to complement experimental data
- Investigate the interaction between fatigue and other time-dependent effects (creep, shrinkage)

## Connections

- [[Susanto Teng]] -- Lead author; associate professor at NTU specializing in deep beams
- [[Wei Ma]] -- Co-author; structural engineer, NTU graduate
- [[Fang Wang]] -- Co-author; postdoctoral fellow at NTU specializing in FE analysis of concrete
- [[Fatigue Loading]] -- Core loading condition studied
- [[Shear Strength]] -- Primary structural property investigated
- [[Web Reinforcement]] -- Key design variable (vertical vs. inclined arrangements)
- [[Deep Beams]] -- Structural element type under investigation
- [[Reinforced Concrete]] -- Material system studied
- [[Diagonal Cracking]] -- Primary failure mode in deep beams
- [[Fatigue Testing Of Deep Beams]] -- Experimental methodology
- [[S-N Curve]] -- Fatigue strength representation used in analysis

## Contradictions

- The ACI static predictions for CO-ST2 gave a ratio V_static/V_u = 0.43, indicating significant conservatism or potential measurement issues for that particular specimen
- Beams CI-ST and CI fatigue series could not be evaluated with ACI formulas (marked N/A) because they failed in flexure rather than shear, showing the ACI shear equations do not address flexural fatigue failure

## Open Questions

- What is the fatigue behavior of deep beams at other a/h ratios (e.g., 2.0, 2.5)?
- How does corrosion or environmental exposure interact with fatigue degradation in deep beams?
- Can the extended ACI equations be further refined to reduce the average conservatism from 77% closer to experimental values?
- What is the effect of different concrete grades (beyond 40 MPa) on the fatigue-modified equations?
- How do variable-amplitude fatigue spectra affect deep beam behavior compared to constant-amplitude testing?