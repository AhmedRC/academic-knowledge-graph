---
title: "Conservatism in Extended ACI Fatigue Predictions"
type: gap
status: open
sources: [["aci-2000-deep-beams-fatigue-web-reinforcement"]]
last_updated: 2026-04-12
---

## Description

The [[Extended ACI Deep Beam Fatigue Equations]] predict approximately 77% of the experimental fatigue [[Shear Strength]] on average, with values ranging from 70% to 94%. While this provides a safe design margin, the significant conservatism (especially the minimum of 70%) may lead to over-design and inefficient use of materials.

## Why It Matters

Overly conservative predictions increase construction costs and may discourage designers from using deep beams in fatigue-prone applications. A more accurate prediction model would allow for more economical designs while still maintaining adequate safety margins.

## Contributing Factors

- The calibration used only 24 beam tests across two a/h ratios
- Material constants $\alpha = 0.12$ and $\beta = 0.059$ were determined by numerical iteration and may not be optimal
- The model does not distinguish between diagonal splitting failure and flexural failure modes
- Beams failing in flexure (CI series) could not be evaluated with the ACI shear equations

## Proposed Investigation

- Increase the dataset with more beam tests at varying a/h ratios and concrete strengths
- Explore alternative calibration methods (e.g., Bayesian optimization) for $\alpha$ and $\beta$
- Develop separate prediction equations for shear failure and flexural failure modes
- Incorporate probabilistic methods to balance safety and economy

## Connections

- [[aci-2000-deep-beams-fatigue-web-reinforcement]] -- Source identifying this gap
- [[Extended ACI Deep Beam Fatigue Equations]] -- Method with known conservatism
- [[Shear Strength]] -- Property being predicted
- [[Fatigue Loading]] -- Loading condition