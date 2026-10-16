# Parameter Reference

This page lists the parameter ids exactly as the code spells them. The defaults come from the QGIS algorithm registration in `LIRiAP_pack/*_algorithm.py`.

## Common Parameters

| Parameter | Type | Description | Applies To |
|-----------|------|-------------|------------|
| INPUT | VectorLayer | Input polygon layer | All algorithms |
| OUTPUT | FeatureSink | Output rectangle layer | All algorithms |

## Approximation Family (Standard and Fast)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| ANGLE_STEP | Integer | 5 | Uniform sweep step in degrees (range 1 to 45) |
| GRID_STEPS_COARSE | Integer | 40 | Coarse search resolution (range 10 to 300) |
| GRID_STEPS_FINE | Integer | 100 | Fine refinement resolution (range 20 to 500) |
| MAX_RATIO | Double | 1.6 | Aspect ratio cap (0 = unlimited) |
| REFINE_BUFFER | Boolean | False | Apply a refinement buffer to the final rectangle |
| REFINE_BUFFER_VALUE | Double | -0.5 | Buffer distance in CRS units |
| USE_CHUNKING | Boolean | False | Chunk-based parallel execution |
| AUTO_INSTALL_NUMBA | Boolean | False | Attempt a Numba auto-install if missing |
| N_WORKERS | Integer | 1 | Worker count (0 = auto, 1 = serial, greater than 1 = parallel) |

## Skeleton Family

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| ALWAYS_RETURN | Boolean | True | Certification shrink gate: True keeps the shrink rescue, False returns no rectangle when the signed-distance certificate fails |
| ANGLE_STEP | Integer | 5 | Step in degrees for the fallback candidate fill only |
| GRID_COARSE | Integer | 40 | Per-seed grid solve resolution |
| GRID_FINE | Integer | 120 | Fine grid resolution for the fast-path solves |
| MAX_RATIO | Double | 1.6 | Aspect ratio cap (0 = unlimited) |
| TOP_K | Integer | 3 | Maximum number of seeds kept for refinement |
| USE_BUFFER | Boolean | False | Apply a buffer after certification |
| BUFFER_VALUE | Double | -0.5 | Buffer distance in map units (negative = inward) |
| USE_CHUNKING | Boolean | False | Chunk-based parallel execution |
| AUTO_INSTALL_NUMBA | Boolean | False | Attempt a Numba auto-install if missing |
| N_WORKERS | Integer | 1 | Worker count (0 = auto) |

The per-seed grid solve in the skeleton worker uses GRID_COARSE (40 by 40 at the default). The fast-path solvers use GRID_FINE (120 by 120 at the default).

## BCRS Family (BCRS and BCRS Fast)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| ALWAYS_RETURN | Boolean | True | Use the best-effort shrink fallback when certification fails |
| ANGLE_STEP | Integer | 5 | Uniform fallback sweep step in degrees |
| GRID_COARSE | Integer | 40 | Coarse grid for candidate ranking and the Brent objective |
| GRID_FINE | Integer | 120 | Fine grid for the refined solves |
| MAX_RATIO | Double | 1.6 | Aspect ratio cap (0 = unlimited) |
| TOP_K | Integer | 3 | Number of angle candidates kept for refinement |
| USE_BUFFER | Boolean | False | Apply a buffer after certification |
| BUFFER_VALUE | Double | -0.5 | Buffer distance in map units |
| USE_CHUNKING | Boolean | False | Chunk-based parallel execution |
| AUTO_INSTALL_NUMBA | Boolean | False | Attempt a Numba auto-install if missing |
| N_WORKERS | Integer | 1 | Worker count (0 = auto) |

BCRS Fast also pins BLAS thread usage at module import through environment variables. The module calls `os.environ.setdefault` for each name, so an existing value in the environment is kept.

| Environment variable | Value set by the BCRS Fast module |
|----------------------|------------------------------------|
| OMP_NUM_THREADS | 1 |
| OPENBLAS_NUM_THREADS | 1 |
| MKL_NUM_THREADS | 1 |
| NUMEXPR_NUM_THREADS | 1 |
| VECLIB_MAXIMUM_THREADS | 1 |
| BLIS_NUM_THREADS | 1 |
| MKL_DYNAMIC | FALSE |

These are environment variables, not processing parameters.

## Axis-Aligned Family

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| AXIS_ANGLE | Double | 0.0 | Rotation of the axis-aligned frame in degrees |
| GRID_FINE | Integer | 500 | Uniform fallback grid resolution, used when the vertex-coordinate grid exceeds the cap |
| MAX_RATIO | Double | 1.6 | Aspect ratio cap (0 = unlimited) |
| ALWAYS_RETURN | Boolean | True | Use the best-effort shrink fallback when certification fails |
| USE_BUFFER | Boolean | False | Apply a buffer after certification |
| BUFFER_VALUE | Double | -0.5 | Buffer distance in map units |
| N_WORKERS | Integer | 1 | Worker count (0 = auto) |
| USE_CHUNKING | Boolean | False | Chunk-based parallel execution |
| AUTO_INSTALL_NUMBA | Boolean | False | Attempt a Numba auto-install if missing |

## Legacy Contained Family (Plugin Tree Only)

The pack tree does not ship the Contained pair. The plugin tree still registers it. The pair registers these parameter ids:

- ALWAYS_RETURN, ANGLE_STEP, AUTO_INSTALL_NUMBA, BUFFER_VALUE, GRID_COARSE, GRID_FINE, MAX_RATIO, N_WORKERS, TOP_K, USE_BUFFER, USE_CHUNKING.

## Parameter Effects

### ANGLE_STEP

- The Approximation family uses it for the uniform sweep.
- The BCRS family uses it for the fallback sweep.
- The Skeleton family uses it only to fill the fallback candidate list.
- Smaller values give more angle candidates and slower runs.

### GRID_STEPS_COARSE and GRID_STEPS_FINE

- Approximation family only. Higher values give a finer search and slower runs.

### GRID_COARSE and GRID_FINE

- BCRS family: coarse ranking grid and fine solve grid.
- Skeleton family: GRID_COARSE sets the grid solve resolution for each seed; GRID_FINE sets the fine grid for the fast-path solves.
- Axis-Aligned family: GRID_FINE sets the uniform fallback grid resolution (default 500).

### TOP_K

- Skeleton, BCRS, BCRS Fast and the legacy Contained pair. Higher values refine more candidates.

### MAX_RATIO

- All families. 0 means no limit. A tight cap can reduce the maximum area.
- Axis-Aligned family: the cap is enforced on every return path, by shortening the long side about the rectangle centre.

### ALWAYS_RETURN

- BCRS, BCRS Fast, Axis-Aligned and the legacy pair: True returns a best-effort result when strict certification fails. The result carries best_effort = 1.
- Skeleton: True keeps the shrink rescue in certification; False returns no rectangle when the signed-distance certificate fails.

### USE_BUFFER and BUFFER_VALUE

- Skeleton, BCRS, BCRS Fast, Axis-Aligned and the legacy pair. The worker applies the buffer after certification. A negative value shrinks the rectangle.

### REFINE_BUFFER and REFINE_BUFFER_VALUE

- Approximation family only. The buffer applies to the final rectangle.

### N_WORKERS and USE_CHUNKING

- All families. 1 runs serially. Greater than 1 runs per-feature parallel. USE_CHUNKING switches to chunk-based parallel.

### AUTO_INSTALL_NUMBA

- All families. Attempts a safe Numba install when the module is missing.

### AXIS_ANGLE

- Axis-Aligned family only. Rotates the frame in which the rectangle is axis-aligned.

## Output Fields

### Approximation

| Field | Type | Description |
|-------|------|-------------|
| feat_id | int | Source feature ID |
| area | double | Rectangle area |
| angle_deg | double | Rotation angle in degrees |
| ratio | double | Aspect ratio |

### Skeleton, BCRS and BCRS Fast

| Field | Type | Description |
|-------|------|-------------|
| feat_id | int | Source feature ID |
| area | double | Rectangle area |
| angle_deg | double | Rotation angle in degrees |
| ratio | double | Aspect ratio |
| cand_rank | int | Rank of the selected candidate (0 = best) |
| s2_gain | double | Area gain from the angle refinement stage (BCRS and BCRS Fast); stays 0.0 in the Skeleton family |
| best_effort | int | 1 when the best-effort fallback produced the result (0 in the current skeleton build) |

### Axis-Aligned

| Field | Type | Description |
|-------|------|-------------|
| feat_id | int | Source feature ID |
| area | double | Rectangle area |
| axis_angle | double | Axis angle used |
| poly_type | string | Polygon type classification |
| ratio | double | Aspect ratio |
| best_effort | int | 1 when the result comes from the shrink fallback |

### Legacy Contained Pair

| Field | Type | Description |
|-------|------|-------------|
| feat_id | int | Source feature ID |
| area | double | Rectangle area |
| angle_deg | double | Rotation angle in degrees |
| ratio | double | Aspect ratio |
| cand_rank | int | Rank of the selected candidate |
| s2_gain | double | Angle polishing gain |
| best_effort | int | 1 when the shrink fallback produced the result |

The output field lists come from the feature sink definitions in the algorithm modules.

---

**Navigation**

- [Home](Home) | [Installation](Installation)
- [Algorithms](Algorithms) | [Approximation](Approximation) | [Skeleton](Skeleton) | [BCRS](BCRS) | [Axis-Aligned](Axis-Aligned)
- [Complexity](Complexity) | [Foundations](Foundations) | [Performance](Performance)
- [Parameters](Parameters) | [Folder Layout](Folder-Layout) | [Usage](Usage)
