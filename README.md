# Single Dense Periodic Sections (Through 19 Sites or Squared Area 48) with Recurrence and Covering-Threshold Parallel Lines Satisfy the Torquato–Stillinger (2008) 4D Gaussian Conjecture at High Density

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v2` (2026-12-30)  
**Permanent record:** https://mathpreprints.org/WDRQW.CPVFH  
**Preprint (Zenodo, v2):** https://doi.org/10.5281/zenodo.25780894  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25775816

## Abstract

Torquato and Stillinger (2008) conjectured that the four-dimensional checkerboard lattice D4 minimizes the Gaussian core energy at every density (cf. Cohn and Kumar 2008; Cohn, Kumar, and Schürmann 2009). Building on our companion high-density Fourier-gap, one-ball rigidity, determinant, and lattice-fraction work, we prove global D4 congruence at the unit Fourier gap (translation-bounded counting measures X whose Fourier transform equals (1/2) delta_0 on the open unit ball) and high-density Gaussian optimality of D4 across three structural regimes requiring no ambient periodicity outside a single section. First, one affine three-plane suffices whenever it contains (a) one to three translated rank-three lattices of independent shapes, covolumes, and orientations of total density at least 1/2 (forcing D3), (b) a periodic list of 1 to 19 translates of one rank-three lattice of covolume at most 2n (forcing D3), or an arbitrary-n list of covolume at most 2n satisfying either our incomplete-block orthogonal phase-column condition (n = qr + s, 1 <= s < q, g = gcd(n, r) <= 3, distinct axial phases for g in {2, 3}) or the order-n two-torus subgroup squared area bound at most 9/2 (raised from 3/2 in Part 29, automatic through 19 only under the subgroup hypothesis), or (c) a reference section of density at least 1/2 - o(1) along expanding three-disks with two independent periods of squared area at most 48 + o(1) (and n^2 l^2 <= 12 for shortest reciprocal length l). On odd polygons of order 2m + 1 >= 13, three unit-valued functions with constant product and Fourier supports in intervals of at most m + 2 residues include a scalar character; the thirteen-site calculation uses the stronger pair identity independently. For (a), (b) with n <= 19, and (c), each criterion upgrades to one approximate three-disk with small omissions, gives the sharp uniform (12 + o(1)) delta bound on first and twenty-fourth squared neighbor deviations from 2 at gap 1 - delta, and yields high-density Gaussian optimality (periodic equality forcing congruence) under exponential patch recurrence or one patch with a periodic population bound. Second, on parallel lines in R^4 over a three-lattice, we prove exact-gap congruence up to the covering threshold—indexing density at most sqrt(2) (settling the (1, 1, sqrt(2)) orthogonal grid) or a reciprocal basis with Gram–Schmidt sum at most 4—with positive margin and small displacements for Gaussian optimality; in one dense three-plane, parallel lines force D4 up to indexing density sqrt(27/16) (arbitrary points) and D <= 3/sqrt(2) (equally spaced progressions of spacing 2D <= 3 sqrt(2), with patches for D <= 3/sqrt(2) + eta and positive spacing >= 2D - eta, plus a subgroup criterion through 19 sites). Third, in large nearly saturated three-dimensional cylinders with arbitrary transverse positions, we prove a strict deficit below OpenAI's (2026) sharp planar circle-packing certificate for ordered close projected pairs, forcing supremum spacing >= 3 sqrt(3)/4 + delta_2 on full parallel progressions and an explicit Gaussian energy penalty for recurring violations. Finite exclusions for 7 <= n <= 19 (Parts 3, 4, 22–25, 27–28, 30–32) are computer-assisted via exact rational arithmetic and deduction checks specified in full; all other new proofs (including Parts 24 I–II, 26, and 29) are purely analytic. The unrestricted high-density Gaussian comparison remains open.

## Contents

- `paper/d4_dense_sections_parallel_lines_v2.pdf`: the paper (v2, 310 pages).
- `paper/d4_dense_sections_parallel_lines_v2.tex`: its LaTeX source.
- `lean/`: placeholder folder (will hold the Lean proof of this paper when available).
- `SHA256SUMS`: checksums of the files.

Earlier versions remain available at their tags.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_d4_dense_sections_parallel_lines/blob/main/timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](https://github.com/david44hello/paper_d4_dense_sections_parallel_lines/blob/main/timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-30 04:15:08 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982258** (`2026-12-30 04:28:37 UTC`)
- **`v2`** — [`timestamps/v2/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_d4_dense_sections_parallel_lines/blob/main/timestamps/v2/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v2/SHA256SUMS.txt`](https://github.com/david44hello/paper_d4_dense_sections_parallel_lines/blob/main/timestamps/v2/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-30 09:15:08 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982286** (`2026-12-30 09:33:41 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
