# RC portal demo

> **Combination factors are UNVERIFIED.** Pre-filled values; γG, γQ, ξ, ψ0 and ψ2 agree with Arya (2009) Tables 8.7-8.8 and HowTo ch. 1 Tables 3-6, which quote the UK National Annex; UNVERIFIED against BS EN 1990:2002+A1 and its UK National Annex themselves (DATA_MODEL §5). The partial factors γ, ξ and ψ used in §4 must be confirmed against BS EN 1990 and its UK National Annex before these results are used for design.

Linear elastic, first-order analysis of a plane frame in the global X–Z plane (DOFs uX, uZ, rY). Euler–Bernoulli members: no shear deformation, no warping. αcr from a linear eigenvalue analysis with 16 pieces per member. Signs and axes: CONVENTIONS.md (tension positive; My positive in tension on the +z face). Results in kN, kNm, mm, mrad; positions x in m from the member's flexible i-end. Input values are shown as entered.

## 1. Summary

- All 102 self-checks passed (worst normalised error < 1e-12, limit 1e-9; §8).
- 0 warnings, 1 notice (§2).
- Lowest αcr = 17.34 (ULS-610a-04) (§7).
- Combinations: 17 ULS_STR, 5 SLS_CHAR, 2 SLS_QP (§4).

## 2. Messages

| Level | Code | Refers to | Message |
|---|---|---|---|
| notice | COMBINATION_FACTORS_UNVERIFIED | — | Pre-filled values; γG, γQ, ξ, ψ0 and ψ2 agree with Arya (2009) Tables 8.7-8.8 and HowTo ch. 1 Tables 3-6, which quote the UK National Annex; UNVERIFIED against BS EN 1990:2002+A1 and its UK National Annex themselves (DATA_MODEL §5) |

## 3. Input

### 3.1 Materials

| Material | E | G | Density | α |
|---|---|---|---|---|
| C | 33 GPa | 13.75 GPa | 2500 kg/m3 | 10e-6 /K |

### 3.2 Sections

| Section | A | Iy | Iz | J | h_z | h_y | Source |
|---|---|---|---|---|---|---|---|
| col | 0.09 m2 | 0.000675 m4 | 0.000675 m4 | 0.00114 m4 | — | — | — |
| bm | 0.18 m2 | 0.0054 m4 | 0.00135 m4 | 0.0032 m4 | — | — | — |

### 3.3 Nodes

| Node | x | z |
|---|---|---|
| A | 0 m | 0 m |
| B | 0 m | 4 m |
| C | 7 m | 4 m |
| D | 7 m | 0 m |

### 3.4 Members

Releases include those implied by a truss member. The flexible length runs between the ends of the rigid offsets.

| Member | i | j | Kind | Material | Section | Releases at i | Releases at j | Offset at i | Offset at j | Flexible length (m) |
|---|---|---|---|---|---|---|---|---|---|---|
| C1 | A | B | beam | C | col | — | — | — | — | 4.000 |
| B1 | B | C | beam | C | bm | — | — | — | — | 7.000 |
| C2 | D | C | beam | C | col | — | — | — | — | 4.000 |

### 3.5 Supports

| Node | uX | uZ | rY |
|---|---|---|---|
| A | fixed | fixed | fixed |
| D | fixed | fixed | fixed |

### 3.6 Load cases

| Load case | Action | Exclusive group | Loads |
|---|---|---|---|
| G | PERMANENT | — | 3 |
| Q | IMPOSED_B | — | 1 |
| W | WIND | — | 1 |

#### Load case G

| # | Load | On | Values as entered |
|---|---|---|---|
| 1 | distributed | B1 | w_a = 30 kN/m; w_b = 30 kN/m; dir = gravity |
| 2 | nodal | B | FZ = -400 kN |
| 3 | nodal | C | FZ = -400 kN |

#### Load case Q

| # | Load | On | Values as entered |
|---|---|---|---|
| 1 | distributed | B1 | w_a = 15 kN/m; w_b = 15 kN/m; dir = gravity |

#### Load case W

| # | Load | On | Values as entered |
|---|---|---|---|
| 1 | nodal | B | FX = 20 kN |

### 3.7 Combination rules (UNVERIFIED)

ULS expression 6.10a/b; γG,sup = 1.35, γG,inf = 1, γQ = 1.5, ξ = 0.925. Permanent load cases form a single source. IMPOSED_H_ROOF is never combined with WIND (BS EN 1991-1-1 cl. 3.3.2(1), UNVERIFIED). Source: Pre-filled values; γG, γQ, ξ, ψ0 and ψ2 agree with Arya (2009) Tables 8.7-8.8 and HowTo ch. 1 Tables 3-6, which quote the UK National Annex; UNVERIFIED against BS EN 1990:2002+A1 and its UK National Annex themselves (DATA_MODEL §5).

| Action | ψ0 | ψ1 | ψ2 |
|---|---|---|---|
| IMPOSED_B | 0.7 | 0.5 | 0.3 |
| WIND | 0.5 | 0.2 | 0 |

## 4. Combinations

| Id | Limit state | Expression | Leading | Combination |
|---|---|---|---|---|
| ULS-610a-01 | ULS_STR | 6.10a | — | 1.35×G |
| ULS-610a-02 | ULS_STR | 6.10a | — | 1.35×G + 1.5×0.5×W |
| ULS-610a-03 | ULS_STR | 6.10a | — | 1.35×G + 1.5×0.7×Q |
| ULS-610a-04 | ULS_STR | 6.10a | — | 1.35×G + 1.5×0.7×Q + 1.5×0.5×W |
| ULS-610a-05 | ULS_STR | 6.10a | — | 1×G |
| ULS-610a-06 | ULS_STR | 6.10a | — | 1×G + 1.5×0.5×W |
| ULS-610a-07 | ULS_STR | 6.10a | — | 1×G + 1.5×0.7×Q |
| ULS-610a-08 | ULS_STR | 6.10a | — | 1×G + 1.5×0.7×Q + 1.5×0.5×W |
| ULS-610b-09 | ULS_STR | 6.10b | — | 0.925×1.35×G |
| ULS-610b-10 | ULS_STR | 6.10b | W | 0.925×1.35×G + 1.5×W |
| ULS-610b-11 | ULS_STR | 6.10b | Q | 0.925×1.35×G + 1.5×Q |
| ULS-610b-12 | ULS_STR | 6.10b | Q | 0.925×1.35×G + 1.5×Q + 1.5×0.5×W |
| ULS-610b-13 | ULS_STR | 6.10b | W | 0.925×1.35×G + 1.5×0.7×Q + 1.5×W |
| ULS-610b-14 | ULS_STR | 6.10b | W | 1×G + 1.5×W |
| ULS-610b-15 | ULS_STR | 6.10b | Q | 1×G + 1.5×Q |
| ULS-610b-16 | ULS_STR | 6.10b | Q | 1×G + 1.5×Q + 1.5×0.5×W |
| ULS-610b-17 | ULS_STR | 6.10b | W | 1×G + 1.5×0.7×Q + 1.5×W |
| SLS-C-614b-01 | SLS_CHAR | 6.14b | — | G |
| SLS-C-614b-02 | SLS_CHAR | 6.14b | W | G + W |
| SLS-C-614b-03 | SLS_CHAR | 6.14b | Q | G + Q |
| SLS-C-614b-04 | SLS_CHAR | 6.14b | Q | G + Q + 0.5×W |
| SLS-C-614b-05 | SLS_CHAR | 6.14b | W | G + 0.7×Q + W |
| SLS-QP-616b-01 | SLS_QP | 6.16b | — | G |
| SLS-QP-616b-02 | SLS_QP | 6.16b | — | G + 0.3×Q |

## 5. Results by load case

### Load case G

#### G: displacements

| Node | uX (mm) | uZ (mm) | rY (mrad) |
|---|---|---|---|
| A | 0 | 0 | 0 |
| B | 0.008222 | -0.6801 | 1.675 |
| C | -0.008222 | -0.6801 | -1.675 |
| D | 0 | 0 | 0 |

#### G: reactions

Support and spring reactions on the structure, global axes. Σ is the total of each force component; moments act about different points, so they are not summed.

| Node | FX (kN) | FZ (kN) | MY (kNm) |
|---|---|---|---|
| A | 13.95 | 505.0 | 18.58 |
| D | -13.95 | 505.0 | -18.58 |
| Σ | 0 | 1010 | — |

#### G: member end forces

Internal forces at the member ends (positive-face convention, CONVENTIONS §4): i at x = 0, j at x = L. Bending moments show their tension face. How each is obtained: §9 ("Working").

| Member | End | N (kN) | Vz (kN) | My (kNm) | Working |
|---|---|---|---|---|---|
| C1 | i | -505.0 | 13.95 | -18.58 (+X side) | [§9.1](#member-1) |
| C1 | j | -505.0 | 13.95 | 37.23 (−X side) | [§9.1](#member-1) |
| B1 | i | -13.95 | -105.0 | 37.23 (top) | [§9.2](#member-2) |
| B1 | j | -13.95 | 105.0 | 37.23 (top) | [§9.2](#member-2) |
| C2 | i | -505.0 | -13.95 | 18.58 (−X side) | [§9.3](#member-3) |
| C2 | j | -505.0 | -13.95 | -37.23 (+X side) | [§9.3](#member-3) |

#### G: member extremes

Exact maxima and minima along each member (from the roots of the derivative); x in m from the flexible i-end, smallest x on ties. Deflections are total displacements in local axes.

| Member | Component | Max | at x (m) | Min | at x (m) |
|---|---|---|---|---|---|
| C1 | N (kN) | -505.0 | 0 | -505.0 | 0 |
| C1 | Vz (kN) | 13.95 | 0 | 13.95 | 0 |
| C1 | My (kNm) | 37.23 (−X side) | 4.000 | -18.58 (+X side) | 0 |
| C1 | ux (mm) | 0 | 0 | -0.6801 | 4.000 |
| C1 | uz (mm) | 0.9863 | 2.663 | -0.008222 | 4.000 |
| B1 | N (kN) | -13.95 | 0 | -13.95 | 0 |
| B1 | Vz (kN) | 105.0 | 7.000 | -105.0 | 0 |
| B1 | My (kNm) | 37.23 (top) | 0 | -146.5 (bottom) | 3.500 |
| B1 | ux (mm) | 0.008222 | 0 | -0.008222 | 7.000 |
| B1 | uz (mm) | -0.6801 | 0 | -4.663 | 3.500 |
| C2 | N (kN) | -505.0 | 0 | -505.0 | 0 |
| C2 | Vz (kN) | -13.95 | 0 | -13.95 | 0 |
| C2 | My (kNm) | 18.58 (−X side) | 0 | -37.23 (+X side) | 4.000 |
| C2 | ux (mm) | 0 | 0 | -0.6801 | 4.000 |
| C2 | uz (mm) | 0.008222 | 4.000 | -0.9863 | 2.663 |

### Load case Q

#### Q: displacements

| Node | uX (mm) | uZ (mm) | rY (mrad) |
|---|---|---|---|
| A | 0 | 0 | 0 |
| B | 0.004111 | -0.07071 | 0.8373 |
| C | -0.004111 | -0.07071 | -0.8373 |
| D | 0 | 0 | 0 |

#### Q: reactions

Support and spring reactions on the structure, global axes. Σ is the total of each force component; moments act about different points, so they are not summed.

| Node | FX (kN) | FZ (kN) | MY (kNm) |
|---|---|---|---|
| A | 6.977 | 52.50 | 9.292 |
| D | -6.977 | 52.50 | -9.292 |
| Σ | 0 | 105.0 | — |

#### Q: member end forces

Internal forces at the member ends (positive-face convention, CONVENTIONS §4): i at x = 0, j at x = L. Bending moments show their tension face. How each is obtained: §9 ("Working").

| Member | End | N (kN) | Vz (kN) | My (kNm) | Working |
|---|---|---|---|---|---|
| C1 | i | -52.50 | 6.977 | -9.292 (+X side) | [§9.1](#member-1) |
| C1 | j | -52.50 | 6.977 | 18.62 (−X side) | [§9.1](#member-1) |
| B1 | i | -6.977 | -52.50 | 18.62 (top) | [§9.2](#member-2) |
| B1 | j | -6.977 | 52.50 | 18.62 (top) | [§9.2](#member-2) |
| C2 | i | -52.50 | -6.977 | 9.292 (−X side) | [§9.3](#member-3) |
| C2 | j | -52.50 | -6.977 | -18.62 (+X side) | [§9.3](#member-3) |

#### Q: member extremes

Exact maxima and minima along each member (from the roots of the derivative); x in m from the flexible i-end, smallest x on ties. Deflections are total displacements in local axes.

| Member | Component | Max | at x (m) | Min | at x (m) |
|---|---|---|---|---|---|
| C1 | N (kN) | -52.50 | 0 | -52.50 | 0 |
| C1 | Vz (kN) | 6.977 | 0 | 6.977 | 0 |
| C1 | My (kNm) | 18.62 (−X side) | 4.000 | -9.292 (+X side) | 0 |
| C1 | ux (mm) | 0 | 0 | -0.07071 | 4.000 |
| C1 | uz (mm) | 0.4932 | 2.663 | -0.004111 | 4.000 |
| B1 | N (kN) | -6.977 | 0 | -6.977 | 0 |
| B1 | Vz (kN) | 52.50 | 7.000 | -52.50 | 0 |
| B1 | My (kNm) | 18.62 (top) | 0 | -73.26 (bottom) | 3.500 |
| B1 | ux (mm) | 0.004111 | 0 | -0.004111 | 7.000 |
| B1 | uz (mm) | -0.07071 | 0 | -2.062 | 3.500 |
| C2 | N (kN) | -52.50 | 0 | -52.50 | 0 |
| C2 | Vz (kN) | -6.977 | 0 | -6.977 | 0 |
| C2 | My (kNm) | 9.292 (−X side) | 0 | -18.62 (+X side) | 4.000 |
| C2 | ux (mm) | 0 | 0 | -0.07071 | 4.000 |
| C2 | uz (mm) | 0.004111 | 4.000 | -0.4932 | 2.663 |

### Load case W

#### W: displacements

| Node | uX (mm) | uZ (mm) | rY (mrad) |
|---|---|---|---|
| A | 0 | 0 | 0 |
| B | 2.657 | 0.007421 | 0.1291 |
| C | 2.645 | -0.007421 | 0.1277 |
| D | 0 | 0 | 0 |

#### W: reactions

Support and spring reactions on the structure, global axes. Σ is the total of each force component; moments act about different points, so they are not summed.

| Node | FX (kN) | FZ (kN) | MY (kNm) |
|---|---|---|---|
| A | -10.02 | -5.510 | -20.76 |
| D | -9.981 | 5.510 | -20.67 |
| Σ | -20.00 | 0 | — |

#### W: member end forces

Internal forces at the member ends (positive-face convention, CONVENTIONS §4): i at x = 0, j at x = L. Bending moments show their tension face. How each is obtained: §9 ("Working").

| Member | End | N (kN) | Vz (kN) | My (kNm) | Working |
|---|---|---|---|---|---|
| C1 | i | 5.510 | -10.02 | 20.76 (−X side) | [§9.1](#member-1) |
| C1 | j | 5.510 | -10.02 | -19.32 (+X side) | [§9.1](#member-1) |
| B1 | i | -9.981 | 5.510 | -19.32 (bottom) | [§9.2](#member-2) |
| B1 | j | -9.981 | 5.510 | 19.25 (top) | [§9.2](#member-2) |
| C2 | i | -5.510 | -9.981 | 20.67 (−X side) | [§9.3](#member-3) |
| C2 | j | -5.510 | -9.981 | -19.25 (+X side) | [§9.3](#member-3) |

#### W: member extremes

Exact maxima and minima along each member (from the roots of the derivative); x in m from the flexible i-end, smallest x on ties. Deflections are total displacements in local axes.

| Member | Component | Max | at x (m) | Min | at x (m) |
|---|---|---|---|---|---|
| C1 | N (kN) | 5.510 | 0 | 5.510 | 0 |
| C1 | Vz (kN) | -10.02 | 0 | -10.02 | 0 |
| C1 | My (kNm) | 20.76 (−X side) | 0 | -19.32 (+X side) | 4.000 |
| C1 | ux (mm) | 0.007421 | 4.000 | 0 | 0 |
| C1 | uz (mm) | 0 | 0 | -2.657 | 4.000 |
| B1 | N (kN) | -9.981 | 0 | -9.981 | 0 |
| B1 | Vz (kN) | 5.510 | 0 | 5.510 | 0 |
| B1 | My (kNm) | 19.25 (top) | 7.000 | -19.32 (bottom) | 0 |
| B1 | ux (mm) | 2.657 | 0 | 2.645 | 7.000 |
| B1 | uz (mm) | 0.08000 | 5.493 | -0.08159 | 1.520 |
| C2 | N (kN) | -5.510 | 0 | -5.510 | 0 |
| C2 | Vz (kN) | -9.981 | 0 | -9.981 | 0 |
| C2 | My (kNm) | 20.67 (−X side) | 0 | -19.25 (+X side) | 4.000 |
| C2 | ux (mm) | 0 | 0 | -0.007421 | 4.000 |
| C2 | uz (mm) | 0 | 0 | -2.645 | 4.000 |

## 6. Envelopes

Over all combinations of each limit state: the largest maximum and the smallest minimum of each component along each member, where it occurs, and the combination that gives it. Where several combinations give the same value (within 1e-9), the first in §4 is named. Bending moments show their tension face.

### ULS_STR envelope of member extremes

Ultimate limit state STR/GEO, EN 1990 6.10 or 6.10a/b; 17 combinations.

| Member | Component | Max | at x (m) | Max by | Min | at x (m) | Min by |
|---|---|---|---|---|---|---|---|
| C1 | N (kN) | -496.7 | 0 | ULS-610b-14 | -736.9 | 0 | ULS-610a-03 |
| C1 | Vz (kN) | 27.89 | 0 | ULS-610b-11 | -1.074 | 0 | ULS-610b-14 |
| C1 | My (kNm) | 74.42 (−X side) | 4.000 | ULS-610b-11 | -37.14 (+X side) | 0 | ULS-610b-11 |
| B1 | N (kN) | -13.95 | 0 | ULS-610a-05 | -39.72 | 0 | ULS-610b-13 |
| B1 | Vz (kN) | 214.0 | 7.000 | ULS-610b-12 | -209.9 | 0 | ULS-610b-11 |
| B1 | My (kNm) | 94.92 (top) | 7.000 | ULS-610b-13 | -293.0 (bottom) | 3.431 | ULS-610b-12 |
| C2 | N (kN) | -505.0 | 0 | ULS-610a-05 | -741.0 | 0 | ULS-610a-04 |
| C2 | Vz (kN) | -13.95 | 0 | ULS-610a-05 | -39.72 | 0 | ULS-610b-13 |
| C2 | My (kNm) | 63.97 (−X side) | 0 | ULS-610b-13 | -94.92 (+X side) | 4.000 | ULS-610b-13 |

### ULS_STR envelope of support reactions

| Node | Component | Max | Max by | Min | Min by |
|---|---|---|---|---|---|
| A | FX (kN) | 27.89 | ULS-610b-11 | -1.074 | ULS-610b-14 |
| A | FZ (kN) | 736.9 | ULS-610a-03 | 496.7 | ULS-610b-14 |
| A | MY (kNm) | 37.14 | ULS-610b-11 | -12.55 | ULS-610b-14 |
| D | FX (kN) | -13.95 | ULS-610a-05 | -39.72 | ULS-610b-13 |
| D | FZ (kN) | 741.0 | ULS-610a-04 | 505.0 | ULS-610a-05 |
| D | MY (kNm) | -18.58 | ULS-610a-05 | -63.97 | ULS-610b-13 |

### SLS_CHAR envelope of member extremes

Serviceability, characteristic (6.14b); 5 combinations.

| Member | Component | Max | at x (m) | Max by | Min | at x (m) | Min by |
|---|---|---|---|---|---|---|---|
| C1 | N (kN) | -499.5 | 0 | SLS-C-614b-02 | -557.5 | 0 | SLS-C-614b-03 |
| C1 | Vz (kN) | 20.93 | 0 | SLS-C-614b-03 | 3.936 | 0 | SLS-C-614b-02 |
| C1 | My (kNm) | 55.85 (−X side) | 4.000 | SLS-C-614b-03 | -27.87 (+X side) | 0 | SLS-C-614b-03 |
| C1 | ux (mm) | 0 | 0 | SLS-C-614b-01 | -0.7508 | 4.000 | SLS-C-614b-03 |
| C1 | uz (mm) | 1.479 | 2.663 | SLS-C-614b-03 | -2.668 | 4.000 | SLS-C-614b-05 |
| B1 | N (kN) | -13.95 | 0 | SLS-C-614b-01 | -28.82 | 0 | SLS-C-614b-05 |
| B1 | Vz (kN) | 160.3 | 7.000 | SLS-C-614b-04 | -157.5 | 0 | SLS-C-614b-03 |
| B1 | My (kNm) | 69.52 (top) | 7.000 | SLS-C-614b-05 | -219.9 (bottom) | 3.439 | SLS-C-614b-04 |
| B1 | ux (mm) | 2.668 | 0 | SLS-C-614b-05 | -0.01233 | 7.000 | SLS-C-614b-03 |
| B1 | uz (mm) | -0.6727 | 0 | SLS-C-614b-02 | -6.727 | 3.475 | SLS-C-614b-04 |
| C2 | N (kN) | -505.0 | 0 | SLS-C-614b-01 | -560.3 | 0 | SLS-C-614b-04 |
| C2 | Vz (kN) | -13.95 | 0 | SLS-C-614b-01 | -28.82 | 0 | SLS-C-614b-05 |
| C2 | My (kNm) | 45.76 (−X side) | 0 | SLS-C-614b-05 | -69.52 (+X side) | 4.000 | SLS-C-614b-05 |
| C2 | ux (mm) | 0 | 0 | SLS-C-614b-01 | -0.7546 | 4.000 | SLS-C-614b-04 |
| C2 | uz (mm) | 0.01233 | 4.000 | SLS-C-614b-03 | -3.453 | 3.176 | SLS-C-614b-05 |

### SLS_CHAR envelope of support reactions

| Node | Component | Max | Max by | Min | Min by |
|---|---|---|---|---|---|
| A | FX (kN) | 20.93 | SLS-C-614b-03 | 3.936 | SLS-C-614b-02 |
| A | FZ (kN) | 557.5 | SLS-C-614b-03 | 499.5 | SLS-C-614b-02 |
| A | MY (kNm) | 27.87 | SLS-C-614b-03 | -2.173 | SLS-C-614b-02 |
| D | FX (kN) | -13.95 | SLS-C-614b-01 | -28.82 | SLS-C-614b-05 |
| D | FZ (kN) | 560.3 | SLS-C-614b-04 | 505.0 | SLS-C-614b-01 |
| D | MY (kNm) | -18.58 | SLS-C-614b-01 | -45.76 | SLS-C-614b-05 |

### SLS_QP envelope of member extremes

Serviceability, quasi-permanent (6.16b); 2 combinations.

| Member | Component | Max | at x (m) | Max by | Min | at x (m) | Min by |
|---|---|---|---|---|---|---|---|
| C1 | N (kN) | -505.0 | 0 | SLS-QP-616b-01 | -520.8 | 0 | SLS-QP-616b-02 |
| C1 | Vz (kN) | 16.05 | 0 | SLS-QP-616b-02 | 13.95 | 0 | SLS-QP-616b-01 |
| C1 | My (kNm) | 42.82 (−X side) | 4.000 | SLS-QP-616b-02 | -21.37 (+X side) | 0 | SLS-QP-616b-02 |
| C1 | ux (mm) | 0 | 0 | SLS-QP-616b-01 | -0.7013 | 4.000 | SLS-QP-616b-02 |
| C1 | uz (mm) | 1.134 | 2.663 | SLS-QP-616b-02 | -0.009456 | 4.000 | SLS-QP-616b-02 |
| B1 | N (kN) | -13.95 | 0 | SLS-QP-616b-01 | -16.05 | 0 | SLS-QP-616b-02 |
| B1 | Vz (kN) | 120.8 | 7.000 | SLS-QP-616b-02 | -120.7 | 0 | SLS-QP-616b-02 |
| B1 | My (kNm) | 42.82 (top) | 0 | SLS-QP-616b-02 | -168.5 (bottom) | 3.500 | SLS-QP-616b-02 |
| B1 | ux (mm) | 0.009456 | 0 | SLS-QP-616b-02 | -0.009456 | 7.000 | SLS-QP-616b-02 |
| B1 | uz (mm) | -0.6801 | 0 | SLS-QP-616b-01 | -5.282 | 3.500 | SLS-QP-616b-02 |
| C2 | N (kN) | -505.0 | 0 | SLS-QP-616b-01 | -520.8 | 0 | SLS-QP-616b-02 |
| C2 | Vz (kN) | -13.95 | 0 | SLS-QP-616b-01 | -16.05 | 0 | SLS-QP-616b-02 |
| C2 | My (kNm) | 21.37 (−X side) | 0 | SLS-QP-616b-02 | -42.82 (+X side) | 4.000 | SLS-QP-616b-02 |
| C2 | ux (mm) | 0 | 0 | SLS-QP-616b-01 | -0.7013 | 4.000 | SLS-QP-616b-02 |
| C2 | uz (mm) | 0.009456 | 4.000 | SLS-QP-616b-02 | -1.134 | 2.663 | SLS-QP-616b-02 |

### SLS_QP envelope of support reactions

| Node | Component | Max | Max by | Min | Min by |
|---|---|---|---|---|---|
| A | FX (kN) | 16.05 | SLS-QP-616b-02 | 13.95 | SLS-QP-616b-01 |
| A | FZ (kN) | 520.8 | SLS-QP-616b-02 | 505.0 | SLS-QP-616b-01 |
| A | MY (kNm) | 21.37 | SLS-QP-616b-02 | 18.58 | SLS-QP-616b-01 |
| D | FX (kN) | -13.95 | SLS-QP-616b-01 | -16.05 | SLS-QP-616b-02 |
| D | FZ (kN) | 520.8 | SLS-QP-616b-02 | 505.0 | SLS-QP-616b-01 |
| D | MY (kNm) | -18.58 | SLS-QP-616b-01 | -21.37 | SLS-QP-616b-02 |

## 7. Elastic critical load factor αcr

Lowest positive λ of (K + λ·K_G(N)) φ = 0, with each member cut into 16 pieces (DATA_MODEL §6). In-plane flexural modes only: the model has no warping DOF, so lateral–torsional and flexural–torsional buckling are not captured. The αcr < 10 criterion is from EN 1993-1-1 cl. 5.2.1 (secondary source; sub-clause (3) UNVERIFIED). "none" means no compression, so no positive critical load factor.

| Load case or combination | αcr | < 10 |
|---|---|---|
| ULS-610a-01 | 18.74 | no |
| ULS-610a-02 | 18.74 | no |
| ULS-610a-03 | 17.34 | no |
| ULS-610a-04 | 17.34 | no |
| ULS-610a-05 | 25.30 | no |
| ULS-610a-06 | 25.30 | no |
| ULS-610a-07 | 22.81 | no |
| ULS-610a-08 | 22.81 | no |
| ULS-610b-09 | 20.26 | no |
| ULS-610b-10 | 20.26 | no |
| ULS-610b-11 | 18.01 | no |
| ULS-610b-12 | 18.01 | no |
| ULS-610b-13 | 18.63 | no |
| ULS-610b-14 | 25.30 | no |
| ULS-610b-15 | 21.89 | no |
| ULS-610b-16 | 21.89 | no |
| ULS-610b-17 | 22.81 | no |

## 8. Self-checks

Normalised errors (DATA_MODEL §6). "Applied to" counts the load cases and combinations checked.

| Check | Applied to | Worst normalised error | Limit | Result |
|---|---|---|---|---|
| global equilibrium FX | 27 | < 1e-12 | 1e-9 | pass |
| global equilibrium FZ | 27 | < 1e-12 | 1e-9 | pass |
| global equilibrium MY | 27 | < 1e-12 | 1e-9 | pass |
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

### 9.1 Member C1

C1: A → B, beam, material C, section col.

**C1: geometry and stiffness**

| Quantity | Value |
|---|---|
| Flexible i-end (X, Z) | (0, 0) m |
| Flexible j-end (X, Z) | (0, 4.000) m |
| L | 4.000 m |
| Local x (X, Z) | (0, 1.000) |
| Local z (X, Z) | (-1.000, 0) |
| Local y | +Y |
| EA | 2970000 kN |
| EIy | 22280 kNm² |
| EA/L | 742.5 kN/mm |
| 2EIy/L | 11.14 kNm/mrad |
| Releases | i: —; j: — |

#### C1 under G

**C1 under G: end displacements**

| End | Node | uX (mm) | uZ (mm) | rY (mrad) | Offset (X, Z) (m) | DX (mm) | DZ (mm) | u (mm) | w (mm) | θy (mrad) |
|---|---|---|---|---|---|---|---|---|---|---|
| i | A | 0 | 0 | 0 | (0, 0) | 0 | 0 | 0 | 0 | 0 |
| j | B | 0.008222 | -0.6801 | 1.675 | (0, 0) | 0.008222 | -0.6801 | -0.6801 | -0.008222 | 1.675 |

**C1 under G: deformations**

| Quantity | Value |
|---|---|
| e = u_j − u_i (mm) | -0.6801 |
| ψ = (w_j − w_i)/L (mrad) | -0.002056 |
| θi (mrad) | 0 |
| θj (mrad) | 1.675 |

No member loads on C1 in G: the fixed-end forces are zero.

**C1 under G: end forces**

| End force | Unit | From deformation | Fixed-end | Total | Internal force | Value |
|---|---|---|---|---|---|---|
| Fx,i | kN | 505.0 | 0 | 505.0 | N(0) = −Fx,i | -505.0 |
| Fz,i | kN | -13.95 | 0 | -13.95 | Vz(0) = −Fz,i | 13.95 |
| My,i | kNm | 18.58 | 0 | 18.58 | My(0) = −My,i | -18.58 (+X side) |
| Fx,j | kN | -505.0 | 0 | -505.0 | N(L) = +Fx,j | -505.0 |
| Fz,j | kN | 13.95 | 0 | 13.95 | Vz(L) = +Fz,j | 13.95 |
| My,j | kNm | 37.23 | 0 | 37.23 | My(L) = +My,j | 37.23 (−X side) |

**C1 under G: free body**

| Equation | End forces | Member loads | Sum |
|---|---|---|---|
| ΣFx = Fx,i + Fx,j + loads (kN) | 0 | 0 | 0 |
| ΣFz = Fz,i + Fz,j + loads (kN) | 0 | 0 | 0 |
| ΣMy about i = My,i + My,j − L·Fz,j + loads (kNm) | 0 | 0 | 0 |

**C1 under G: internal forces along the member**

| x (m) | N (kN) | Vz (kN) | My (kNm) | Tension face | uz (mm) |
|---|---|---|---|---|---|
| 0 | -505.0 | 13.95 | -18.58 | −z (+X side) | 0 |
| 2.000 | -505.0 | 13.95 | 9.326 | +z (−X side) | 0.8332 |
| 4.000 | -505.0 | 13.95 | 37.23 | +z (−X side) | -0.008222 |

#### C1 under Q

**C1 under Q: end displacements**

| End | Node | uX (mm) | uZ (mm) | rY (mrad) | Offset (X, Z) (m) | DX (mm) | DZ (mm) | u (mm) | w (mm) | θy (mrad) |
|---|---|---|---|---|---|---|---|---|---|---|
| i | A | 0 | 0 | 0 | (0, 0) | 0 | 0 | 0 | 0 | 0 |
| j | B | 0.004111 | -0.07071 | 0.8373 | (0, 0) | 0.004111 | -0.07071 | -0.07071 | -0.004111 | 0.8373 |

**C1 under Q: deformations**

| Quantity | Value |
|---|---|
| e = u_j − u_i (mm) | -0.07071 |
| ψ = (w_j − w_i)/L (mrad) | -0.001028 |
| θi (mrad) | 0 |
| θj (mrad) | 0.8373 |

No member loads on C1 in Q: the fixed-end forces are zero.

**C1 under Q: end forces**

| End force | Unit | From deformation | Fixed-end | Total | Internal force | Value |
|---|---|---|---|---|---|---|
| Fx,i | kN | 52.50 | 0 | 52.50 | N(0) = −Fx,i | -52.50 |
| Fz,i | kN | -6.977 | 0 | -6.977 | Vz(0) = −Fz,i | 6.977 |
| My,i | kNm | 9.292 | 0 | 9.292 | My(0) = −My,i | -9.292 (+X side) |
| Fx,j | kN | -52.50 | 0 | -52.50 | N(L) = +Fx,j | -52.50 |
| Fz,j | kN | 6.977 | 0 | 6.977 | Vz(L) = +Fz,j | 6.977 |
| My,j | kNm | 18.62 | 0 | 18.62 | My(L) = +My,j | 18.62 (−X side) |

**C1 under Q: free body**

| Equation | End forces | Member loads | Sum |
|---|---|---|---|
| ΣFx = Fx,i + Fx,j + loads (kN) | 0 | 0 | 0 |
| ΣFz = Fz,i + Fz,j + loads (kN) | 0 | 0 | 0 |
| ΣMy about i = My,i + My,j − L·Fz,j + loads (kNm) | 0 | 0 | 0 |

**C1 under Q: internal forces along the member**

| x (m) | N (kN) | Vz (kN) | My (kNm) | Tension face | uz (mm) |
|---|---|---|---|---|---|
| 0 | -52.50 | 6.977 | -9.292 | −z (+X side) | 0 |
| 2.000 | -52.50 | 6.977 | 4.663 | +z (−X side) | 0.4166 |
| 4.000 | -52.50 | 6.977 | 18.62 | +z (−X side) | -0.004111 |

#### C1 under W

**C1 under W: end displacements**

| End | Node | uX (mm) | uZ (mm) | rY (mrad) | Offset (X, Z) (m) | DX (mm) | DZ (mm) | u (mm) | w (mm) | θy (mrad) |
|---|---|---|---|---|---|---|---|---|---|---|
| i | A | 0 | 0 | 0 | (0, 0) | 0 | 0 | 0 | 0 | 0 |
| j | B | 2.657 | 0.007421 | 0.1291 | (0, 0) | 2.657 | 0.007421 | 0.007421 | -2.657 | 0.1291 |

**C1 under W: deformations**

| Quantity | Value |
|---|---|
| e = u_j − u_i (mm) | 0.007421 |
| ψ = (w_j − w_i)/L (mrad) | -0.6642 |
| θi (mrad) | 0 |
| θj (mrad) | 0.1291 |

No member loads on C1 in W: the fixed-end forces are zero.

**C1 under W: end forces**

| End force | Unit | From deformation | Fixed-end | Total | Internal force | Value |
|---|---|---|---|---|---|---|
| Fx,i | kN | -5.510 | 0 | -5.510 | N(0) = −Fx,i | 5.510 |
| Fz,i | kN | 10.02 | 0 | 10.02 | Vz(0) = −Fz,i | -10.02 |
| My,i | kNm | -20.76 | 0 | -20.76 | My(0) = −My,i | 20.76 (−X side) |
| Fx,j | kN | 5.510 | 0 | 5.510 | N(L) = +Fx,j | 5.510 |
| Fz,j | kN | -10.02 | 0 | -10.02 | Vz(L) = +Fz,j | -10.02 |
| My,j | kNm | -19.32 | 0 | -19.32 | My(L) = +My,j | -19.32 (+X side) |

**C1 under W: free body**

| Equation | End forces | Member loads | Sum |
|---|---|---|---|
| ΣFx = Fx,i + Fx,j + loads (kN) | 0 | 0 | 0 |
| ΣFz = Fz,i + Fz,j + loads (kN) | 0 | 0 | 0 |
| ΣMy about i = My,i + My,j − L·Fz,j + loads (kNm) | 0 | 0 | 0 |

**C1 under W: internal forces along the member**

| x (m) | N (kN) | Vz (kN) | My (kNm) | Tension face | uz (mm) |
|---|---|---|---|---|---|
| 0 | 5.510 | -10.02 | 20.76 | +z (−X side) | 0 |
| 2.000 | 5.510 | -10.02 | 0.7186 | +z (−X side) | -1.264 |
| 4.000 | 5.510 | -10.02 | -19.32 | −z (+X side) | -2.657 |

<a id="member-2"></a>

### 9.2 Member B1

B1: B → C, beam, material C, section bm.

**B1: geometry and stiffness**

| Quantity | Value |
|---|---|
| Flexible i-end (X, Z) | (0, 4.000) m |
| Flexible j-end (X, Z) | (7.000, 4.000) m |
| L | 7.000 m |
| Local x (X, Z) | (1.000, 0) |
| Local z (X, Z) | (0, 1.000) |
| Local y | +Y |
| EA | 5940000 kN |
| EIy | 178200 kNm² |
| EA/L | 848.6 kN/mm |
| 2EIy/L | 50.91 kNm/mrad |
| Releases | i: —; j: — |

#### B1 under G

**B1 under G: end displacements**

| End | Node | uX (mm) | uZ (mm) | rY (mrad) | Offset (X, Z) (m) | DX (mm) | DZ (mm) | u (mm) | w (mm) | θy (mrad) |
|---|---|---|---|---|---|---|---|---|---|---|
| i | B | 0.008222 | -0.6801 | 1.675 | (0, 0) | 0.008222 | -0.6801 | 0.008222 | -0.6801 | 1.675 |
| j | C | -0.008222 | -0.6801 | -1.675 | (0, 0) | -0.008222 | -0.6801 | -0.008222 | -0.6801 | -1.675 |

**B1 under G: deformations**

| Quantity | Value |
|---|---|
| e = u_j − u_i (mm) | -0.01644 |
| ψ = (w_j − w_i)/L (mrad) | 0 |
| θi (mrad) | 1.675 |
| θj (mrad) | -1.675 |

**B1 under G: fixed-end forces**

| # | Member load (local axes) | Fx,i (kN) | Fz,i (kN) | My,i (kNm) | Fx,j (kN) | Fz,j (kN) | My,j (kNm) |
|---|---|---|---|---|---|---|---|
| 1 | distributed qz = -30.00 kN/m from x = 0 to 7.000 m | 0 | 105.0 | -122.5 | 0 | 105.0 | 122.5 |
| Σ |  | 0 | 105.0 | -122.5 | 0 | 105.0 | 122.5 |

**B1 under G: end forces**

| End force | Unit | From deformation | Fixed-end | Total | Internal force | Value |
|---|---|---|---|---|---|---|
| Fx,i | kN | 13.95 | 0 | 13.95 | N(0) = −Fx,i | -13.95 |
| Fz,i | kN | 0 | 105.0 | 105.0 | Vz(0) = −Fz,i | -105.0 |
| My,i | kNm | 85.27 | -122.5 | -37.23 | My(0) = −My,i | 37.23 (top) |
| Fx,j | kN | -13.95 | 0 | -13.95 | N(L) = +Fx,j | -13.95 |
| Fz,j | kN | 0 | 105.0 | 105.0 | Vz(L) = +Fz,j | 105.0 |
| My,j | kNm | -85.27 | 122.5 | 37.23 | My(L) = +My,j | 37.23 (top) |

**B1 under G: free body**

| Equation | End forces | Member loads | Sum |
|---|---|---|---|
| ΣFx = Fx,i + Fx,j + loads (kN) | 0 | 0 | 0 |
| ΣFz = Fz,i + Fz,j + loads (kN) | 210.0 | -210.0 | 0 |
| ΣMy about i = My,i + My,j − L·Fz,j + loads (kNm) | -735.0 | 735.0 | 0 |

**B1 under G: internal forces along the member**

| x (m) | N (kN) | Vz (kN) | My (kNm) | Tension face | uz (mm) |
|---|---|---|---|---|---|
| 0 | -13.95 | -105.0 | 37.23 | +z (top) | -0.6801 |
| 3.500 | -13.95 | 0 | -146.5 | −z (bottom) | -4.663 |
| 7.000 | -13.95 | 105.0 | 37.23 | +z (top) | -0.6801 |

#### B1 under Q

**B1 under Q: end displacements**

| End | Node | uX (mm) | uZ (mm) | rY (mrad) | Offset (X, Z) (m) | DX (mm) | DZ (mm) | u (mm) | w (mm) | θy (mrad) |
|---|---|---|---|---|---|---|---|---|---|---|
| i | B | 0.004111 | -0.07071 | 0.8373 | (0, 0) | 0.004111 | -0.07071 | 0.004111 | -0.07071 | 0.8373 |
| j | C | -0.004111 | -0.07071 | -0.8373 | (0, 0) | -0.004111 | -0.07071 | -0.004111 | -0.07071 | -0.8373 |

**B1 under Q: deformations**

| Quantity | Value |
|---|---|
| e = u_j − u_i (mm) | -0.008222 |
| ψ = (w_j − w_i)/L (mrad) | 0 |
| θi (mrad) | 0.8373 |
| θj (mrad) | -0.8373 |

**B1 under Q: fixed-end forces**

| # | Member load (local axes) | Fx,i (kN) | Fz,i (kN) | My,i (kNm) | Fx,j (kN) | Fz,j (kN) | My,j (kNm) |
|---|---|---|---|---|---|---|---|
| 1 | distributed qz = -15.00 kN/m from x = 0 to 7.000 m | 0 | 52.50 | -61.25 | 0 | 52.50 | 61.25 |
| Σ |  | 0 | 52.50 | -61.25 | 0 | 52.50 | 61.25 |

**B1 under Q: end forces**

| End force | Unit | From deformation | Fixed-end | Total | Internal force | Value |
|---|---|---|---|---|---|---|
| Fx,i | kN | 6.977 | 0 | 6.977 | N(0) = −Fx,i | -6.977 |
| Fz,i | kN | 0 | 52.50 | 52.50 | Vz(0) = −Fz,i | -52.50 |
| My,i | kNm | 42.63 | -61.25 | -18.62 | My(0) = −My,i | 18.62 (top) |
| Fx,j | kN | -6.977 | 0 | -6.977 | N(L) = +Fx,j | -6.977 |
| Fz,j | kN | 0 | 52.50 | 52.50 | Vz(L) = +Fz,j | 52.50 |
| My,j | kNm | -42.63 | 61.25 | 18.62 | My(L) = +My,j | 18.62 (top) |

**B1 under Q: free body**

| Equation | End forces | Member loads | Sum |
|---|---|---|---|
| ΣFx = Fx,i + Fx,j + loads (kN) | 0 | 0 | 0 |
| ΣFz = Fz,i + Fz,j + loads (kN) | 105.0 | -105.0 | 0 |
| ΣMy about i = My,i + My,j − L·Fz,j + loads (kNm) | -367.5 | 367.5 | 0 |

**B1 under Q: internal forces along the member**

| x (m) | N (kN) | Vz (kN) | My (kNm) | Tension face | uz (mm) |
|---|---|---|---|---|---|
| 0 | -6.977 | -52.50 | 18.62 | +z (top) | -0.07071 |
| 3.500 | -6.977 | 0 | -73.26 | −z (bottom) | -2.062 |
| 7.000 | -6.977 | 52.50 | 18.62 | +z (top) | -0.07071 |

#### B1 under W

**B1 under W: end displacements**

| End | Node | uX (mm) | uZ (mm) | rY (mrad) | Offset (X, Z) (m) | DX (mm) | DZ (mm) | u (mm) | w (mm) | θy (mrad) |
|---|---|---|---|---|---|---|---|---|---|---|
| i | B | 2.657 | 0.007421 | 0.1291 | (0, 0) | 2.657 | 0.007421 | 2.657 | 0.007421 | 0.1291 |
| j | C | 2.645 | -0.007421 | 0.1277 | (0, 0) | 2.645 | -0.007421 | 2.645 | -0.007421 | 0.1277 |

**B1 under W: deformations**

| Quantity | Value |
|---|---|
| e = u_j − u_i (mm) | -0.01176 |
| ψ = (w_j − w_i)/L (mrad) | -0.002120 |
| θi (mrad) | 0.1291 |
| θj (mrad) | 0.1277 |

No member loads on B1 in W: the fixed-end forces are zero.

**B1 under W: end forces**

| End force | Unit | From deformation | Fixed-end | Total | Internal force | Value |
|---|---|---|---|---|---|---|
| Fx,i | kN | 9.981 | 0 | 9.981 | N(0) = −Fx,i | -9.981 |
| Fz,i | kN | -5.510 | 0 | -5.510 | Vz(0) = −Fz,i | 5.510 |
| My,i | kNm | 19.32 | 0 | 19.32 | My(0) = −My,i | -19.32 (bottom) |
| Fx,j | kN | -9.981 | 0 | -9.981 | N(L) = +Fx,j | -9.981 |
| Fz,j | kN | 5.510 | 0 | 5.510 | Vz(L) = +Fz,j | 5.510 |
| My,j | kNm | 19.25 | 0 | 19.25 | My(L) = +My,j | 19.25 (top) |

**B1 under W: free body**

| Equation | End forces | Member loads | Sum |
|---|---|---|---|
| ΣFx = Fx,i + Fx,j + loads (kN) | 0 | 0 | 0 |
| ΣFz = Fz,i + Fz,j + loads (kN) | 0 | 0 | 0 |
| ΣMy about i = My,i + My,j − L·Fz,j + loads (kNm) | 0 | 0 | 0 |

**B1 under W: internal forces along the member**

| x (m) | N (kN) | Vz (kN) | My (kNm) | Tension face | uz (mm) |
|---|---|---|---|---|---|
| 0 | -9.981 | 5.510 | -19.32 | −z (bottom) | 0.007421 |
| 3.500 | -9.981 | 5.510 | -0.03417 | −z (bottom) | -0.001175 |
| 7.000 | -9.981 | 5.510 | 19.25 | +z (top) | -0.007421 |

<a id="member-3"></a>

### 9.3 Member C2

C2: D → C, beam, material C, section col.

**C2: geometry and stiffness**

| Quantity | Value |
|---|---|
| Flexible i-end (X, Z) | (7.000, 0) m |
| Flexible j-end (X, Z) | (7.000, 4.000) m |
| L | 4.000 m |
| Local x (X, Z) | (0, 1.000) |
| Local z (X, Z) | (-1.000, 0) |
| Local y | +Y |
| EA | 2970000 kN |
| EIy | 22280 kNm² |
| EA/L | 742.5 kN/mm |
| 2EIy/L | 11.14 kNm/mrad |
| Releases | i: —; j: — |

#### C2 under G

**C2 under G: end displacements**

| End | Node | uX (mm) | uZ (mm) | rY (mrad) | Offset (X, Z) (m) | DX (mm) | DZ (mm) | u (mm) | w (mm) | θy (mrad) |
|---|---|---|---|---|---|---|---|---|---|---|
| i | D | 0 | 0 | 0 | (0, 0) | 0 | 0 | 0 | 0 | 0 |
| j | C | -0.008222 | -0.6801 | -1.675 | (0, 0) | -0.008222 | -0.6801 | -0.6801 | 0.008222 | -1.675 |

**C2 under G: deformations**

| Quantity | Value |
|---|---|
| e = u_j − u_i (mm) | -0.6801 |
| ψ = (w_j − w_i)/L (mrad) | 0.002056 |
| θi (mrad) | 0 |
| θj (mrad) | -1.675 |

No member loads on C2 in G: the fixed-end forces are zero.

**C2 under G: end forces**

| End force | Unit | From deformation | Fixed-end | Total | Internal force | Value |
|---|---|---|---|---|---|---|
| Fx,i | kN | 505.0 | 0 | 505.0 | N(0) = −Fx,i | -505.0 |
| Fz,i | kN | 13.95 | 0 | 13.95 | Vz(0) = −Fz,i | -13.95 |
| My,i | kNm | -18.58 | 0 | -18.58 | My(0) = −My,i | 18.58 (−X side) |
| Fx,j | kN | -505.0 | 0 | -505.0 | N(L) = +Fx,j | -505.0 |
| Fz,j | kN | -13.95 | 0 | -13.95 | Vz(L) = +Fz,j | -13.95 |
| My,j | kNm | -37.23 | 0 | -37.23 | My(L) = +My,j | -37.23 (+X side) |

**C2 under G: free body**

| Equation | End forces | Member loads | Sum |
|---|---|---|---|
| ΣFx = Fx,i + Fx,j + loads (kN) | 0 | 0 | 0 |
| ΣFz = Fz,i + Fz,j + loads (kN) | 0 | 0 | 0 |
| ΣMy about i = My,i + My,j − L·Fz,j + loads (kNm) | 0 | 0 | 0 |

**C2 under G: internal forces along the member**

| x (m) | N (kN) | Vz (kN) | My (kNm) | Tension face | uz (mm) |
|---|---|---|---|---|---|
| 0 | -505.0 | -13.95 | 18.58 | +z (−X side) | 0 |
| 2.000 | -505.0 | -13.95 | -9.326 | −z (+X side) | -0.8332 |
| 4.000 | -505.0 | -13.95 | -37.23 | −z (+X side) | 0.008222 |

#### C2 under Q

**C2 under Q: end displacements**

| End | Node | uX (mm) | uZ (mm) | rY (mrad) | Offset (X, Z) (m) | DX (mm) | DZ (mm) | u (mm) | w (mm) | θy (mrad) |
|---|---|---|---|---|---|---|---|---|---|---|
| i | D | 0 | 0 | 0 | (0, 0) | 0 | 0 | 0 | 0 | 0 |
| j | C | -0.004111 | -0.07071 | -0.8373 | (0, 0) | -0.004111 | -0.07071 | -0.07071 | 0.004111 | -0.8373 |

**C2 under Q: deformations**

| Quantity | Value |
|---|---|
| e = u_j − u_i (mm) | -0.07071 |
| ψ = (w_j − w_i)/L (mrad) | 0.001028 |
| θi (mrad) | 0 |
| θj (mrad) | -0.8373 |

No member loads on C2 in Q: the fixed-end forces are zero.

**C2 under Q: end forces**

| End force | Unit | From deformation | Fixed-end | Total | Internal force | Value |
|---|---|---|---|---|---|---|
| Fx,i | kN | 52.50 | 0 | 52.50 | N(0) = −Fx,i | -52.50 |
| Fz,i | kN | 6.977 | 0 | 6.977 | Vz(0) = −Fz,i | -6.977 |
| My,i | kNm | -9.292 | 0 | -9.292 | My(0) = −My,i | 9.292 (−X side) |
| Fx,j | kN | -52.50 | 0 | -52.50 | N(L) = +Fx,j | -52.50 |
| Fz,j | kN | -6.977 | 0 | -6.977 | Vz(L) = +Fz,j | -6.977 |
| My,j | kNm | -18.62 | 0 | -18.62 | My(L) = +My,j | -18.62 (+X side) |

**C2 under Q: free body**

| Equation | End forces | Member loads | Sum |
|---|---|---|---|
| ΣFx = Fx,i + Fx,j + loads (kN) | 0 | 0 | 0 |
| ΣFz = Fz,i + Fz,j + loads (kN) | 0 | 0 | 0 |
| ΣMy about i = My,i + My,j − L·Fz,j + loads (kNm) | 0 | 0 | 0 |

**C2 under Q: internal forces along the member**

| x (m) | N (kN) | Vz (kN) | My (kNm) | Tension face | uz (mm) |
|---|---|---|---|---|---|
| 0 | -52.50 | -6.977 | 9.292 | +z (−X side) | 0 |
| 2.000 | -52.50 | -6.977 | -4.663 | −z (+X side) | -0.4166 |
| 4.000 | -52.50 | -6.977 | -18.62 | −z (+X side) | 0.004111 |

#### C2 under W

**C2 under W: end displacements**

| End | Node | uX (mm) | uZ (mm) | rY (mrad) | Offset (X, Z) (m) | DX (mm) | DZ (mm) | u (mm) | w (mm) | θy (mrad) |
|---|---|---|---|---|---|---|---|---|---|---|
| i | D | 0 | 0 | 0 | (0, 0) | 0 | 0 | 0 | 0 | 0 |
| j | C | 2.645 | -0.007421 | 0.1277 | (0, 0) | 2.645 | -0.007421 | -0.007421 | -2.645 | 0.1277 |

**C2 under W: deformations**

| Quantity | Value |
|---|---|
| e = u_j − u_i (mm) | -0.007421 |
| ψ = (w_j − w_i)/L (mrad) | -0.6613 |
| θi (mrad) | 0 |
| θj (mrad) | 0.1277 |

No member loads on C2 in W: the fixed-end forces are zero.

**C2 under W: end forces**

| End force | Unit | From deformation | Fixed-end | Total | Internal force | Value |
|---|---|---|---|---|---|---|
| Fx,i | kN | 5.510 | 0 | 5.510 | N(0) = −Fx,i | -5.510 |
| Fz,i | kN | 9.981 | 0 | 9.981 | Vz(0) = −Fz,i | -9.981 |
| My,i | kNm | -20.67 | 0 | -20.67 | My(0) = −My,i | 20.67 (−X side) |
| Fx,j | kN | -5.510 | 0 | -5.510 | N(L) = +Fx,j | -5.510 |
| Fz,j | kN | -9.981 | 0 | -9.981 | Vz(L) = +Fz,j | -9.981 |
| My,j | kNm | -19.25 | 0 | -19.25 | My(L) = +My,j | -19.25 (+X side) |

**C2 under W: free body**

| Equation | End forces | Member loads | Sum |
|---|---|---|---|
| ΣFx = Fx,i + Fx,j + loads (kN) | 0 | 0 | 0 |
| ΣFz = Fz,i + Fz,j + loads (kN) | 0 | 0 | 0 |
| ΣMy about i = My,i + My,j − L·Fz,j + loads (kNm) | 0 | 0 | 0 |

**C2 under W: internal forces along the member**

| x (m) | N (kN) | Vz (kN) | My (kNm) | Tension face | uz (mm) |
|---|---|---|---|---|---|
| 0 | -5.510 | -9.981 | 20.67 | +z (−X side) | 0 |
| 2.000 | -5.510 | -9.981 | 0.7112 | +z (−X side) | -1.259 |
| 4.000 | -5.510 | -9.981 | -19.25 | −z (+X side) | -2.645 |

## 11. Concrete member checks (EN 1992-1-1 + UK NA)

> Code values (γc, γs, αcc, K′ = 0.168, the shear, span/depth, crack-control and detailing rules, the column method) are as quoted by HowTo (The Concrete Centre), Arya (2009) and the lecture notes, **UNVERIFIED** against EN 1992-1-1 and its UK National Annex: no code text is held (SOURCES.md). Bars, cover, effective lengths, span type and braced/sway mode are the engineer's inputs, listed per member.

| Member | Type | b × h (mm) | Concrete | Governing combination | Governing check | Utilisation | Status |
|---|---|---|---|---|---|---|---|
| B1 | beam | 300 × 600 | C30/37 | ULS-610b-12 | bending | 0.888 | OK |
| C1 | column | 300 × 300 | C30/37 | ULS-610b-11 | N + M | 1.032 | FAIL |
| C2 | column | 300 × 300 | C30/37 | ULS-610b-13 | N + M | 1.179 | FAIL |

### Member B1: beam 300 × 600 mm, C30/37

- Inputs: top 3H20, bottom 3H25, links H10@200 (2 legs), cover 35 mm; flange beff = 1300 mm, hf = 175 mm; zones: 0–1.5 m top 4H25 links, 5.5–7 m top 4H25 links; span type end; fyk = 500 N/mm²; K′ = 0.168.
- Governing combination ULS-610b-12; utilisations below are for it.

| Check | x (m) | MEd (kNm) | VEd (kN) | Tension face | d (mm) | K | As,req (mm²) | As2,req (mm²) | As,prov (mm²) | VRd,c (kN) | Asw/s req / prov (mm²/m) | Utilisation |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Bending (6.1) | 3.431 | -293.0 | 0 | bottom | 542.5 | 0.0255 | 1308 | 0 | 1473 | 94.33 | 0 / 785.4 (cot θ = 2.5) | 0.888 |
| Shear (6.2) | 7 | 88.86 | 214.0 | top | 542.5 | 0.0335 | 396.6 | 0 | 1963 | 103.8 | 403.2 / 1257 (cot θ = 2.5) | 0.321 |

Span/depth (7.4.2) at x = 3.431 m: ρ = 0.00803, ρ′ = 0.00000, K = 1.3, basic 21.6 × F1 0.8 × F2 1 × F3 1.13 = limit 19.4; actual L/d = 12.9: utilisation 0.664.

Crack control (bottom, x = 3.431 m, wk = 0.3 mm): M_qp = 168.4 kNm, σs = 221.9 N/mm²; max spacing 222.6 mm or max bar 20.07 mm; provided bar 25 mm at 92.5 mm: utilisation 0.415.

Crack control (top, x = 7 m, wk = 0.3 mm): M_qp = 42.82 kNm, σs = 42.31 N/mm²; max spacing 300 mm or max bar 32 mm; provided bar 25 mm at 61.67 mm: utilisation 0.206.

Reinforcement limits:

| Rule | Expression | Limit (mm², mm) | Provided | Utilisation |
|---|---|---|---|---|
| As,min bottom (3H25) | max(0.26 fctm/fyk, 0.0013) bt d (9.2.1.1) | 245.1 | 1473 | 0.166 |
| As,max bottom (3H25) | 0.04 Ac (9.2.1.1(3)) | 7200 | 1473 | 0.205 |
| As,min top (4H25) | max(0.26 fctm/fyk, 0.0013) bt d (9.2.1.1) | 245.1 | 1963 | 0.125 |
| As,max top (4H25) | 0.04 Ac (9.2.1.1(3)) | 7200 | 1963 | 0.273 |
| links Asw/s,min (H10@125, 2 legs) | 0.08 sqrt(fck)/fyk bw (9.2.2) | 262.9 | 1257 | 0.209 |
| link spacing (H10@125, 2 legs) | s <= 0.75 d (9.2.2) | 406.9 | 125 | 0.307 |
| As,min top (3H20) | max(0.26 fctm/fyk, 0.0013) bt d (9.2.1.1) | 246.3 | 942.5 | 0.261 |
| As,max top (3H20) | 0.04 Ac (9.2.1.1(3)) | 7200 | 942.5 | 0.131 |
| links Asw/s,min (H10@200, 2 legs) | 0.08 sqrt(fck)/fyk bw (9.2.2) | 262.9 | 785.4 | 0.335 |
| link spacing (H10@200, 2 legs) | s <= 0.75 d (9.2.2) | 406.9 | 200 | 0.492 |

Utilisation by ULS combination:

| Combination | Bending | Shear | Span/depth | Cracking | Detailing | Max |
|---|---|---|---|---|---|---|
| ULS-610a-01 | 0.599 | 0.213 | 0.428 | 0.416 | 0.492 | 0.599 |
| ULS-610a-02 | 0.600 | 0.219 | 0.429 | 0.415 | 0.492 | 0.600 |
| ULS-610a-03 | 0.833 | 0.295 | 0.609 | 0.416 | 0.492 | 0.833 |
| ULS-610a-04 | 0.833 | 0.301 | 0.609 | 0.415 | 0.492 | 0.833 |
| ULS-610a-05 | 0.444 | 0.157 | 0.318 | 0.416 | 0.492 | 0.492 |
| ULS-610a-06 | 0.445 | 0.164 | 0.318 | 0.415 | 0.492 | 0.492 |
| ULS-610a-07 | 0.677 | 0.240 | 0.458 | 0.416 | 0.492 | 0.677 |
| ULS-610a-08 | 0.678 | 0.246 | 0.459 | 0.415 | 0.492 | 0.678 |
| ULS-610b-09 | 0.554 | 0.197 | 0.404 | 0.416 | 0.492 | 0.554 |
| ULS-610b-10 | 0.557 | 0.209 | 0.406 | 0.413 | 0.492 | 0.557 |
| ULS-610b-11 | 0.887 | 0.315 | 0.663 | 0.416 | 0.492 | 0.887 |
| ULS-610b-12 | 0.888 | 0.321 | 0.664 | 0.415 | 0.492 | 0.888 |
| ULS-610b-13 | 0.790 | 0.292 | 0.566 | 0.414 | 0.492 | 0.790 |
| ULS-610b-14 | 0.448 | 0.170 | 0.321 | 0.412 | 0.492 | 0.492 |
| ULS-610b-15 | 0.777 | 0.276 | 0.554 | 0.416 | 0.492 | 0.777 |
| ULS-610b-16 | 0.778 | 0.282 | 0.555 | 0.415 | 0.492 | 0.778 |
| ULS-610b-17 | 0.680 | 0.252 | 0.460 | 0.414 | 0.492 | 0.680 |

Not checked: axial force in beams (bending designed for M only); shear at d from the support face (the full shear at every station is used); longitudinal shear between web and flange; torsion; anchorage, laps and curtailment (detailing-concrete skill); minimum bar spacing and fire resistance; deflection by calculation (span/depth rule only).

### Member C1: column 300 × 300 mm (h in the frame plane), C30/37

- Inputs: 3H20 each face (As = 1885 mm², d2 = 53 mm), links H8@240, cover 35 mm; l0 = 5.6 m; sway; φef = —.
- Governing combination ULS-610b-11: NEd = 709.4 kN (compression +), end moments -37.14 and 74.42 kNm (i, j), rm = -0.499.
- Slenderness: λ = 64.7, λlim = 20 A B C/√n = 20 × 0.700 × 1.439 × 0.700/√0.464 = 20.7: slender.
- Nominal curvature: Kr = 0.944, Kφ = 1.148, 1/r = 0.02119 /m, e2 = 66.45 mm, M2 = 47.14 kNm.
- Design moment: ei = 14 mm, e0 = 20 mm, M02 = 84.35, M01 = -27.21, M0e = 39.73 kNm: MEd = 131.5 kNm (M02 + M2 (unbraced)).

| Check | Resistance | Utilisation |
|---|---|---|
| N + M (section analysis, 6.1) | MRd = 127.4 kNm at NEd; NRd,max = 2252 kN | 1.032 |
| Shear (6.2) | VEd = 27.89 kN; VRd,c = 94.66 kN | 0.276 |

Reinforcement limits:

| Rule | Expression | Limit (mm², mm) | Provided | Utilisation |
|---|---|---|---|---|
| As,min | max(0.10 NEd/fyd, 0.002 Ac) (9.5.2) | 180 | 1885 | 0.095 |
| As,max | 0.04 Ac outside laps (9.5.2(3)) | 3600 | 1885 | 0.524 |
| link spacing | min(20 phi, least dimension, 400 mm) (9.5.3) | 300 | 240 | 0.800 |
| link diameter | max(6 mm, phi/4) (9.5.3) | 6 | 8 | 0.750 |

Utilisation by ULS combination:

| Combination | NEd (kN) | MEd (kNm) | N + M | Shear | Max |
|---|---|---|---|---|---|
| ULS-610a-01 | 681.8 | 105.9 | 0.822 | 0.186 | 0.822 |
| ULS-610a-02 | 677.6 | 91.16 | 0.706 | 0.112 | 0.800 |
| ULS-610a-03 | 736.9 | 128.3 | 1.018 | 0.259 | 1.018 |
| ULS-610a-04 | 732.7 | 113.6 | 0.900 | 0.184 | 0.900 |
| ULS-610a-05 | 505.0 | 79.85 | 0.625 | 0.138 | 0.800 |
| ULS-610a-06 | 500.9 | 65.01 | 0.510 | 0.064 | 0.800 |
| ULS-610a-07 | 560.1 | 104.1 | 0.795 | 0.210 | 0.800 |
| ULS-610a-08 | 556.0 | 89.22 | 0.683 | 0.136 | 0.800 |
| ULS-610b-09 | 630.6 | 99.24 | 0.755 | 0.172 | 0.800 |
| ULS-610b-10 | 622.4 | 69.78 | 0.529 | 0.024 | 0.800 |
| ULS-610b-11 | 709.4 | 131.5 | 1.032 | 0.276 | 1.032 |
| ULS-610b-12 | 705.2 | 116.8 | 0.915 | 0.201 | 0.915 |
| ULS-610b-13 | 677.5 | 92.44 | 0.716 | 0.096 | 0.800 |
| ULS-610b-14 | 496.7 | 54.47 | 0.428 | 0.011 | 0.800 |
| ULS-610b-15 | 583.8 | 114.4 | 0.869 | 0.241 | 0.869 |
| ULS-610b-16 | 579.6 | 99.59 | 0.757 | 0.167 | 0.800 |
| ULS-610b-17 | 551.9 | 74.38 | 0.570 | 0.062 | 0.800 |

Not checked: bending about the minor axis, biaxial bending and out-of-plane slenderness (plane frame); the 0.6 reduction of link spacing near beams, slabs and laps; laps, anchorage and fire resistance; effective length (l0 is the engineer's input).

Notes: phi_ef not given: A = 0.7 and K_phi with phi_ef = 2.14 (the value that gives A = 0.7).

### Member C2: column 300 × 300 mm (h in the frame plane), C30/37

- Inputs: 3H20 each face (As = 1885 mm², d2 = 53 mm), links H8@240, cover 35 mm; l0 = 5.6 m; sway; φef = —.
- Governing combination ULS-610b-13: NEd = 694.0 kN (compression +), end moments 63.97 and -94.92 kNm (i, j), rm = -0.674.
- Slenderness: λ = 64.7, λlim = 20 A B C/√n = 20 × 0.700 × 1.439 × 0.700/√0.454 = 20.9: slender.
- Nominal curvature: Kr = 0.953, Kφ = 1.148, 1/r = 0.02139 /m, e2 = 67.07 mm, M2 = 46.55 kNm.
- Design moment: ei = 14 mm, e0 = 20 mm, M02 = 104.6, M01 = -54.26, M0e = 41.86 kNm: MEd = 151.2 kNm (M02 + M2 (unbraced)).

| Check | Resistance | Utilisation |
|---|---|---|
| N + M (section analysis, 6.1) | MRd = 128.2 kNm at NEd; NRd,max = 2252 kN | 1.179 |
| Shear (6.2) | VEd = 39.72 kN; VRd,c = 94.66 kN | 0.392 |

Reinforcement limits:

| Rule | Expression | Limit (mm², mm) | Provided | Utilisation |
|---|---|---|---|---|
| As,min | max(0.10 NEd/fyd, 0.002 Ac) (9.5.2) | 180 | 1885 | 0.095 |
| As,max | 0.04 Ac outside laps (9.5.2(3)) | 3600 | 1885 | 0.524 |
| link spacing | min(20 phi, least dimension, 400 mm) (9.5.3) | 300 | 240 | 0.800 |
| link diameter | max(6 mm, phi/4) (9.5.3) | 6 | 8 | 0.750 |

Utilisation by ULS combination:

| Combination | NEd (kN) | MEd (kNm) | N + M | Shear | Max |
|---|---|---|---|---|---|
| ULS-610a-01 | 681.8 | 105.9 | 0.822 | 0.186 | 0.822 |
| ULS-610a-02 | 685.9 | 120.5 | 0.937 | 0.260 | 0.937 |
| ULS-610a-03 | 736.9 | 128.3 | 1.018 | 0.259 | 1.018 |
| ULS-610a-04 | 741.0 | 142.9 | 1.137 | 0.332 | 1.137 |
| ULS-610a-05 | 505.0 | 79.85 | 0.625 | 0.138 | 0.800 |
| ULS-610a-06 | 509.1 | 94.64 | 0.739 | 0.212 | 0.800 |
| ULS-610a-07 | 560.1 | 104.1 | 0.795 | 0.210 | 0.800 |
| ULS-610a-08 | 564.3 | 118.8 | 0.907 | 0.284 | 0.907 |
| ULS-610b-09 | 630.6 | 99.24 | 0.755 | 0.172 | 0.800 |
| ULS-610b-10 | 638.9 | 128.6 | 0.981 | 0.320 | 0.981 |
| ULS-610b-11 | 709.4 | 131.5 | 1.032 | 0.276 | 1.032 |
| ULS-610b-12 | 713.5 | 146.1 | 1.149 | 0.350 | 1.149 |
| ULS-610b-13 | 694.0 | 151.2 | 1.179 | 0.392 | 1.179 |
| ULS-610b-14 | 513.3 | 109.4 | 0.853 | 0.286 | 0.853 |
| ULS-610b-15 | 583.8 | 114.4 | 0.869 | 0.241 | 0.869 |
| ULS-610b-16 | 587.9 | 129.2 | 0.980 | 0.315 | 0.980 |
| ULS-610b-17 | 568.4 | 133.6 | 1.019 | 0.358 | 1.019 |

Not checked: bending about the minor axis, biaxial bending and out-of-plane slenderness (plane frame); the 0.6 reduction of link spacing near beams, slabs and laps; laps, anchorage and fire resistance; effective length (l0 is the engineer's input).

Notes: phi_ef not given: A = 0.7 and K_phi with phi_ef = 2.14 (the value that gives A = 0.7).

## 12. Drawings

> Engineer's sketches drawn by draw.py from the run file: **not for construction**. Bars are drawn where rc_ec2 placed them for the checks in section 11 (cover, link and bar size); bar shapes (BS 8666), laps, anchorage and curtailment are not drawn. Diagrams are read from frame_engine at each station; the tables of this report are the record.

| Drawing | Files |
|---|---|
| Frame geometry, supports and member ids | [frame-geometry.svg](rc-frame.drawings/frame-geometry.svg) · [frame-geometry.pdf](rc-frame.drawings/frame-geometry.pdf) · [frame-geometry.dxf](rc-frame.drawings/frame-geometry.dxf) |
| Load case G (PERMANENT) | [loads-G.svg](rc-frame.drawings/loads-G.svg) · [loads-G.pdf](rc-frame.drawings/loads-G.pdf) · [loads-G.dxf](rc-frame.drawings/loads-G.dxf) |
| Load case Q (IMPOSED_B) | [loads-Q.svg](rc-frame.drawings/loads-Q.svg) · [loads-Q.pdf](rc-frame.drawings/loads-Q.pdf) · [loads-Q.dxf](rc-frame.drawings/loads-Q.dxf) |
| Load case W (WIND) | [loads-W.svg](rc-frame.drawings/loads-W.svg) · [loads-W.pdf](rc-frame.drawings/loads-W.pdf) · [loads-W.dxf](rc-frame.drawings/loads-W.dxf) |
| Axial force N (kN), ULS_STR | [N-ULS_STR.svg](rc-frame.drawings/N-ULS_STR.svg) · [N-ULS_STR.pdf](rc-frame.drawings/N-ULS_STR.pdf) · [N-ULS_STR.dxf](rc-frame.drawings/N-ULS_STR.dxf) |
| Shear force Vz (kN), ULS_STR | [Vz-ULS_STR.svg](rc-frame.drawings/Vz-ULS_STR.svg) · [Vz-ULS_STR.pdf](rc-frame.drawings/Vz-ULS_STR.pdf) · [Vz-ULS_STR.dxf](rc-frame.drawings/Vz-ULS_STR.dxf) |
| Bending moment My (kNm), ULS_STR | [My-ULS_STR.svg](rc-frame.drawings/My-ULS_STR.svg) · [My-ULS_STR.pdf](rc-frame.drawings/My-ULS_STR.pdf) · [My-ULS_STR.dxf](rc-frame.drawings/My-ULS_STR.dxf) |
| Local uz deflection envelope (mm), SLS_CHAR | [deflection-SLS_CHAR.svg](rc-frame.drawings/deflection-SLS_CHAR.svg) · [deflection-SLS_CHAR.pdf](rc-frame.drawings/deflection-SLS_CHAR.pdf) · [deflection-SLS_CHAR.dxf](rc-frame.drawings/deflection-SLS_CHAR.dxf) |
| B1 beam elevation, C30/37 | [B1-elevation.svg](rc-frame.drawings/B1-elevation.svg) · [B1-elevation.pdf](rc-frame.drawings/B1-elevation.pdf) · [B1-elevation.dxf](rc-frame.drawings/B1-elevation.dxf) |
| B1 beam sections, C30/37 | [B1-sections.svg](rc-frame.drawings/B1-sections.svg) · [B1-sections.pdf](rc-frame.drawings/B1-sections.pdf) · [B1-sections.dxf](rc-frame.drawings/B1-sections.dxf) |
| C1 column section, C30/37 | [C1-section.svg](rc-frame.drawings/C1-section.svg) · [C1-section.pdf](rc-frame.drawings/C1-section.pdf) · [C1-section.dxf](rc-frame.drawings/C1-section.dxf) |
| C2 column section, C30/37 | [C2-section.svg](rc-frame.drawings/C2-section.svg) · [C2-section.pdf](rc-frame.drawings/C2-section.pdf) · [C2-section.dxf](rc-frame.drawings/C2-section.dxf) |
| all-sheets | [all-sheets.pdf](rc-frame.drawings/all-sheets.pdf) |
