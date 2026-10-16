# Contained Algorithms (Legacy)

The Contained family is superseded. The [Skeleton](Skeleton) family replaces it: both produce certified contained rectangles with SDF-guided expansion, and Skeleton is BCRS-free. The Contained family is unmeasured in the benchmark record.

The `LIRiAP_pack` tree no longer ships the Contained pair. The `LiRiAP_provider` tree still ships it, and the QGIS plugin registers Contained Standard and Contained Fast. The pair exists only as `contained_standard_algorithm.py` and `contained_fast_algorithm.py` under `LiRiAP_provider/algorithms/`.

## Legacy Pipeline

The provider worker modules describe this pipeline:

1. Edge-guided angle candidates with coarse-grid ranking (top-K).
2. Local angle polishing around each candidate (Brent optimisation).
3. Fine-grid solve at the polished and original angles.
4. Containment certification with a symmetric-shrink fallback. No expansion stage runs.

## Legacy Parameters

The pair registers these parameters:

- ALWAYS_RETURN
- ANGLE_STEP
- AUTO_INSTALL_NUMBA
- BUFFER_VALUE
- GRID_COARSE
- GRID_FINE
- MAX_RATIO
- N_WORKERS
- TOP_K
- USE_BUFFER
- USE_CHUNKING

Plus INPUT and OUTPUT. The output layer carries feat_id, area, angle_deg, ratio, cand_rank, s2_gain and best_effort.

The pair no longer receives maintenance. For current work, use [Skeleton](Skeleton) or [BCRS](BCRS).

---

**Navigation**

- [Home](Home) | [Installation](Installation)
- [Algorithms](Algorithms) | [Approximation](Approximation) | [Skeleton](Skeleton) | [BCRS](BCRS) | [Axis-Aligned](Axis-Aligned)
- [Complexity](Complexity) | [Foundations](Foundations) | [Performance](Performance)
- [Parameters](Parameters) | [Folder Layout](Folder-Layout) | [Usage](Usage)
