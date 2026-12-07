# Example: fixed-base portal

> **Combination factors are UNVERIFIED.** Pre-filled values; γG, γQ, ξ, ψ0 and ψ2 agree with Arya (2009) Tables 8.7-8.8 and HowTo ch. 1 Tables 3-6, which quote the UK National Annex; UNVERIFIED against BS EN 1990:2002+A1 and its UK National Annex themselves (DATA_MODEL §5). The partial factors γ, ξ and ψ used in §4 must be confirmed against BS EN 1990 and its UK National Annex before these results are used for design.

Linear elastic, first-order analysis of a plane frame in the global X–Z plane (DOFs uX, uZ, rY). Euler–Bernoulli members: no shear deformation, no warping. αcr from a linear eigenvalue analysis with 16 pieces per member. Signs and axes: CONVENTIONS.md (tension positive; My positive in tension on the +z face). Results in kN, kNm, mm, mrad; positions x in m from the member's flexible i-end. Input values are shown as entered.

## 1. Summary

- All 75 self-checks passed (worst normalised error < 1e-12, limit 1e-9; §8).
- 0 warnings, 1 notice (§2).
- Lowest αcr = 103.5 (ULS-610b-09) (§7).
- Combinations: 11 ULS_STR, 3 SLS_CHAR, 1 SLS_QP (§4).

## 2. Messages

| Level | Code | Refers to | Message |
|---|---|---|---|
| notice | COMBINATION_FACTORS_UNVERIFIED | — | Pre-filled values; γG, γQ, ξ, ψ0 and ψ2 agree with Arya (2009) Tables 8.7-8.8 and HowTo ch. 1 Tables 3-6, which quote the UK National Annex; UNVERIFIED against BS EN 1990:2002+A1 and its UK National Annex themselves (DATA_MODEL §5) |

## 3. Input

### 3.1 Materials

| Material | E | G | Density | α |
|---|---|---|---|---|
| S355 | 210 GPa | 81 GPa | 7850 kg/m3 | 12e-6 /K |

### 3.2 Sections

| Section | A | Iy | Iz | J | h_z | h_y | Source |
|---|---|---|---|---|---|---|---|
| col | 110 cm2 | 14300 cm4 | 4800 cm4 | 100 cm4 | — | — | notional |
| raf | 85 cm2 | 29400 cm4 | 1500 cm4 | 60 cm4 | — | — | notional |

### 3.3 Nodes

| Node | x | z |
|---|---|---|
| A | 0 m | 0 m |
| B | 0 m | 5 m |
| C | 12 m | 5 m |
| D | 12 m | 0 m |

### 3.4 Members

Releases include those implied by a truss member. The flexible length runs between the ends of the rigid offsets.

| Member | i | j | Kind | Material | Section | Releases at i | Releases at j | Offset at i | Offset at j | Flexible length (m) |
|---|---|---|---|---|---|---|---|---|---|---|
| AB | A | B | beam | S355 | col | — | — | — | — | 5.000 |
| BC | B | C | beam | S355 | raf | — | — | — | — | 12.00 |
| DC | D | C | beam | S355 | col | — | — | — | — | 5.000 |

### 3.5 Supports

| Node | uX | uZ | rY |
|---|---|---|---|
| A | fixed | fixed | fixed |
| D | fixed | fixed | fixed |

### 3.6 Load cases

| Load case | Action | Exclusive group | Loads |
|---|---|---|---|
| G | PERMANENT | — | 2 |
| Q | IMPOSED_H_ROOF | — | 1 |
| W | WIND | — | 2 |

#### Load case G

| # | Load | On | Values as entered |
|---|---|---|---|
| 1 | self-weight | all members | factor = 1; g = 9.80665 m/s² |
| 2 | distributed | BC | w_a = 6 kN/m; w_b = 6 kN/m; dir = gravity |

#### Load case Q

| # | Load | On | Values as entered |
|---|---|---|---|
| 1 | distributed | BC | w_a = 3 kN/m; w_b = 3 kN/m; dir = gravity |

#### Load case W

| # | Load | On | Values as entered |
|---|---|---|---|
| 1 | distributed | AB | w_a = 2.5 kN/m; w_b = 2.5 kN/m; dir = X |
| 2 | nodal | C | FX = 4 kN |

### 3.7 Combination rules (UNVERIFIED)

ULS expression 6.10a/b; γG,sup = 1.35, γG,inf = 1, γQ = 1.5, ξ = 0.925. Permanent load cases form a single source. IMPOSED_H_ROOF is never combined with WIND (BS EN 1991-1-1 cl. 3.3.2(1), UNVERIFIED). Source: Pre-filled values; γG, γQ, ξ, ψ0 and ψ2 agree with Arya (2009) Tables 8.7-8.8 and HowTo ch. 1 Tables 3-6, which quote the UK National Annex; UNVERIFIED against BS EN 1990:2002+A1 and its UK National Annex themselves (DATA_MODEL §5).

| Action | ψ0 | ψ1 | ψ2 |
|---|---|---|---|
| IMPOSED_H_ROOF | 0.7 | 0 | 0 |
| WIND | 0.5 | 0.2 | 0 |

## 4. Combinations

| Id | Limit state | Expression | Leading | Combination |
|---|---|---|---|---|
| ULS-610a-01 | ULS_STR | 6.10a | — | 1.35×G |
| ULS-610a-02 | ULS_STR | 6.10a | — | 1.35×G + 1.5×0.5×W |
| ULS-610a-03 | ULS_STR | 6.10a | — | 1.35×G + 1.5×0.7×Q |
| ULS-610a-04 | ULS_STR | 6.10a | — | 1×G |
| ULS-610a-05 | ULS_STR | 6.10a | — | 1×G + 1.5×0.5×W |
| ULS-610a-06 | ULS_STR | 6.10a | — | 1×G + 1.5×0.7×Q |
| ULS-610b-07 | ULS_STR | 6.10b | — | 0.925×1.35×G |
| ULS-610b-08 | ULS_STR | 6.10b | W | 0.925×1.35×G + 1.5×W |
| ULS-610b-09 | ULS_STR | 6.10b | Q | 0.925×1.35×G + 1.5×Q |
| ULS-610b-10 | ULS_STR | 6.10b | W | 1×G + 1.5×W |
| ULS-610b-11 | ULS_STR | 6.10b | Q | 1×G + 1.5×Q |
| SLS-C-614b-01 | SLS_CHAR | 6.14b | — | G |
| SLS-C-614b-02 | SLS_CHAR | 6.14b | W | G + W |
| SLS-C-614b-03 | SLS_CHAR | 6.14b | Q | G + Q |
| SLS-QP-616b-01 | SLS_QP | 6.16b | — | G |

## 5. Results by load case

### Load case G

#### G: displacements

| Node | uX (mm) | uZ (mm) | rY (mrad) |
|---|---|---|---|
| A | 0 | 0 | 0 |
| B | 0.05612 | -0.09100 | 2.339 |
| C | -0.05612 | -0.09100 | -2.339 |
| D | 0 | 0 | 0 |

#### G: reactions

Support and spring reactions on the structure, global axes. Σ is the total of each force component; moments act about different points, so they are not summed.

| Node | FX (kN) | FZ (kN) | MY (kNm) |
|---|---|---|---|
| A | 16.70 | 44.16 | 27.69 |
| D | -16.70 | 44.16 | -27.69 |
| Σ | 0 | 88.32 | — |

#### G: member end forces

Internal forces at the member ends (positive-face convention, CONVENTIONS §4): i at x = 0, j at x = L. Bending moments show their tension face. How each is obtained: §9 ("Working").

| Member | End | N (kN) | Vz (kN) | My (kNm) | Working |
|---|---|---|---|---|---|
| AB | i | -44.16 | 16.70 | -27.69 (+X side) | [§9.1](#member-1) |
| AB | j | -39.93 | 16.70 | 55.79 (−X side) | [§9.1](#member-1) |
| BC | i | -16.70 | -39.93 | 55.79 (top) | [§9.2](#member-2) |
| BC | j | -16.70 | 39.93 | 55.79 (top) | [§9.2](#member-2) |
| DC | i | -44.16 | -16.70 | 27.69 (−X side) | [§9.3](#member-3) |
| DC | j | -39.93 | -16.70 | -55.79 (+X side) | [§9.3](#member-3) |

#### G: member extremes

Exact maxima and minima along each member (from the roots of the derivative); x in m from the flexible i-end, smallest x on ties. Deflections are total displacements in local axes.

| Member | Component | Max | at x (m) | Min | at x (m) |
|---|---|---|---|---|---|
| AB | N (kN) | -39.93 | 5.000 | -44.16 | 0 |
| AB | Vz (kN) | 16.70 | 0 | 16.70 | 0 |
| AB | My (kNm) | 55.79 (−X side) | 5.000 | -27.69 (+X side) | 0 |
| AB | ux (mm) | 0 | 0 | -0.09100 | 5.000 |
| AB | uz (mm) | 1.691 | 3.317 | -0.05612 | 5.000 |
| BC | N (kN) | -16.70 | 0 | -16.70 | 0 |
| BC | Vz (kN) | 39.93 | 12.00 | -39.93 | 0 |
| BC | My (kNm) | 55.79 (top) | 0 | -63.99 (bottom) | 6.000 |
| BC | ux (mm) | 0.05612 | 0 | -0.05612 | 12.00 |
| BC | uz (mm) | -0.09100 | 0 | -12.93 | 6.000 |
| DC | N (kN) | -39.93 | 5.000 | -44.16 | 0 |
| DC | Vz (kN) | -16.70 | 0 | -16.70 | 0 |
| DC | My (kNm) | 27.69 (−X side) | 0 | -55.79 (+X side) | 5.000 |
| DC | ux (mm) | 0 | 0 | -0.09100 | 5.000 |
| DC | uz (mm) | 0.05612 | 5.000 | -1.691 | 3.317 |

### Load case Q

#### Q: displacements

| Node | uX (mm) | uZ (mm) | rY (mrad) |
|---|---|---|---|
| A | 0 | 0 | 0 |
| B | 0.02530 | -0.03896 | 1.054 |
| C | -0.02530 | -0.03896 | -1.054 |
| D | 0 | 0 | 0 |

#### Q: reactions

Support and spring reactions on the structure, global axes. Σ is the total of each force component; moments act about different points, so they are not summed.

| Node | FX (kN) | FZ (kN) | MY (kNm) |
|---|---|---|---|
| A | 7.527 | 18.00 | 12.48 |
| D | -7.527 | 18.00 | -12.48 |
| Σ | 0 | 36.00 | — |

#### Q: member end forces

Internal forces at the member ends (positive-face convention, CONVENTIONS §4): i at x = 0, j at x = L. Bending moments show their tension face. How each is obtained: §9 ("Working").

| Member | End | N (kN) | Vz (kN) | My (kNm) | Working |
|---|---|---|---|---|---|
| AB | i | -18.00 | 7.527 | -12.48 (+X side) | [§9.1](#member-1) |
| AB | j | -18.00 | 7.527 | 25.15 (−X side) | [§9.1](#member-1) |
| BC | i | -7.527 | -18.00 | 25.15 (top) | [§9.2](#member-2) |
| BC | j | -7.527 | 18.00 | 25.15 (top) | [§9.2](#member-2) |
| DC | i | -18.00 | -7.527 | 12.48 (−X side) | [§9.3](#member-3) |
| DC | j | -18.00 | -7.527 | -25.15 (+X side) | [§9.3](#member-3) |

#### Q: member extremes

Exact maxima and minima along each member (from the roots of the derivative); x in m from the flexible i-end, smallest x on ties. Deflections are total displacements in local axes.

| Member | Component | Max | at x (m) | Min | at x (m) |
|---|---|---|---|---|---|
| AB | N (kN) | -18.00 | 0 | -18.00 | 0 |
| AB | Vz (kN) | 7.527 | 0 | 7.527 | 0 |
| AB | My (kNm) | 25.15 (−X side) | 5.000 | -12.48 (+X side) | 0 |
| AB | ux (mm) | 0 | 0 | -0.03896 | 5.000 |
| AB | uz (mm) | 0.7624 | 3.317 | -0.02530 | 5.000 |
| BC | N (kN) | -7.527 | 0 | -7.527 | 0 |
| BC | Vz (kN) | 18.00 | 12.00 | -18.00 | 0 |
| BC | My (kNm) | 25.15 (top) | 0 | -28.85 (bottom) | 6.000 |
| BC | ux (mm) | 0.02530 | 0 | -0.02530 | 12.00 |
| BC | uz (mm) | -0.03896 | 0 | -5.826 | 6.000 |
| DC | N (kN) | -18.00 | 0 | -18.00 | 0 |
| DC | Vz (kN) | -7.527 | 0 | -7.527 | 0 |
| DC | My (kNm) | 12.48 (−X side) | 0 | -25.15 (+X side) | 5.000 |
| DC | ux (mm) | 0 | 0 | -0.03896 | 5.000 |
| DC | uz (mm) | 0.02530 | 5.000 | -0.7624 | 3.317 |

### Load case W

#### W: displacements

| Node | uX (mm) | uZ (mm) | rY (mrad) |
|---|---|---|---|
| A | 0 | 0 | 0 |
| B | 2.473 | 0.003082 | 0.2018 |
| C | 2.469 | -0.003082 | 0.3527 |
| D | 0 | 0 | 0 |

#### W: reactions

Support and spring reactions on the structure, global axes. Σ is the total of each force component; moments act about different points, so they are not summed.

| Node | FX (kN) | FZ (kN) | MY (kNm) |
|---|---|---|---|
| A | -11.92 | -1.424 | -20.61 |
| D | -4.575 | 1.424 | -13.56 |
| Σ | -16.50 | 0 | — |

#### W: member end forces

Internal forces at the member ends (positive-face convention, CONVENTIONS §4): i at x = 0, j at x = L. Bending moments show their tension face. How each is obtained: §9 ("Working").

| Member | End | N (kN) | Vz (kN) | My (kNm) | Working |
|---|---|---|---|---|---|
| AB | i | 1.424 | -11.92 | 20.61 (−X side) | [§9.1](#member-1) |
| AB | j | 1.424 | 0.5754 | -7.766 (+X side) | [§9.1](#member-1) |
| BC | i | -0.5754 | 1.424 | -7.766 (bottom) | [§9.2](#member-2) |
| BC | j | -0.5754 | 1.424 | 9.320 (top) | [§9.2](#member-2) |
| DC | i | -1.424 | -4.575 | 13.56 (−X side) | [§9.3](#member-3) |
| DC | j | -1.424 | -4.575 | -9.320 (+X side) | [§9.3](#member-3) |

#### W: member extremes

Exact maxima and minima along each member (from the roots of the derivative); x in m from the flexible i-end, smallest x on ties. Deflections are total displacements in local axes.

| Member | Component | Max | at x (m) | Min | at x (m) |
|---|---|---|---|---|---|
| AB | N (kN) | 1.424 | 0 | 1.424 | 0 |
| AB | Vz (kN) | 0.5754 | 5.000 | -11.92 | 0 |
| AB | My (kNm) | 20.61 (−X side) | 0 | -7.833 (+X side) | 4.770 |
| AB | ux (mm) | 0.003082 | 5.000 | 0 | 0 |
| AB | uz (mm) | 0 | 0 | -2.473 | 5.000 |
| BC | N (kN) | -0.5754 | 0 | -0.5754 | 0 |
| BC | Vz (kN) | 1.424 | 0 | 1.424 | 0 |
| BC | My (kNm) | 9.320 (top) | 12.00 | -7.766 (bottom) | 0 |
| BC | ux (mm) | 2.473 | 0 | 2.469 | 12.00 |
| BC | uz (mm) | 0.4797 | 8.955 | -0.1797 | 1.954 |
| DC | N (kN) | -1.424 | 0 | -1.424 | 0 |
| DC | Vz (kN) | -4.575 | 0 | -4.575 | 0 |
| DC | My (kNm) | 13.56 (−X side) | 0 | -9.320 (+X side) | 5.000 |
| DC | ux (mm) | 0 | 0 | -0.003082 | 5.000 |
| DC | uz (mm) | 0 | 0 | -2.469 | 5.000 |

## 6. Envelopes

Over all combinations of each limit state: the largest maximum and the smallest minimum of each component along each member, where it occurs, and the combination that gives it. Where several combinations give the same value (within 1e-9), the first in §4 is named. Bending moments show their tension face.

### ULS_STR envelope of member extremes

Ultimate limit state STR/GEO, EN 1990 6.10 or 6.10a/b; 11 combinations.

| Member | Component | Max | at x (m) | Max by | Min | at x (m) | Min by |
|---|---|---|---|---|---|---|---|
| AB | N (kN) | -37.79 | 5.000 | ULS-610b-10 | -82.14 | 0 | ULS-610b-09 |
| AB | Vz (kN) | 32.14 | 0 | ULS-610b-09 | -1.192 | 0 | ULS-610b-10 |
| AB | My (kNm) | 107.4 (−X side) | 5.000 | ULS-610b-09 | -53.30 (+X side) | 0 | ULS-610b-09 |
| BC | N (kN) | -16.70 | 0 | ULS-610a-04 | -32.14 | 0 | ULS-610b-09 |
| BC | Vz (kN) | 76.86 | 12.00 | ULS-610b-09 | -76.86 | 0 | ULS-610b-09 |
| BC | My (kNm) | 107.4 (top) | 0 | ULS-610b-09 | -123.2 (bottom) | 6.000 | ULS-610b-09 |
| DC | N (kN) | -39.93 | 5.000 | ULS-610a-04 | -82.14 | 0 | ULS-610b-09 |
| DC | Vz (kN) | -16.70 | 0 | ULS-610a-04 | -32.14 | 0 | ULS-610b-09 |
| DC | My (kNm) | 54.91 (−X side) | 0 | ULS-610b-08 | -107.4 (+X side) | 5.000 | ULS-610b-09 |

### ULS_STR envelope of support reactions

| Node | Component | Max | Max by | Min | Min by |
|---|---|---|---|---|---|
| A | FX (kN) | 32.14 | ULS-610b-09 | -1.192 | ULS-610b-10 |
| A | FZ (kN) | 82.14 | ULS-610b-09 | 42.02 | ULS-610b-10 |
| A | MY (kNm) | 53.30 | ULS-610b-09 | -3.220 | ULS-610b-10 |
| D | FX (kN) | -16.70 | ULS-610a-04 | -32.14 | ULS-610b-09 |
| D | FZ (kN) | 82.14 | ULS-610b-09 | 44.16 | ULS-610a-04 |
| D | MY (kNm) | -27.69 | ULS-610a-04 | -54.91 | ULS-610b-08 |

### SLS_CHAR envelope of member extremes

Serviceability, characteristic (6.14b); 3 combinations.

| Member | Component | Max | at x (m) | Max by | Min | at x (m) | Min by |
|---|---|---|---|---|---|---|---|
| AB | N (kN) | -38.50 | 5.000 | SLS-C-614b-02 | -62.16 | 0 | SLS-C-614b-03 |
| AB | Vz (kN) | 24.22 | 0 | SLS-C-614b-03 | 4.770 | 0 | SLS-C-614b-02 |
| AB | My (kNm) | 80.93 (−X side) | 5.000 | SLS-C-614b-03 | -40.17 (+X side) | 0 | SLS-C-614b-03 |
| AB | ux (mm) | 0 | 0 | SLS-C-614b-01 | -0.1300 | 5.000 | SLS-C-614b-03 |
| AB | uz (mm) | 2.453 | 3.317 | SLS-C-614b-03 | -2.529 | 5.000 | SLS-C-614b-02 |
| BC | N (kN) | -16.70 | 0 | SLS-C-614b-01 | -24.22 | 0 | SLS-C-614b-03 |
| BC | Vz (kN) | 57.93 | 12.00 | SLS-C-614b-03 | -57.93 | 0 | SLS-C-614b-03 |
| BC | My (kNm) | 80.93 (top) | 0 | SLS-C-614b-03 | -92.84 (bottom) | 6.000 | SLS-C-614b-03 |
| BC | ux (mm) | 2.529 | 0 | SLS-C-614b-02 | -0.08142 | 12.00 | SLS-C-614b-03 |
| BC | uz (mm) | -0.08792 | 0 | SLS-C-614b-02 | -18.75 | 6.000 | SLS-C-614b-03 |
| DC | N (kN) | -39.93 | 5.000 | SLS-C-614b-01 | -62.16 | 0 | SLS-C-614b-03 |
| DC | Vz (kN) | -16.70 | 0 | SLS-C-614b-01 | -24.22 | 0 | SLS-C-614b-03 |
| DC | My (kNm) | 41.25 (−X side) | 0 | SLS-C-614b-02 | -80.93 (+X side) | 5.000 | SLS-C-614b-03 |
| DC | ux (mm) | 0 | 0 | SLS-C-614b-01 | -0.1300 | 5.000 | SLS-C-614b-03 |
| DC | uz (mm) | 0.08142 | 5.000 | SLS-C-614b-03 | -3.443 | 3.878 | SLS-C-614b-02 |

### SLS_CHAR envelope of support reactions

| Node | Component | Max | Max by | Min | Min by |
|---|---|---|---|---|---|
| A | FX (kN) | 24.22 | SLS-C-614b-03 | 4.770 | SLS-C-614b-02 |
| A | FZ (kN) | 62.16 | SLS-C-614b-03 | 42.74 | SLS-C-614b-02 |
| A | MY (kNm) | 40.17 | SLS-C-614b-03 | 7.084 | SLS-C-614b-02 |
| D | FX (kN) | -16.70 | SLS-C-614b-01 | -24.22 | SLS-C-614b-03 |
| D | FZ (kN) | 62.16 | SLS-C-614b-03 | 44.16 | SLS-C-614b-01 |
| D | MY (kNm) | -27.69 | SLS-C-614b-01 | -41.25 | SLS-C-614b-02 |

### SLS_QP envelope of member extremes

Serviceability, quasi-permanent (6.16b); 1 combination.

| Member | Component | Max | at x (m) | Max by | Min | at x (m) | Min by |
|---|---|---|---|---|---|---|---|
| AB | N (kN) | -39.93 | 5.000 | SLS-QP-616b-01 | -44.16 | 0 | SLS-QP-616b-01 |
| AB | Vz (kN) | 16.70 | 0 | SLS-QP-616b-01 | 16.70 | 0 | SLS-QP-616b-01 |
| AB | My (kNm) | 55.79 (−X side) | 5.000 | SLS-QP-616b-01 | -27.69 (+X side) | 0 | SLS-QP-616b-01 |
| AB | ux (mm) | 0 | 0 | SLS-QP-616b-01 | -0.09100 | 5.000 | SLS-QP-616b-01 |
| AB | uz (mm) | 1.691 | 3.317 | SLS-QP-616b-01 | -0.05612 | 5.000 | SLS-QP-616b-01 |
| BC | N (kN) | -16.70 | 0 | SLS-QP-616b-01 | -16.70 | 0 | SLS-QP-616b-01 |
| BC | Vz (kN) | 39.93 | 12.00 | SLS-QP-616b-01 | -39.93 | 0 | SLS-QP-616b-01 |
| BC | My (kNm) | 55.79 (top) | 0 | SLS-QP-616b-01 | -63.99 (bottom) | 6.000 | SLS-QP-616b-01 |
| BC | ux (mm) | 0.05612 | 0 | SLS-QP-616b-01 | -0.05612 | 12.00 | SLS-QP-616b-01 |
| BC | uz (mm) | -0.09100 | 0 | SLS-QP-616b-01 | -12.93 | 6.000 | SLS-QP-616b-01 |
| DC | N (kN) | -39.93 | 5.000 | SLS-QP-616b-01 | -44.16 | 0 | SLS-QP-616b-01 |
| DC | Vz (kN) | -16.70 | 0 | SLS-QP-616b-01 | -16.70 | 0 | SLS-QP-616b-01 |
| DC | My (kNm) | 27.69 (−X side) | 0 | SLS-QP-616b-01 | -55.79 (+X side) | 5.000 | SLS-QP-616b-01 |
| DC | ux (mm) | 0 | 0 | SLS-QP-616b-01 | -0.09100 | 5.000 | SLS-QP-616b-01 |
| DC | uz (mm) | 0.05612 | 5.000 | SLS-QP-616b-01 | -1.691 | 3.317 | SLS-QP-616b-01 |

### SLS_QP envelope of support reactions

| Node | Component | Max | Max by | Min | Min by |
|---|---|---|---|---|---|
| A | FX (kN) | 16.70 | SLS-QP-616b-01 | 16.70 | SLS-QP-616b-01 |
| A | FZ (kN) | 44.16 | SLS-QP-616b-01 | 44.16 | SLS-QP-616b-01 |
| A | MY (kNm) | 27.69 | SLS-QP-616b-01 | 27.69 | SLS-QP-616b-01 |
| D | FX (kN) | -16.70 | SLS-QP-616b-01 | -16.70 | SLS-QP-616b-01 |
| D | FZ (kN) | 44.16 | SLS-QP-616b-01 | 44.16 | SLS-QP-616b-01 |
| D | MY (kNm) | -27.69 | SLS-QP-616b-01 | -27.69 | SLS-QP-616b-01 |

## 7. Elastic critical load factor αcr

Lowest positive λ of (K + λ·K_G(N)) φ = 0, with each member cut into 16 pieces (DATA_MODEL §6). In-plane flexural modes only: the model has no warping DOF, so lateral–torsional and flexural–torsional buckling are not captured. The αcr < 10 criterion is from EN 1993-1-1 cl. 5.2.1 (secondary source; sub-clause (3) UNVERIFIED). "none" means no compression, so no positive critical load factor.

| Load case or combination | αcr | < 10 |
|---|---|---|
| G | 196.3 | no |
| ULS-610a-01 | 145.4 | no |
| ULS-610a-02 | 145.3 | no |
| ULS-610a-03 | 108.8 | no |
| ULS-610a-04 | 196.3 | no |
| ULS-610a-05 | 196.1 | no |
| ULS-610a-06 | 135.0 | no |
| ULS-610b-07 | 157.2 | no |
| ULS-610b-08 | 156.9 | no |
| ULS-610b-09 | 103.5 | no |
| ULS-610b-10 | 195.9 | no |
| ULS-610b-11 | 119.1 | no |

## 8. Self-checks

Normalised errors (DATA_MODEL §6). "Applied to" counts the load cases and combinations checked.

| Check | Applied to | Worst normalised error | Limit | Result |
|---|---|---|---|---|
| global equilibrium FX | 18 | < 1e-12 | 1e-9 | pass |
| global equilibrium FZ | 18 | < 1e-12 | 1e-9 | pass |
| global equilibrium MY | 18 | < 1e-12 | 1e-9 | pass |
| solution residual | 3 | < 1e-12 | 1e-9 | pass |
| joint equilibrium (forces) | 3 | < 1e-12 | 1e-9 | pass |
| joint equilibrium (moments) | 3 | < 1e-12 | 1e-9 | pass |
| member equilibrium (forces) | 3 | < 1e-12 | 1e-9 | pass |
| member equilibrium (moments) | 3 | < 1e-12 | 1e-9 | pass |
| member compatibility (translations) | 3 | < 1e-12 | 1e-9 | pass |
| member compatibility (rotations) | 3 | < 1e-12 | 1e-9 | pass |

## 9. Member calculations

How each member's results in §5 are obtained, for checking by hand. All values are the engine's own (frame_engine.working); each step uses only numbers printed in the step before. Combination results are the factored sums of the load-case results in §4: the analysis is linear. Axes and signs: CONVENTIONS §3–5.

1. **End displacements.** The flexible end moves with its node through the rigid offset (oX, oZ): DX = uX + rY·oZ, DZ = uZ − rY·oX. In local axes: u = xX·DX + xZ·DZ, w = zX·DX + zZ·DZ, θy = ±rY (+ when local y is +Y). A released component (marked *) is its own unknown, solved with the structure, so it is not taken from the node.
2. **Deformations.** e = u_j − u_i, ψ = (w_j − w_i)/L, and the end rotations θi, θj. They are computed before rounding.
3. **End forces from the deformations** (slope-deflection equations: the element stiffness matrix written out). End forces are those of the nodes on the member, in local axes:

```
Fx,i = −(EA/L)·e                     Fx,j = +(EA/L)·e
My,i = (2EIy/L)·(2θi + θj + 3ψ)      My,j = (2EIy/L)·(θi + 2θj + 3ψ)
Fz,i = −(My,i + My,j)/L              Fz,j = −Fz,i
```

   With e in mm, θ and ψ in mrad, EA/L in kN/mm, 2EIy/L in kNm/mrad and L in m, these give kN and kNm.
4. **Fixed-end forces** of each member load with both ends held, from the exact diagrams (cantilever method, member_loads.py). For example, a uniform qz over the whole length gives Fz,i = Fz,j = −qz·L/2, My,i = +qz·L²/12, My,j = −qz·L²/12. Nodal loads act on the nodes and do not appear here.
5. **End forces** = deformation part + fixed-end part. The internal forces at the ends follow (CONVENTIONS §5): R(0) = −F_i, R(L) = +F_j.
6. **Free body.** End forces and member loads balance: ΣFx = 0, ΣFz = 0, and ΣMy about the i-end = My,i + My,j − L·Fz,j + loads = 0.
7. **Along the member** by statics from the i-end: N = −Fx,i − ∫qx − ΣPx, Vz = −Fz,i − ∫qz − ΣPz, My = −My,i + ∫Vz dx − ΣM. The stations include the ends, load positions, midspan and the maximum and minimum of My, which lie at an end, at a load position or where Vz = 0. uz is the total local displacement.

<a id="member-1"></a>

### 9.1 Member AB

AB: A → B, beam, material S355, section col.

**AB: geometry and stiffness**

| Quantity | Value |
|---|---|
| Flexible i-end (X, Z) | (0, 0) m |
| Flexible j-end (X, Z) | (0, 5.000) m |
| L | 5.000 m |
| Local x (X, Z) | (0, 1.000) |
| Local z (X, Z) | (-1.000, 0) |
| Local y | +Y |
| EA | 2310000 kN |
| EIy | 30030 kNm² |
| EA/L | 462.0 kN/mm |
| 2EIy/L | 12.01 kNm/mrad |
| Releases | i: —; j: — |

#### AB under G

**AB under G: end displacements**

| End | Node | uX (mm) | uZ (mm) | rY (mrad) | Offset (X, Z) (m) | DX (mm) | DZ (mm) | u (mm) | w (mm) | θy (mrad) |
|---|---|---|---|---|---|---|---|---|---|---|
| i | A | 0 | 0 | 0 | (0, 0) | 0 | 0 | 0 | 0 | 0 |
| j | B | 0.05612 | -0.09100 | 2.339 | (0, 0) | 0.05612 | -0.09100 | -0.09100 | -0.05612 | 2.339 |

**AB under G: deformations**

| Quantity | Value |
|---|---|
| e = u_j − u_i (mm) | -0.09100 |
| ψ = (w_j − w_i)/L (mrad) | -0.01122 |
| θi (mrad) | 0 |
| θj (mrad) | 2.339 |

**AB under G: fixed-end forces**

| # | Member load (local axes) | Fx,i (kN) | Fz,i (kN) | My,i (kNm) | Fx,j (kN) | Fz,j (kN) | My,j (kNm) |
|---|---|---|---|---|---|---|---|
| 1 | distributed qx = -0.8468 kN/m from x = 0 to 5.000 m | 2.117 | 0 | 0 | 2.117 | 0 | 0 |
| Σ |  | 2.117 | 0 | 0 | 2.117 | 0 | 0 |

**AB under G: end forces**

| End force | Unit | From deformation | Fixed-end | Total | Internal force | Value |
|---|---|---|---|---|---|---|
| Fx,i | kN | 42.04 | 2.117 | 44.16 | N(0) = −Fx,i | -44.16 |
| Fz,i | kN | -16.70 | 0 | -16.70 | Vz(0) = −Fz,i | 16.70 |
| My,i | kNm | 27.69 | 0 | 27.69 | My(0) = −My,i | -27.69 (+X side) |
| Fx,j | kN | -42.04 | 2.117 | -39.93 | N(L) = +Fx,j | -39.93 |
| Fz,j | kN | 16.70 | 0 | 16.70 | Vz(L) = +Fz,j | 16.70 |
| My,j | kNm | 55.79 | 0 | 55.79 | My(L) = +My,j | 55.79 (−X side) |

**AB under G: free body**

| Equation | End forces | Member loads | Sum |
|---|---|---|---|
| ΣFx = Fx,i + Fx,j + loads (kN) | 4.234 | -4.234 | 0 |
| ΣFz = Fz,i + Fz,j + loads (kN) | 0 | 0 | 0 |
| ΣMy about i = My,i + My,j − L·Fz,j + loads (kNm) | 0 | 0 | 0 |

**AB under G: internal forces along the member**

| x (m) | N (kN) | Vz (kN) | My (kNm) | Tension face | uz (mm) |
|---|---|---|---|---|---|
| 0 | -44.16 | 16.70 | -27.69 | −z (+X side) | 0 |
| 2.500 | -42.04 | 16.70 | 14.05 | +z (−X side) | 1.434 |
| 5.000 | -39.93 | 16.70 | 55.79 | +z (−X side) | -0.05612 |

#### AB under Q

**AB under Q: end displacements**

| End | Node | uX (mm) | uZ (mm) | rY (mrad) | Offset (X, Z) (m) | DX (mm) | DZ (mm) | u (mm) | w (mm) | θy (mrad) |
|---|---|---|---|---|---|---|---|---|---|---|
| i | A | 0 | 0 | 0 | (0, 0) | 0 | 0 | 0 | 0 | 0 |
| j | B | 0.02530 | -0.03896 | 1.054 | (0, 0) | 0.02530 | -0.03896 | -0.03896 | -0.02530 | 1.054 |

**AB under Q: deformations**

| Quantity | Value |
|---|---|
| e = u_j − u_i (mm) | -0.03896 |
| ψ = (w_j − w_i)/L (mrad) | -0.005060 |
| θi (mrad) | 0 |
| θj (mrad) | 1.054 |

No member loads on AB in Q: the fixed-end forces are zero.

**AB under Q: end forces**

| End force | Unit | From deformation | Fixed-end | Total | Internal force | Value |
|---|---|---|---|---|---|---|
| Fx,i | kN | 18.00 | 0 | 18.00 | N(0) = −Fx,i | -18.00 |
| Fz,i | kN | -7.527 | 0 | -7.527 | Vz(0) = −Fz,i | 7.527 |
| My,i | kNm | 12.48 | 0 | 12.48 | My(0) = −My,i | -12.48 (+X side) |
| Fx,j | kN | -18.00 | 0 | -18.00 | N(L) = +Fx,j | -18.00 |
| Fz,j | kN | 7.527 | 0 | 7.527 | Vz(L) = +Fz,j | 7.527 |
| My,j | kNm | 25.15 | 0 | 25.15 | My(L) = +My,j | 25.15 (−X side) |

**AB under Q: free body**

| Equation | End forces | Member loads | Sum |
|---|---|---|---|
| ΣFx = Fx,i + Fx,j + loads (kN) | 0 | 0 | 0 |
| ΣFz = Fz,i + Fz,j + loads (kN) | 0 | 0 | 0 |
| ΣMy about i = My,i + My,j − L·Fz,j + loads (kNm) | 0 | 0 | 0 |

**AB under Q: internal forces along the member**

| x (m) | N (kN) | Vz (kN) | My (kNm) | Tension face | uz (mm) |
|---|---|---|---|---|---|
| 0 | -18.00 | 7.527 | -12.48 | −z (+X side) | 0 |
| 2.500 | -18.00 | 7.527 | 6.333 | +z (−X side) | 0.6464 |
| 5.000 | -18.00 | 7.527 | 25.15 | +z (−X side) | -0.02530 |

#### AB under W

**AB under W: end displacements**

| End | Node | uX (mm) | uZ (mm) | rY (mrad) | Offset (X, Z) (m) | DX (mm) | DZ (mm) | u (mm) | w (mm) | θy (mrad) |
|---|---|---|---|---|---|---|---|---|---|---|
| i | A | 0 | 0 | 0 | (0, 0) | 0 | 0 | 0 | 0 | 0 |
| j | B | 2.473 | 0.003082 | 0.2018 | (0, 0) | 2.473 | 0.003082 | 0.003082 | -2.473 | 0.2018 |

**AB under W: deformations**

| Quantity | Value |
|---|---|
| e = u_j − u_i (mm) | 0.003082 |
| ψ = (w_j − w_i)/L (mrad) | -0.4946 |
| θi (mrad) | 0 |
| θj (mrad) | 0.2018 |

**AB under W: fixed-end forces**

| # | Member load (local axes) | Fx,i (kN) | Fz,i (kN) | My,i (kNm) | Fx,j (kN) | Fz,j (kN) | My,j (kNm) |
|---|---|---|---|---|---|---|---|
| 1 | distributed qz = -2.500 kN/m from x = 0 to 5.000 m | 0 | 6.250 | -5.208 | 0 | 6.250 | 5.208 |
| Σ |  | 0 | 6.250 | -5.208 | 0 | 6.250 | 5.208 |

**AB under W: end forces**

| End force | Unit | From deformation | Fixed-end | Total | Internal force | Value |
|---|---|---|---|---|---|---|
| Fx,i | kN | -1.424 | 0 | -1.424 | N(0) = −Fx,i | 1.424 |
| Fz,i | kN | 5.675 | 6.250 | 11.92 | Vz(0) = −Fz,i | -11.92 |
| My,i | kNm | -15.40 | -5.208 | -20.61 | My(0) = −My,i | 20.61 (−X side) |
| Fx,j | kN | 1.424 | 0 | 1.424 | N(L) = +Fx,j | 1.424 |
| Fz,j | kN | -5.675 | 6.250 | 0.5754 | Vz(L) = +Fz,j | 0.5754 |
| My,j | kNm | -12.97 | 5.208 | -7.766 | My(L) = +My,j | -7.766 (+X side) |

**AB under W: free body**

| Equation | End forces | Member loads | Sum |
|---|---|---|---|
| ΣFx = Fx,i + Fx,j + loads (kN) | 0 | 0 | 0 |
| ΣFz = Fz,i + Fz,j + loads (kN) | 12.50 | -12.50 | 0 |
| ΣMy about i = My,i + My,j − L·Fz,j + loads (kNm) | -31.25 | 31.25 | 0 |

**AB under W: internal forces along the member**

| x (m) | N (kN) | Vz (kN) | My (kNm) | Tension face | uz (mm) |
|---|---|---|---|---|---|
| 0 | 1.424 | -11.92 | 20.61 | +z (−X side) | 0 |
| 2.500 | 1.424 | -5.675 | -1.392 | −z (+X side) | -1.246 |
| 4.770 | 1.424 | 0 | -7.833 | −z (+X side) | -2.419 |
| 5.000 | 1.424 | 0.5754 | -7.766 | −z (+X side) | -2.473 |

<a id="member-2"></a>

### 9.2 Member BC

BC: B → C, beam, material S355, section raf.

**BC: geometry and stiffness**

| Quantity | Value |
|---|---|
| Flexible i-end (X, Z) | (0, 5.000) m |
| Flexible j-end (X, Z) | (12.00, 5.000) m |
| L | 12.00 m |
| Local x (X, Z) | (1.000, 0) |
| Local z (X, Z) | (0, 1.000) |
| Local y | +Y |
| EA | 1785000 kN |
| EIy | 61740 kNm² |
| EA/L | 148.8 kN/mm |
| 2EIy/L | 10.29 kNm/mrad |
| Releases | i: —; j: — |

#### BC under G

**BC under G: end displacements**

| End | Node | uX (mm) | uZ (mm) | rY (mrad) | Offset (X, Z) (m) | DX (mm) | DZ (mm) | u (mm) | w (mm) | θy (mrad) |
|---|---|---|---|---|---|---|---|---|---|---|
| i | B | 0.05612 | -0.09100 | 2.339 | (0, 0) | 0.05612 | -0.09100 | 0.05612 | -0.09100 | 2.339 |
| j | C | -0.05612 | -0.09100 | -2.339 | (0, 0) | -0.05612 | -0.09100 | -0.05612 | -0.09100 | -2.339 |

**BC under G: deformations**

| Quantity | Value |
|---|---|
| e = u_j − u_i (mm) | -0.1122 |
| ψ = (w_j − w_i)/L (mrad) | 0 |
| θi (mrad) | 2.339 |
| θj (mrad) | -2.339 |

**BC under G: fixed-end forces**

| # | Member load (local axes) | Fx,i (kN) | Fz,i (kN) | My,i (kNm) | Fx,j (kN) | Fz,j (kN) | My,j (kNm) |
|---|---|---|---|---|---|---|---|
| 1 | distributed qz = -0.6543 kN/m from x = 0 to 12.00 m | 0 | 3.926 | -7.852 | 0 | 3.926 | 7.852 |
| 2 | distributed qz = -6.000 kN/m from x = 0 to 12.00 m | 0 | 36.00 | -72.00 | 0 | 36.00 | 72.00 |
| Σ |  | 0 | 39.93 | -79.85 | 0 | 39.93 | 79.85 |

**BC under G: end forces**

| End force | Unit | From deformation | Fixed-end | Total | Internal force | Value |
|---|---|---|---|---|---|---|
| Fx,i | kN | 16.70 | 0 | 16.70 | N(0) = −Fx,i | -16.70 |
| Fz,i | kN | 0 | 39.93 | 39.93 | Vz(0) = −Fz,i | -39.93 |
| My,i | kNm | 24.07 | -79.85 | -55.79 | My(0) = −My,i | 55.79 (top) |
| Fx,j | kN | -16.70 | 0 | -16.70 | N(L) = +Fx,j | -16.70 |
| Fz,j | kN | 0 | 39.93 | 39.93 | Vz(L) = +Fz,j | 39.93 |
| My,j | kNm | -24.07 | 79.85 | 55.79 | My(L) = +My,j | 55.79 (top) |

**BC under G: free body**

| Equation | End forces | Member loads | Sum |
|---|---|---|---|
| ΣFx = Fx,i + Fx,j + loads (kN) | 0 | 0 | 0 |
| ΣFz = Fz,i + Fz,j + loads (kN) | 79.85 | -79.85 | 0 |
| ΣMy about i = My,i + My,j − L·Fz,j + loads (kNm) | -479.1 | 479.1 | 0 |

**BC under G: internal forces along the member**

| x (m) | N (kN) | Vz (kN) | My (kNm) | Tension face | uz (mm) |
|---|---|---|---|---|---|
| 0 | -16.70 | -39.93 | 55.79 | +z (top) | -0.09100 |
| 6.000 | -16.70 | 0 | -63.99 | −z (bottom) | -12.93 |
| 12.00 | -16.70 | 39.93 | 55.79 | +z (top) | -0.09100 |

#### BC under Q

**BC under Q: end displacements**

| End | Node | uX (mm) | uZ (mm) | rY (mrad) | Offset (X, Z) (m) | DX (mm) | DZ (mm) | u (mm) | w (mm) | θy (mrad) |
|---|---|---|---|---|---|---|---|---|---|---|
| i | B | 0.02530 | -0.03896 | 1.054 | (0, 0) | 0.02530 | -0.03896 | 0.02530 | -0.03896 | 1.054 |
| j | C | -0.02530 | -0.03896 | -1.054 | (0, 0) | -0.02530 | -0.03896 | -0.02530 | -0.03896 | -1.054 |

**BC under Q: deformations**

| Quantity | Value |
|---|---|
| e = u_j − u_i (mm) | -0.05060 |
| ψ = (w_j − w_i)/L (mrad) | 0 |
| θi (mrad) | 1.054 |
| θj (mrad) | -1.054 |

**BC under Q: fixed-end forces**

| # | Member load (local axes) | Fx,i (kN) | Fz,i (kN) | My,i (kNm) | Fx,j (kN) | Fz,j (kN) | My,j (kNm) |
|---|---|---|---|---|---|---|---|
| 1 | distributed qz = -3.000 kN/m from x = 0 to 12.00 m | 0 | 18.00 | -36.00 | 0 | 18.00 | 36.00 |
| Σ |  | 0 | 18.00 | -36.00 | 0 | 18.00 | 36.00 |

**BC under Q: end forces**

| End force | Unit | From deformation | Fixed-end | Total | Internal force | Value |
|---|---|---|---|---|---|---|
| Fx,i | kN | 7.527 | 0 | 7.527 | N(0) = −Fx,i | -7.527 |
| Fz,i | kN | 0 | 18.00 | 18.00 | Vz(0) = −Fz,i | -18.00 |
| My,i | kNm | 10.85 | -36.00 | -25.15 | My(0) = −My,i | 25.15 (top) |
| Fx,j | kN | -7.527 | 0 | -7.527 | N(L) = +Fx,j | -7.527 |
| Fz,j | kN | 0 | 18.00 | 18.00 | Vz(L) = +Fz,j | 18.00 |
| My,j | kNm | -10.85 | 36.00 | 25.15 | My(L) = +My,j | 25.15 (top) |

**BC under Q: free body**

| Equation | End forces | Member loads | Sum |
|---|---|---|---|
| ΣFx = Fx,i + Fx,j + loads (kN) | 0 | 0 | 0 |
| ΣFz = Fz,i + Fz,j + loads (kN) | 36.00 | -36.00 | 0 |
| ΣMy about i = My,i + My,j − L·Fz,j + loads (kNm) | -216.0 | 216.0 | 0 |

**BC under Q: internal forces along the member**

| x (m) | N (kN) | Vz (kN) | My (kNm) | Tension face | uz (mm) |
|---|---|---|---|---|---|
| 0 | -7.527 | -18.00 | 25.15 | +z (top) | -0.03896 |
| 6.000 | -7.527 | 0 | -28.85 | −z (bottom) | -5.826 |
| 12.00 | -7.527 | 18.00 | 25.15 | +z (top) | -0.03896 |

#### BC under W

**BC under W: end displacements**

| End | Node | uX (mm) | uZ (mm) | rY (mrad) | Offset (X, Z) (m) | DX (mm) | DZ (mm) | u (mm) | w (mm) | θy (mrad) |
|---|---|---|---|---|---|---|---|---|---|---|
| i | B | 2.473 | 0.003082 | 0.2018 | (0, 0) | 2.473 | 0.003082 | 2.473 | 0.003082 | 0.2018 |
| j | C | 2.469 | -0.003082 | 0.3527 | (0, 0) | 2.469 | -0.003082 | 2.469 | -0.003082 | 0.3527 |

**BC under W: deformations**

| Quantity | Value |
|---|---|
| e = u_j − u_i (mm) | -0.003868 |
| ψ = (w_j − w_i)/L (mrad) | -0.0005137 |
| θi (mrad) | 0.2018 |
| θj (mrad) | 0.3527 |

No member loads on BC in W: the fixed-end forces are zero.

**BC under W: end forces**

| End force | Unit | From deformation | Fixed-end | Total | Internal force | Value |
|---|---|---|---|---|---|---|
| Fx,i | kN | 0.5754 | 0 | 0.5754 | N(0) = −Fx,i | -0.5754 |
| Fz,i | kN | -1.424 | 0 | -1.424 | Vz(0) = −Fz,i | 1.424 |
| My,i | kNm | 7.766 | 0 | 7.766 | My(0) = −My,i | -7.766 (bottom) |
| Fx,j | kN | -0.5754 | 0 | -0.5754 | N(L) = +Fx,j | -0.5754 |
| Fz,j | kN | 1.424 | 0 | 1.424 | Vz(L) = +Fz,j | 1.424 |
| My,j | kNm | 9.320 | 0 | 9.320 | My(L) = +My,j | 9.320 (top) |

**BC under W: free body**

| Equation | End forces | Member loads | Sum |
|---|---|---|---|
| ΣFx = Fx,i + Fx,j + loads (kN) | 0 | 0 | 0 |
| ΣFz = Fz,i + Fz,j + loads (kN) | 0 | 0 | 0 |
| ΣMy about i = My,i + My,j − L·Fz,j + loads (kNm) | 0 | 0 | 0 |

**BC under W: internal forces along the member**

| x (m) | N (kN) | Vz (kN) | My (kNm) | Tension face | uz (mm) |
|---|---|---|---|---|---|
| 0 | -0.5754 | 1.424 | -7.766 | −z (bottom) | 0.003082 |
| 6.000 | -0.5754 | 1.424 | 0.7768 | +z (top) | 0.2265 |
| 12.00 | -0.5754 | 1.424 | 9.320 | +z (top) | -0.003082 |

<a id="member-3"></a>

### 9.3 Member DC

DC: D → C, beam, material S355, section col.

**DC: geometry and stiffness**

| Quantity | Value |
|---|---|
| Flexible i-end (X, Z) | (12.00, 0) m |
| Flexible j-end (X, Z) | (12.00, 5.000) m |
| L | 5.000 m |
| Local x (X, Z) | (0, 1.000) |
| Local z (X, Z) | (-1.000, 0) |
| Local y | +Y |
| EA | 2310000 kN |
| EIy | 30030 kNm² |
| EA/L | 462.0 kN/mm |
| 2EIy/L | 12.01 kNm/mrad |
| Releases | i: —; j: — |

#### DC under G

**DC under G: end displacements**

| End | Node | uX (mm) | uZ (mm) | rY (mrad) | Offset (X, Z) (m) | DX (mm) | DZ (mm) | u (mm) | w (mm) | θy (mrad) |
|---|---|---|---|---|---|---|---|---|---|---|
| i | D | 0 | 0 | 0 | (0, 0) | 0 | 0 | 0 | 0 | 0 |
| j | C | -0.05612 | -0.09100 | -2.339 | (0, 0) | -0.05612 | -0.09100 | -0.09100 | 0.05612 | -2.339 |

**DC under G: deformations**

| Quantity | Value |
|---|---|
| e = u_j − u_i (mm) | -0.09100 |
| ψ = (w_j − w_i)/L (mrad) | 0.01122 |
| θi (mrad) | 0 |
| θj (mrad) | -2.339 |

**DC under G: fixed-end forces**

| # | Member load (local axes) | Fx,i (kN) | Fz,i (kN) | My,i (kNm) | Fx,j (kN) | Fz,j (kN) | My,j (kNm) |
|---|---|---|---|---|---|---|---|
| 1 | distributed qx = -0.8468 kN/m from x = 0 to 5.000 m | 2.117 | 0 | 0 | 2.117 | 0 | 0 |
| Σ |  | 2.117 | 0 | 0 | 2.117 | 0 | 0 |

**DC under G: end forces**

| End force | Unit | From deformation | Fixed-end | Total | Internal force | Value |
|---|---|---|---|---|---|---|
| Fx,i | kN | 42.04 | 2.117 | 44.16 | N(0) = −Fx,i | -44.16 |
| Fz,i | kN | 16.70 | 0 | 16.70 | Vz(0) = −Fz,i | -16.70 |
| My,i | kNm | -27.69 | 0 | -27.69 | My(0) = −My,i | 27.69 (−X side) |
| Fx,j | kN | -42.04 | 2.117 | -39.93 | N(L) = +Fx,j | -39.93 |
| Fz,j | kN | -16.70 | 0 | -16.70 | Vz(L) = +Fz,j | -16.70 |
| My,j | kNm | -55.79 | 0 | -55.79 | My(L) = +My,j | -55.79 (+X side) |

**DC under G: free body**

| Equation | End forces | Member loads | Sum |
|---|---|---|---|
| ΣFx = Fx,i + Fx,j + loads (kN) | 4.234 | -4.234 | 0 |
| ΣFz = Fz,i + Fz,j + loads (kN) | 0 | 0 | 0 |
| ΣMy about i = My,i + My,j − L·Fz,j + loads (kNm) | 0 | 0 | 0 |

**DC under G: internal forces along the member**

| x (m) | N (kN) | Vz (kN) | My (kNm) | Tension face | uz (mm) |
|---|---|---|---|---|---|
| 0 | -44.16 | -16.70 | 27.69 | +z (−X side) | 0 |
| 2.500 | -42.04 | -16.70 | -14.05 | −z (+X side) | -1.434 |
| 5.000 | -39.93 | -16.70 | -55.79 | −z (+X side) | 0.05612 |

#### DC under Q

**DC under Q: end displacements**

| End | Node | uX (mm) | uZ (mm) | rY (mrad) | Offset (X, Z) (m) | DX (mm) | DZ (mm) | u (mm) | w (mm) | θy (mrad) |
|---|---|---|---|---|---|---|---|---|---|---|
| i | D | 0 | 0 | 0 | (0, 0) | 0 | 0 | 0 | 0 | 0 |
| j | C | -0.02530 | -0.03896 | -1.054 | (0, 0) | -0.02530 | -0.03896 | -0.03896 | 0.02530 | -1.054 |

**DC under Q: deformations**

| Quantity | Value |
|---|---|
| e = u_j − u_i (mm) | -0.03896 |
| ψ = (w_j − w_i)/L (mrad) | 0.005060 |
| θi (mrad) | 0 |
| θj (mrad) | -1.054 |

No member loads on DC in Q: the fixed-end forces are zero.

**DC under Q: end forces**

| End force | Unit | From deformation | Fixed-end | Total | Internal force | Value |
|---|---|---|---|---|---|---|
| Fx,i | kN | 18.00 | 0 | 18.00 | N(0) = −Fx,i | -18.00 |
| Fz,i | kN | 7.527 | 0 | 7.527 | Vz(0) = −Fz,i | -7.527 |
| My,i | kNm | -12.48 | 0 | -12.48 | My(0) = −My,i | 12.48 (−X side) |
| Fx,j | kN | -18.00 | 0 | -18.00 | N(L) = +Fx,j | -18.00 |
| Fz,j | kN | -7.527 | 0 | -7.527 | Vz(L) = +Fz,j | -7.527 |
| My,j | kNm | -25.15 | 0 | -25.15 | My(L) = +My,j | -25.15 (+X side) |

**DC under Q: free body**

| Equation | End forces | Member loads | Sum |
|---|---|---|---|
| ΣFx = Fx,i + Fx,j + loads (kN) | 0 | 0 | 0 |
| ΣFz = Fz,i + Fz,j + loads (kN) | 0 | 0 | 0 |
| ΣMy about i = My,i + My,j − L·Fz,j + loads (kNm) | 0 | 0 | 0 |

**DC under Q: internal forces along the member**

| x (m) | N (kN) | Vz (kN) | My (kNm) | Tension face | uz (mm) |
|---|---|---|---|---|---|
| 0 | -18.00 | -7.527 | 12.48 | +z (−X side) | 0 |
| 2.500 | -18.00 | -7.527 | -6.333 | −z (+X side) | -0.6464 |
| 5.000 | -18.00 | -7.527 | -25.15 | −z (+X side) | 0.02530 |

#### DC under W

**DC under W: end displacements**

| End | Node | uX (mm) | uZ (mm) | rY (mrad) | Offset (X, Z) (m) | DX (mm) | DZ (mm) | u (mm) | w (mm) | θy (mrad) |
|---|---|---|---|---|---|---|---|---|---|---|
| i | D | 0 | 0 | 0 | (0, 0) | 0 | 0 | 0 | 0 | 0 |
| j | C | 2.469 | -0.003082 | 0.3527 | (0, 0) | 2.469 | -0.003082 | -0.003082 | -2.469 | 0.3527 |

**DC under W: deformations**

| Quantity | Value |
|---|---|
| e = u_j − u_i (mm) | -0.003082 |
| ψ = (w_j − w_i)/L (mrad) | -0.4938 |
| θi (mrad) | 0 |
| θj (mrad) | 0.3527 |

No member loads on DC in W: the fixed-end forces are zero.

**DC under W: end forces**

| End force | Unit | From deformation | Fixed-end | Total | Internal force | Value |
|---|---|---|---|---|---|---|
| Fx,i | kN | 1.424 | 0 | 1.424 | N(0) = −Fx,i | -1.424 |
| Fz,i | kN | 4.575 | 0 | 4.575 | Vz(0) = −Fz,i | -4.575 |
| My,i | kNm | -13.56 | 0 | -13.56 | My(0) = −My,i | 13.56 (−X side) |
| Fx,j | kN | -1.424 | 0 | -1.424 | N(L) = +Fx,j | -1.424 |
| Fz,j | kN | -4.575 | 0 | -4.575 | Vz(L) = +Fz,j | -4.575 |
| My,j | kNm | -9.320 | 0 | -9.320 | My(L) = +My,j | -9.320 (+X side) |

**DC under W: free body**

| Equation | End forces | Member loads | Sum |
|---|---|---|---|
| ΣFx = Fx,i + Fx,j + loads (kN) | 0 | 0 | 0 |
| ΣFz = Fz,i + Fz,j + loads (kN) | 0 | 0 | 0 |
| ΣMy about i = My,i + My,j − L·Fz,j + loads (kNm) | 0 | 0 | 0 |

**DC under W: internal forces along the member**

| x (m) | N (kN) | Vz (kN) | My (kNm) | Tension face | uz (mm) |
|---|---|---|---|---|---|
| 0 | -1.424 | -4.575 | 13.56 | +z (−X side) | 0 |
| 2.500 | -1.424 | -4.575 | 2.119 | +z (−X side) | -1.014 |
| 5.000 | -1.424 | -4.575 | -9.320 | −z (+X side) | -2.469 |

## 10. Steel member checks (EN 1993-1-1 + UK NA)

> Code values (γM, fy, buckling curves, C1, Annex B factors, the UK NA choices) are as quoted by SCI P363, P397, P399 and the lecture notes, **UNVERIFIED** against EN 1993-1-1 and its UK National Annex: no code text is held (SOURCES.md). Restraint positions, buckling lengths and in-plane mode are the engineer's inputs, listed per member.

**Notice:** Member AB: model section col differs from 254x254x89 (A -2.9%). The forces come from the model's stiffness; the resistances from the designation.

**Notice:** Member DC: model section col differs from 254x254x89 (A -2.9%). The forces come from the model's stiffness; the resistances from the designation.

| Member | Section | Grade | Class | Governing combination | Governing check | Utilisation | Status |
|---|---|---|---|---|---|---|---|
| AB | 254x254x89 | S355 | 1 | ULS-610b-09 | interaction (6.62), segment 2 | 0.278 | OK |
| DC | 254x254x89 | S355 | 1 | ULS-610b-09 | interaction (6.62), segment 2 | 0.278 | OK |
| BC | 457x191x67 | S355 | 1 | ULS-610b-09 | interaction (6.62), segment 2 | 0.327 | OK |

### Member AB: 254x254x89 UKC S355

- Inputs: flexible length 5 m; Lcr,y = 5 m; in-plane mode sway; torsional restraints at x = 0, 2.5, 5 m; C1 auto.
- Material: fy = 345 N/mm² (t = 17.3 mm), γM0 = 1, γM1 = 1; ε = 0.825.
- Governing combination ULS-610b-09: 0.925×1.35×G + 1.5×Q.
- Classification under NEd = 82.14 kN compression (bending and compression): flange c/t = 6.38 (Class 1), web c/t = 19.45 (Class 1): **Class 1**.

| Check | Resistance | Utilisation |
|---|---|---|
| Cross-section, N + V + My (6.2) | Mc,y,Rd = 422.2 kNm | 0.254 |
| Shear (6.2.6) | Vpl,Rd = 613.6 kN | 0.052 |
| Tension, gross yield (6.2.3) | Npl,Rd = 3909 kN | 0.000 |
| Major-axis buckling (6.3.1) | Nb,y,Rd = 3321 kN (λ̄y = 0.575) | 0.025 |

In-plane interaction factors: Cmy = 0.900, kyy = 0.908 (Annex B, Tables B.1, B.3).

| Seg | x (m) | C1 | C1 basis | Nb,z,Rd (kN) | Nb,T,Rd (kN) | Mcr (kNm) | λ̄LT | χLT | f | χLT,mod | Mb,Rd (kNm) | CmLT | kzy | N/Nb | M/Mb | (6.61) | (6.62) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 0–2.5 | 2.247 | P397 Table B.1, linear, psi = -0.507 | 3312 | 3396 | 5108 | 0.288 | 1.000 | 0.921 | 1.000 | 422.2 | 0.400 | 0.992 | 0.025 | 0.126 | 0.139 | 0.150 |
| 2 | 2.5–5 | 1.559 | P397 Table B.1, linear, psi = 0.252 | 3312 | 3396 | 3542 | 0.345 | 1.000 | 0.942 | 1.000 | 422.2 | 0.701 | 0.997 | 0.024 | 0.254 | 0.256 | 0.278 |

Utilisation by ULS combination:

| Combination | Cross-section | Shear | (6.61) | (6.62) | Max |
|---|---|---|---|---|---|
| ULS-610a-01 | 0.178 | 0.037 | 0.180 | 0.195 | 0.195 |
| ULS-610a-02 | 0.165 | 0.037 | 0.167 | 0.181 | 0.181 |
| ULS-610a-03 | 0.241 | 0.050 | 0.242 | 0.263 | 0.263 |
| ULS-610a-04 | 0.132 | 0.027 | 0.133 | 0.145 | 0.145 |
| ULS-610a-05 | 0.118 | 0.028 | 0.120 | 0.131 | 0.131 |
| ULS-610a-06 | 0.195 | 0.040 | 0.195 | 0.213 | 0.213 |
| ULS-610b-07 | 0.165 | 0.034 | 0.166 | 0.181 | 0.181 |
| ULS-610b-08 | 0.137 | 0.035 | 0.140 | 0.152 | 0.152 |
| ULS-610b-09 | 0.254 | 0.052 | 0.256 | 0.278 | 0.278 |
| ULS-610b-10 | 0.105 | 0.029 | 0.107 | 0.116 | 0.116 |
| ULS-610b-11 | 0.221 | 0.046 | 0.222 | 0.242 | 0.242 |

Not checked: minor-axis bending and torsion (plane frame: Mz,Ed = 0, TEd = 0); net section in tension at holes (6.2.3(2)b); web resistance to transverse forces (EN 1993-1-5 section 6); destabilising load height in Mcr (load assumed at or below the shear centre); restraint stiffness and strength (the restraints are assumed effective).

### Member DC: 254x254x89 UKC S355

- Inputs: flexible length 5 m; Lcr,y = 5 m; in-plane mode sway; torsional restraints at x = 0, 2.5, 5 m; C1 auto.
- Material: fy = 345 N/mm² (t = 17.3 mm), γM0 = 1, γM1 = 1; ε = 0.825.
- Governing combination ULS-610b-09: 0.925×1.35×G + 1.5×Q.
- Classification under NEd = 82.14 kN compression (bending and compression): flange c/t = 6.38 (Class 1), web c/t = 19.45 (Class 1): **Class 1**.

| Check | Resistance | Utilisation |
|---|---|---|
| Cross-section, N + V + My (6.2) | Mc,y,Rd = 422.2 kNm | 0.254 |
| Shear (6.2.6) | Vpl,Rd = 613.6 kN | 0.052 |
| Tension, gross yield (6.2.3) | Npl,Rd = 3909 kN | 0.000 |
| Major-axis buckling (6.3.1) | Nb,y,Rd = 3321 kN (λ̄y = 0.575) | 0.025 |

In-plane interaction factors: Cmy = 0.900, kyy = 0.908 (Annex B, Tables B.1, B.3).

| Seg | x (m) | C1 | C1 basis | Nb,z,Rd (kN) | Nb,T,Rd (kN) | Mcr (kNm) | λ̄LT | χLT | f | χLT,mod | Mb,Rd (kNm) | CmLT | kzy | N/Nb | M/Mb | (6.61) | (6.62) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 0–2.5 | 2.247 | P397 Table B.1, linear, psi = -0.507 | 3312 | 3396 | 5108 | 0.288 | 1.000 | 0.921 | 1.000 | 422.2 | 0.400 | 0.992 | 0.025 | 0.126 | 0.139 | 0.150 |
| 2 | 2.5–5 | 1.559 | P397 Table B.1, linear, psi = 0.252 | 3312 | 3396 | 3542 | 0.345 | 1.000 | 0.942 | 1.000 | 422.2 | 0.701 | 0.997 | 0.024 | 0.254 | 0.256 | 0.278 |

Utilisation by ULS combination:

| Combination | Cross-section | Shear | (6.61) | (6.62) | Max |
|---|---|---|---|---|---|
| ULS-610a-01 | 0.178 | 0.037 | 0.180 | 0.195 | 0.195 |
| ULS-610a-02 | 0.195 | 0.042 | 0.195 | 0.212 | 0.212 |
| ULS-610a-03 | 0.241 | 0.050 | 0.242 | 0.263 | 0.263 |
| ULS-610a-04 | 0.132 | 0.027 | 0.133 | 0.145 | 0.145 |
| ULS-610a-05 | 0.149 | 0.033 | 0.148 | 0.161 | 0.161 |
| ULS-610a-06 | 0.195 | 0.040 | 0.195 | 0.213 | 0.213 |
| ULS-610b-07 | 0.165 | 0.034 | 0.166 | 0.181 | 0.181 |
| ULS-610b-08 | 0.198 | 0.045 | 0.197 | 0.214 | 0.214 |
| ULS-610b-09 | 0.254 | 0.052 | 0.256 | 0.278 | 0.278 |
| ULS-610b-10 | 0.165 | 0.038 | 0.163 | 0.178 | 0.178 |
| ULS-610b-11 | 0.221 | 0.046 | 0.222 | 0.242 | 0.242 |

Not checked: minor-axis bending and torsion (plane frame: Mz,Ed = 0, TEd = 0); net section in tension at holes (6.2.3(2)b); web resistance to transverse forces (EN 1993-1-5 section 6); destabilising load height in Mcr (load assumed at or below the shear centre); restraint stiffness and strength (the restraints are assumed effective).

### Member BC: 457x191x67 UKB S355

- Inputs: flexible length 12 m; Lcr,y = 12 m; in-plane mode sway; torsional restraints at x = 0, 3, 6, 9, 12 m; C1 auto.
- Material: fy = 355 N/mm² (t = 12.7 mm), γM0 = 1, γM1 = 1; ε = 0.814.
- Governing combination ULS-610b-09: 0.925×1.35×G + 1.5×Q.
- Classification under NEd = 32.14 kN compression (bending and compression): flange c/t = 6.34 (Class 1), web c/t = 47.95 (Class 1): **Class 1**.

| Check | Resistance | Utilisation |
|---|---|---|
| Cross-section, N + V + My (6.2) | Mc,y,Rd = 522.2 kNm | 0.236 |
| Shear (6.2.6) | Vpl,Rd = 839.2 kN | 0.092 |
| Tension, gross yield (6.2.3) | Npl,Rd = 3036 kN | 0.000 |
| Major-axis buckling (6.3.1) | Nb,y,Rd = 2330 kN (λ̄y = 0.847) | 0.014 |

In-plane interaction factors: Cmy = 0.900, kyy = 0.908 (Annex B, Tables B.1, B.3).

| Seg | x (m) | C1 | C1 basis | Nb,z,Rd (kN) | Nb,T,Rd (kN) | Mcr (kNm) | λ̄LT | χLT | f | χLT,mod | Mb,Rd (kNm) | CmLT | kzy | N/Nb | M/Mb | (6.61) | (6.62) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 0–3 | 1.000 | uniform moment assumed (non-linear diagram, P397 App. B.2.2) | 1904 | 2284 | 802.2 | 0.807 | 0.759 | 1.000 | 0.759 | 396.6 | 0.400 | 0.989 | 0.017 | 0.271 | 0.260 | 0.285 |
| 2 | 3–6 | 1.000 | uniform moment assumed (non-linear diagram, P397 App. B.2.2) | 1904 | 2284 | 802.2 | 0.807 | 0.759 | 1.000 | 0.759 | 396.6 | 0.940 | 0.998 | 0.017 | 0.311 | 0.296 | 0.327 |
| 3 | 6–9 | 1.000 | uniform moment assumed (non-linear diagram, P397 App. B.2.2) | 1904 | 2284 | 802.2 | 0.807 | 0.759 | 1.000 | 0.759 | 396.6 | 0.940 | 0.998 | 0.017 | 0.311 | 0.296 | 0.327 |
| 4 | 9–12 | 1.000 | uniform moment assumed (non-linear diagram, P397 App. B.2.2) | 1904 | 2284 | 802.2 | 0.807 | 0.759 | 1.000 | 0.759 | 396.6 | 0.400 | 0.989 | 0.017 | 0.271 | 0.260 | 0.285 |

Utilisation by ULS combination:

| Combination | Cross-section | Shear | (6.61) | (6.62) | Max |
|---|---|---|---|---|---|
| ULS-610a-01 | 0.165 | 0.064 | 0.207 | 0.229 | 0.229 |
| ULS-610a-02 | 0.164 | 0.066 | 0.206 | 0.228 | 0.228 |
| ULS-610a-03 | 0.223 | 0.087 | 0.280 | 0.310 | 0.310 |
| ULS-610a-04 | 0.123 | 0.048 | 0.153 | 0.170 | 0.170 |
| ULS-610a-05 | 0.122 | 0.049 | 0.152 | 0.169 | 0.169 |
| ULS-610a-06 | 0.181 | 0.070 | 0.226 | 0.250 | 0.250 |
| ULS-610b-07 | 0.153 | 0.059 | 0.191 | 0.212 | 0.212 |
| ULS-610b-08 | 0.160 | 0.062 | 0.200 | 0.221 | 0.221 |
| ULS-610b-09 | 0.236 | 0.092 | 0.296 | 0.327 | 0.327 |
| ULS-610b-10 | 0.134 | 0.050 | 0.167 | 0.184 | 0.184 |
| ULS-610b-11 | 0.205 | 0.080 | 0.257 | 0.285 | 0.285 |

Not checked: minor-axis bending and torsion (plane frame: Mz,Ed = 0, TEd = 0); net section in tension at holes (6.2.3(2)b); web resistance to transverse forces (EN 1993-1-5 section 6); destabilising load height in Mcr (load assumed at or below the shear centre); restraint stiffness and strength (the restraints are assumed effective).

## 12. Drawings

> Engineer's sketches drawn by draw.py from the run file: **not for construction**. Bars are drawn where rc_ec2 placed them for the checks in section 11 (cover, link and bar size); bar shapes (BS 8666), laps, anchorage and curtailment are not drawn. Diagrams are read from frame_engine at each station; the tables of this report are the record.

| Drawing | Files |
|---|---|
| Frame geometry, supports and member ids | [frame-geometry.svg](steel-portal.drawings/frame-geometry.svg) · [frame-geometry.pdf](steel-portal.drawings/frame-geometry.pdf) · [frame-geometry.dxf](steel-portal.drawings/frame-geometry.dxf) |
| Load case G (PERMANENT) | [loads-G.svg](steel-portal.drawings/loads-G.svg) · [loads-G.pdf](steel-portal.drawings/loads-G.pdf) · [loads-G.dxf](steel-portal.drawings/loads-G.dxf) |
| Load case Q (IMPOSED_H_ROOF) | [loads-Q.svg](steel-portal.drawings/loads-Q.svg) · [loads-Q.pdf](steel-portal.drawings/loads-Q.pdf) · [loads-Q.dxf](steel-portal.drawings/loads-Q.dxf) |
| Load case W (WIND) | [loads-W.svg](steel-portal.drawings/loads-W.svg) · [loads-W.pdf](steel-portal.drawings/loads-W.pdf) · [loads-W.dxf](steel-portal.drawings/loads-W.dxf) |
| Axial force N (kN), ULS_STR | [N-ULS_STR.svg](steel-portal.drawings/N-ULS_STR.svg) · [N-ULS_STR.pdf](steel-portal.drawings/N-ULS_STR.pdf) · [N-ULS_STR.dxf](steel-portal.drawings/N-ULS_STR.dxf) |
| Shear force Vz (kN), ULS_STR | [Vz-ULS_STR.svg](steel-portal.drawings/Vz-ULS_STR.svg) · [Vz-ULS_STR.pdf](steel-portal.drawings/Vz-ULS_STR.pdf) · [Vz-ULS_STR.dxf](steel-portal.drawings/Vz-ULS_STR.dxf) |
| Bending moment My (kNm), ULS_STR | [My-ULS_STR.svg](steel-portal.drawings/My-ULS_STR.svg) · [My-ULS_STR.pdf](steel-portal.drawings/My-ULS_STR.pdf) · [My-ULS_STR.dxf](steel-portal.drawings/My-ULS_STR.dxf) |
| Local uz deflection envelope (mm), SLS_CHAR | [deflection-SLS_CHAR.svg](steel-portal.drawings/deflection-SLS_CHAR.svg) · [deflection-SLS_CHAR.pdf](steel-portal.drawings/deflection-SLS_CHAR.pdf) · [deflection-SLS_CHAR.dxf](steel-portal.drawings/deflection-SLS_CHAR.dxf) |
| all-sheets | [all-sheets.pdf](steel-portal.drawings/all-sheets.pdf) |
