# Paper C — Energy Cost of Boundary Imposition

**Energy Cost of Boundary Imposition: The Casimir Effect as Physical Realization of the Hollands–Ranallo Complexity**

E. F. Perez-Eugenio  
ORCID: [0009-0006-3228-4847](https://orcid.org/0009-0006-3228-4847)  
Independent Researcher, León, Guanajuato, Mexico  
April 2026

---

## What this paper does

Hollands and Ranallo (2023, arXiv:2302.10013) proved that the complexity of imposing a boundary condition in algebraic quantum field theory equals the logarithm of the Jones index of the associated subfactor inclusion. They declared explicitly:

> *"What is missing in theorem 4.1 is a property linking the complexity of a channel to notions of energy transfer/cost."*

This paper provides that property.

**Central identification:** The Casimir energy `E = C·ℰ(L)/L^D` is the energy realization of the Hollands–Ranallo complexity, with the scaling exponent `D` equal to the Jones index `[M:N]`.

**Verification:** 54 independently computed physical systems across 8 domains and 60 orders of magnitude in scale. In all cases `D ∈ {1,2,3,4}` — consistent with the Doplicher–Haag–Roberts theorem (statistical dimensions are integers in 3+1D) and the Jones lattice below the continuous spectrum threshold `[M:N] = 4`.

**What is not claimed:** A formal proof of `D = [M:N]` from first principles. The identification is motivated, consistent, and empirically verified — not derived.

---

## The Longo chain

| Step | Result | Source |
|------|--------|--------|
| 1 | `d_ρ ∈ ℕ` in 3+1D (DHR) | Doplicher-Haag-Roberts 1971/74 |
| 2 | `D ∈ {1,2,3,4}` (Jones lattice ≤ 4) | Jones 1983 |
| 3 | `log d_ρ ∝ ΔF/κ` | Longo 2001 |
| 4 | Imposing boundary = conditional expectation | Hollands-Ranallo 2023 |
| 5 | `c(ℰ_ρ) = log[M:N]` (HR Theorem 4.1) | Hollands-Ranallo 2023 |
| 6 | `D` integer, ≤ 4 (Seeley–Gilkey) | Gilkey 1995, Vassilevich 2003 |
| **7** | **`E_Cas = C·ℰ/L^D` (energy cost, 54 systems)** | **This work** |

---

## Files

| File | Description |
|------|-------------|
| `perez-eugenio_2026_hollands-ranallo-gap.pdf` | Paper (5 pages) |
| `perez-eugenio_2026_hollands-ranallo-gap.tex` | LaTeX source |
| `CITATION.cff` | Citation metadata |
| `.zenodo.json` | Zenodo deposit metadata |

---

## Falsifiable prediction

**P14:** No Casimir system in 3+1D Minkowski spacetime with a smooth, discrete boundary will exhibit `D > 4`. A counterexample would simultaneously falsify `D = [M:N]` and require a mechanism outside DHR superselection theory. Tested against 54 systems with 0 violations.

**Open window:** The Jones lattice permits `[M:N] = φ² ≈ 2.618` (Fibonacci anyons, `n=5`). No physical Casimir system with `D = φ²` has been found.

---

## Part of the Casimir Universal program

This paper is part of a series:

| Paper | DOI | Topic |
|-------|-----|-------|
| **Paper A** | [10.5281/zenodo.19376800](https://doi.org/10.5281/zenodo.19376800) | Inventory: 54 systems, scaling laws, six factors |
| **Paper B** | [10.5281/zenodo.19381170](https://doi.org/10.5281/zenodo.19381170) | Baryogenesis via asymmetric DCE |
| **Paper Methodology** | PRA submitted 2026 | Observable-dependent scaling exponents |
| **Paper C** | This work | Jones index = Casimir exponent |

Code and catalog: [erickperez79/casimir-universal](https://github.com/erickperez79/casimir-universal)  
INSPIRE author profile: [inspirehep.net/authors/3138440](https://inspirehep.net/authors/3138440)

---

## License

Creative Commons Attribution 4.0 International (CC BY 4.0)
