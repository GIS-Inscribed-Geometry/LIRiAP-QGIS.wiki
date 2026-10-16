# Performance Benchmarks

The numbers on this page are records from the repository benchmark runs. They are not fresh measurements.

## Provenance

- Fill rates: `tests/benchmark_fill_rate.py` over `tests/real_world_data/realworld.geojson` (290 valid features).
- The script skips invalid and empty geometries before measuring.
- The script calls Axis-Aligned with AXIS_ANGLE=0, GRID_FINE=500, MAX_RATIO=0, ALWAYS_RETURN=True; Skeleton with TOP_K=5, MAX_RATIO=0; BCRS and BCRS Fast with TOP_K=3, MAX_RATIO=0.
- Host: i5-12400F with 32 GB DDR4, numba installed, N_WORKERS=1.
- The 5406-feature columns, the TOP_K=1 rows and the N_WORKERS=12 rows come from the README benchmark run. No script in this tree reproduces them. Treat those numbers as historical records and estimates.

Fill rate is rectangle area divided by polygon area, in percent. Higher is better.

## Fill Rate Comparison (290 features)

Measured by `tests/benchmark_fill_rate.py`. The parameter column states what the script passed to each worker.

| Algorithm | Script parameters | Mean % | Median % | Min % | Max % | Std % |
|-----------|-------------------|--------|----------|-------|-------|-------|
| Axis-Aligned LIR | AXIS_ANGLE=0, GRID_FINE=500, MAX_RATIO=0, ALWAYS_RETURN=True | 36.48 | 36.61 | 3.41 | 94.97 | 17.61 |
| Skeleton | TOP_K=5, MAX_RATIO=0 | 54.99 | 52.68 | 8.12 | 97.79 | 21.27 |
| BCRS Fast | TOP_K=3, MAX_RATIO=0 | 55.27 | 53.24 | 7.62 | 97.52 | 20.09 |
| BCRS | TOP_K=3, MAX_RATIO=0 | 55.74 | 53.81 | 7.68 | 97.52 | 20.16 |

All rows are the 16 October 2026 run. The Skeleton row moved when `GRID_FINE` was wired to the fast path. The Axis-Aligned row moved when the convex path started comparing the sampling sweep against the vertex grid and keeping the larger result, and again when the grid learned to accept a rectangle that is inscribed exactly. The BCRS Fast and BCRS rows reproduce the April 2026 values.

Historical estimates recorded in the README (marked with the about sign there, not reproduced here):

| Algorithm | Mean % |
|-----------|--------|
| Skeleton, TOP_K=1 | not recorded |
| BCRS Fast, TOP_K=1 | about 53.5 |
| BCRS, TOP_K=1 | about 54.0 |

## Speed and Accuracy Trade-off

README records, not reproduced by a script in this tree:

| Algorithm | TOP_K=3 time @290 (s) | TOP_K=1 time @290 (s) | Speedup | Fill loss |
|-----------|-----------------------|-----------------------|---------|-----------|
| BCRS | 26.33 | 10.82 | 2.4 times | about 1.5 percent |
| BCRS Fast | 15.54 | 7.21 | 2.2 times | about 1.5 percent |
| Skeleton | 24.64 | 8.41 | 2.9 times | about 1.5 percent |

## Baseline (N_WORKERS=1)

README benchmark run, default parameters, numba installed. The time columns for 5406 features exist only for the approximation family and Axis-Aligned.

| Algorithm | TOP_K | Time @290 (s) | Time @5406 (s) | Scale |
|-----------|-------|---------------|----------------|-------|
| Approx Standard | 1 | 7.13 | 127.25 | 17.85 times |
| Approx Fast | 1 | 6.98 | 125.93 | 18.04 times |
| Skeleton | 3 | 24.64 | not recorded | n/a |
| Skeleton | 1 | 8.41 | not recorded | n/a |
| BCRS | 3 | 26.33 | not recorded | n/a |
| BCRS | 1 | 10.82 | not recorded | n/a |
| BCRS Fast | 3 | 15.54 | not recorded | n/a |
| BCRS Fast | 1 | 7.21 | not recorded | n/a |
| Axis-Aligned LIR | n/a | 11.81 | 120.24 | 10.18 times |

## Parallel (N_WORKERS=12)

README benchmark run, 290 features.

| Algorithm | TOP_K | Time @290 (s) |
|-----------|-------|---------------|
| Approx Standard | 1 | 5.97 |
| Approx Fast | 1 | 5.90 |
| BCRS | 3 | 29.38 |
| BCRS | 1 | 12.10 |
| BCRS Fast | 3 | 19.25 |
| BCRS Fast | 1 | 8.73 |
| Skeleton | 3 | 33.02 |
| Skeleton | 1 | 10.97 |
| Axis-Aligned LIR | n/a | 14.83 |

BCRS, BCRS Fast and Skeleton run faster serially. Per-feature overhead exceeds the parallel gain for these families.

## Key Observations

- Best fill rate: BCRS with TOP_K=3 (55.74 percent mean) in the fill run.
- Best throughput: Approx Fast (6.98 s for 290 features) and BCRS Fast with TOP_K=1 (7.21 s) in the README record, in the same order of magnitude, with certified containment for BCRS Fast.
- Skeleton with TOP_K=1: 8.41 s in the README record. The fill for this setting is not recorded.
- The fill run shows a similar maximum fill, about 97.5 percent, across all four measured methods.
- The Contained family is superseded. The pack does not ship it.

See [Complexity](Complexity) for the formal analysis.

---

**Navigation**

- [Home](Home) | [Installation](Installation)
- [Algorithms](Algorithms) | [Approximation](Approximation) | [Skeleton](Skeleton) | [BCRS](BCRS) | [Axis-Aligned](Axis-Aligned)
- [Complexity](Complexity) | [Foundations](Foundations) | [Performance](Performance)
- [Parameters](Parameters) | [Folder Layout](Folder-Layout) | [Usage](Usage)
