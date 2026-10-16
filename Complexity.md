# Computational Complexity Analysis

Formal time and space complexity analysis for the LIRiAP algorithms.

## Symbols

| Symbol | Meaning |
|--------|---------|
| n | Total polygon vertices (exterior plus holes) |
| g_coarse | Coarse grid size (GRID_COARSE) |
| g_fine | Fine grid size (GRID_FINE) |
| k | Candidate count kept for refinement (TOP_K) |
| m | Edge-guided initial angle candidates (at most 18 in Skeleton, at most 12 in BCRS, at most 10 in Approximation) |
| s90 | Fallback sweep size: ceil(90 / a), where a = ANGLE_STEP |
| s180 | Approximation fallback sweep size: ceil(180 / a) |
| p | Brent objective evaluations (maxiter=60 where explicitly set) |
| t | Stage 4-5 angle trials per candidate (at most 4 in BCRS, at most 2 in BCRS Fast) |
| nu | BCRS cell count: (\|X\| - 1) x (\|Y\| - 1), capped at 89401 cells (299 x 299) by the 300-coordinate limit |

## Primitive Solver Costs

**Uniform Grid Solver**  
$$T_{grid}(g) = O(g^2), M_{grid}(g) = O(g^2)$$

**BCRS Variable-Pitch Solver**  
$$T_{bcrs} = O(n \log n + \nu), M_{bcrs} = O(n + \nu)$$

> Implementation guard: when |X| > 300 or |Y| > 300, the worker skips BCRS and uses a uniform grid seed.

**SDF-Guided Expansion**  
$$T_{expand} = O(n)$$

**Certification and Best-Effort Shrink**  
$$T_{cert} = O(n), T_{shrink} = O(n)$$

**Axis-Aligned Solvers (Alt et al., Daniels et al.)**  
$$T_{axis} = O(n^2), M_{axis} = O(n^2)$$

## Per-Feature Complexity

**Generic Pipeline**  
$$T_{feature} = T_{angles} + T_{stage1} + T_{refine} + T_{cert/fallback}$$

**BCRS Family**  
$$T_{feature,BCRS} = T_{angles} + T_{stage1} + T_{refine} + T_{expand} + T_{cert/fallback}$$

## Algorithm Worst-Case Complexity

| Algorithm | Time (single feature) | Memory |
|-----------|----------------------|--------|
| Approximation Standard | O(n + (m+s180) g_coarse^2 + (p+1) g_fine^2) | O(max(g_coarse^2, g_fine^2)) |
| Approximation Fast | Same as Standard | Same |
| Skeleton | O(n + (m+s90) g_coarse^2 + k(p g_coarse^2 + n log n + n)) | O(max(g_coarse^2, g_fine^2)) |
| BCRS | O(n + (m+s90) g_coarse^2 + k(p g_coarse^2 + t(g_fine^2 + n log n + nu + n) + n)) | O(max(g_fine^2, nu)) |
| BCRS Fast | O(n + (m+s90) g_coarse^2 + k((p+4) g_coarse^2 + t(n log n + nu + n) + n)), t <= 2 | O(max(g_coarse^2, nu)) |
| Axis-Aligned LIR | O(n^2) | O(n^2) |

## Fast Variant Speedup

**Skeleton**

$$\Delta \approx p(g_{fine}^2 - g_{coarse}^2)$$

Per candidate saved.

**BCRS**

$$\Delta \approx (4-2)(n \log n + \nu) + 4g_{fine}^2 - 4g_{coarse}^2$$

## Default Parameters

| Family | g_coarse | g_fine | k | ANGLE_STEP |
|--------|----------|--------|---|------------|
| Approximation | 40 | 100 | not applicable | 5 |
| Skeleton | 40 | 120 | 5 | 5 |
| BCRS | 40 | 120 | 3 | 5 |

The skeleton entry lists the registered GRID_COARSE default (40, the grid solve per seed) and the registered GRID_FINE default (120, the fast-path fine grid), plus the README fill-run TOP_K value (5); the registered TOP_K default for Skeleton is 3.

Derived: s180=36, s90=18, 40^2=1600, 100^2=10000, 120^2=14400.

### Dominant Term Estimates

| Algorithm | Grid Units |
|-----------|------------|
| Approx Standard/Fast | (10+36)x1600 + (60+1)x10000 = 683,600 |
| Skeleton | (18+18)x1600 + 3x(40x1600 + 40x40 + n log n) = TBD |
| BCRS | (12+18)x1600 + 3x(60x1600 + 4x(14400 + 89401)) = 1,581,612 |
| BCRS Fast | (12+18)x1600 + 3x((60+4)x1600 + 2x89401) = 891,606 |
| Axis-Aligned LIR | O(n^2) |

## Verification

The wall times below come from the README benchmark run (N_WORKERS=1, numba installed, host i5-12400F with 32 GB DDR4). No script in this tree reproduces them, so the table is a historical record.

| Comparison | Expected | Measured | Result |
|------------|----------|----------|--------|
| Approx Fast vs Standard | about equal | 125.93 s vs 127.25 s | Consistent |
| Skeleton vs BCRS | TBD | TBD | TBD |

The model captures the intra-family speed relations well.

## Scaling Behavior

The README records scaling exponents near 1.0 (linear) between the 290-feature and 5406-feature datasets. BCRS and Axis-Aligned show negative speedup with multithreading (slower with 12 workers than with 1).

---

**Navigation**

- [Home](Home) | [Installation](Installation)
- [Algorithms](Algorithms) | [Approximation](Approximation) | [Skeleton](Skeleton) | [BCRS](BCRS) | [Axis-Aligned](Axis-Aligned)
- [Complexity](Complexity) | [Foundations](Foundations) | [Performance](Performance)
- [Parameters](Parameters) | [Folder Layout](Folder-Layout) | [Usage](Usage)
