# Algorithm Families Overview

LIRiAP ships four active algorithm families: Approximation, Skeleton, BCRS and Axis-Aligned. A fifth family, Contained, is superseded and survives only as a legacy pair in the plugin tree.

## What Each Install Exposes

- The `LIRiAP_pack` tree ships six algorithms: Approximation Standard, Approximation Fast, Skeleton, BCRS, BCRS Fast and Axis-Aligned LIR. Copying the pack into the QGIS processing scripts folder exposes all six.
- The QGIS plugin registers Approximation Standard, Approximation Fast, Skeleton, BCRS, BCRS Fast and Axis-Aligned LIR, plus the legacy Contained Standard and Contained Fast pair. The pack tree does not contain the Contained pair.

## Family Comparison

| Family | Primary Objective | Strict Containment | Boundary Expansion | Best For |
|--------|-------------------|--------------------|--------------------|----------|
| Approximation | Fast area-focused search | No (not certified) | No | Quick candidates, exploratory analysis |
| Skeleton | BCRS-free skeleton-guided solver | Yes (unless fallback enabled) | Yes (SDF) | Fast certified containment |
| BCRS | Full contained solve plus fit improvement | Yes (unless fallback enabled) | Yes (SDF) | Maximum accuracy via vertex-coordinate grid and SDF expansion |
| Axis-Aligned | Exact fixed-axis solve | Exact (vertex-coordinate) | Not applicable | Fixed-axis problems, exact result |

The Contained family is superseded. The Skeleton family covers the same use case. The Contained family is unmeasured in the benchmark record. The repository keeps the Contained pair for compatibility only. See [Contained](Contained) for the legacy note.

## Performance (Baseline, N_WORKERS=1)

The numbers in this section are records from the README benchmark run, not fresh measurements. Host: i5-12400F with 32 GB DDR4, numba installed. The datasets are `tests/real_world_data/realworld.geojson` (290 features) and `tests/real_world_data/realworld_5406.geojson` (5406 features).

| Algorithm | TOP_K | Time @290 (s) | Mean fill % | Source |
|-----------|-------|---------------|-------------|--------|
| Approx Fast | 1 | 6.98 | not measured | README record |
| BCRS Fast | 1 | 7.21 | about 53.5 (estimate) | README record |
| Skeleton | 1 | 8.41 | not recorded | README record |
| BCRS | 1 | 10.82 | about 54.0 (estimate) | README record |
| Axis-Aligned LIR | n/a | 11.81 | 35.87 | `tests/benchmark_fill_rate.py`, 290 features |
| BCRS Fast | 3 | 15.54 | 55.27 | fill run: `tests/benchmark_fill_rate.py` |
| Skeleton | 3 | 24.64 | not measured | README record |
| Skeleton | 5 | not recorded | 54.99 | fill run: `tests/benchmark_fill_rate.py` |
| BCRS | 3 | 26.33 | 55.74 | fill run: `tests/benchmark_fill_rate.py` |

The fill-rate script calls Skeleton with TOP_K=5, and BCRS and BCRS Fast with TOP_K=3. Rows marked "estimate" carry the about sign in the README tables and have no script in this tree. The full tables are on the [Performance](Performance) page.

## Algorithm Matrix

| Algorithm | Variant | Containment Semantics | Expansion | Complexity |
|-----------|---------|----------------------|-----------|------------|
| Approximation Standard | Approx | Not certified | No | O(n + (m+s180) g_coarse^2 + (p+1) g_fine^2) |
| Approximation Fast | Approx | Not certified | No | Same as Standard |
| Skeleton | Skeleton | SDF certification with a symmetric-shrink rescue | SDF-guided | O(n + (m+s90) g_coarse^2 + k (p g_coarse^2 + n log n + n)) |
| BCRS | BCRS | Certified or best-effort | SDF-guided | O(n + (m+s90) g_coarse^2 + k (p g_coarse^2 + t (g_fine^2 + n log n + nu + n) + n)) |
| BCRS Fast | BCRS | Certified or best-effort | SDF-guided | O(n + (m+s90) g_coarse^2 + k ((p+4) g_coarse^2 + t (n log n + nu + n) + n)) |
| Axis-Aligned LIR | Exact | Exact (vertex-coordinate) | Not applicable | O(n^2) |

The symbols are defined on the [Complexity](Complexity) page.

For Skeleton, a failed rescue returns no rectangle for that feature. The family has no best-effort fallback stage that always produces a rectangle.

## Execution Modes

All algorithms support several execution modes through parameters:

| Mode | N_WORKERS | USE_CHUNKING | Characteristics |
|------|-----------|--------------|-----------------|
| Serial | 1 | False | Single-threaded, no overhead |
| Parallel | greater than 1 | False | Per-feature parallel execution |
| Chunked | greater than 1 | True | Chunk-based parallel, better for cancelling |

## Speed and Accuracy Slider

The `TOP_K` parameter controls the number of candidate angles kept for refinement:

- `TOP_K=3` (default): explores several candidates for maximum fill rate.
- `TOP_K=1`: skips the candidate ranking and uses the single strongest candidate. The README records a 2 to 3 times speed gain for about 1 to 2 percent fill rate loss (estimates, not reproduced in this tree).

This makes BCRS Fast with `TOP_K=1` as fast as Approximation Fast in the README record while returning certified contained results.

## Selection Guide

```
Start: Do you need strict containment?
|-- No: use the Approximation family (fast candidates).
|
+-- Yes: do you need a fixed-axis rectangle?
    |-- Yes: use Axis-Aligned LIR (exact, fastest for this case).
    |
    +-- No: choose a seed generation method.
        |-- Medial-axis skeleton: use the Skeleton family.
        |   +-- BCRS-free, the fastest certified solver at TOP_K=1.
        |
        +-- Vertex-coordinate grid: use the BCRS family.
            |-- Need speed: use BCRS Fast (TOP_K=1 matches approximation speed).
            +-- Maximum accuracy: use BCRS (TOP_K=3).
```

## Axis-Aligned LIR

For fixed-orientation rectangles, use Axis-Aligned LIR:

- Exact solution at vertex-coordinate precision.
- O(n^2) complexity.
- Supports convex and concave polygons, with and without holes.
- Optional rotation through the `AXIS_ANGLE` parameter.
- Fastest algorithm for axis-aligned problems in the README record (11.81 s for 290 features).

See [Axis-Aligned](Axis-Aligned) for details.

---

**Navigation**

- [Home](Home) | [Installation](Installation)
- [Algorithms](Algorithms) | [Approximation](Approximation) | [Skeleton](Skeleton) | [BCRS](BCRS) | [Axis-Aligned](Axis-Aligned)
- [Complexity](Complexity) | [Foundations](Foundations) | [Performance](Performance)
- [Parameters](Parameters) | [Folder Layout](Folder-Layout) | [Usage](Usage)
