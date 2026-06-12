# 2D Structural FEA — Truss · Beam · Frame

A self-contained, browser-based finite element analysis tool for 2D structures.
**No installation or server needed** — just open `index.html` in any modern browser
(double-click it, or drag it into Chrome/Edge/Firefox).

## Features

### Modeling
- **Line tool** — draw beam/frame/truss elements by clicking points (chained drawing)
- **Curve tool** — draw quadratic curves (start / control / end), automatically meshed
  into straight Euler–Bernoulli beam segments (arches, curved girders)
- **Node tool** — add nodes; clicking on an existing element **splits** it (inherits
  properties and interpolates distributed loads)
- Grid snapping (0.5 m) and node snapping; pan (middle-drag / Space) and zoom (wheel)
- Per-element properties: type (frame or truss), E, A, I

### Boundary conditions
- **Pinned** support (restrains ux, uy)
- **Roller** support (restrains uy)
- **Fixed** support (restrains ux, uy, rz)

### Loading
- **Point loads** Fx / Fy at nodes
- **Concentrated moments** at nodes (CCW positive)
- **Distributed / trapezoidal loads** on elements — uniform or linearly varying
  (w₁ → w₂), in global X, global Y, or perpendicular to the member
- **Displacement loading** — prescribed displacements / support settlement
  (δx, δy, θz) at any node

### Results
- **Support reactions** (Rx, Ry, Mz) drawn at supports + tabulated in the sidebar
- **Axial force (N)**, **shear force (V)** and **bending moment (M)** diagrams
  (M drawn on the tension side, sagging positive)
- **Deformed shape** with adjustable scale slider and nodal displacement labels
- **Mouse hover readout** — move the pointer over any point of the structure to read
  N, V, M, δx, δy and |δ| at that exact location; hover a node for its displacements
  and reactions
- Built-in examples: simply supported beam, portal frame, Pratt truss, curved arch

## Theory

- 2D Euler–Bernoulli frame element, 3 DOF per node (ux, uy, rz); truss elements
  carry axial force only (rotational DOFs are released automatically)
- Consistent (work-equivalent) nodal loads for trapezoidal member loads
- Direct stiffness assembly, Gaussian elimination with partial pivoting,
  prescribed-displacement partitioning
- Internal force fields recovered from exact element equilibrium; deflected shape
  from Hermite interpolation plus the fixed-end particular solution of the
  distributed load (so a loaded span bows correctly even as a single element)
- Units: kN, m (E in GPa, A in cm², I in cm⁴ in the UI; displacements shown in mm)

## Verification

The solver block is DOM-free and was verified against closed-form solutions:
simply supported beam under UDL (R = wL/2, Mmax = wL²/8, δ = 5wL⁴/384EI),
cantilever tip load (M = −PL, δ = PL³/3EI), triangular truss member forces,
trapezoidal load reactions (R₁ = W/3, R₂ = 2W/3, Mmax = 16√3 kN·m),
support-settlement rigid-body response, and portal frame global equilibrium.

## Limitations

- Linear elastic, small displacements, static analysis only
- Euler–Bernoulli bending (no shear deformation)
- Rollers act on a horizontal surface (vertical restraint)
- One distributed load per element (split the element for more complex patterns)
