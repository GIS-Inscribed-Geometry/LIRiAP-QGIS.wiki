# Approximation Algorithms

The Approximation family provides fast area-focused search. It does not run a containment certification stage.

## Variants

| Variant | Description | Containment |
|---------|-------------|-------------|
| Standard | Full geometric search | Not certified |
| Fast | Slice-based execution | Not certified |

Both variants share the same semantics. Approximation Fast processes features in slices for higher throughput.

## Algorithm Flow

```mermaid
flowchart TD
    A[Prepare geometry] --> B[Edge-angle candidates]
    B --> C[Upper-bound pruning]
    C --> D[Coarse grid solve]
    D --> E{Candidates weak or too few?}
    E -- Yes --> F[Uniform sweep by ANGLE_STEP]
    E -- No --> G[Angle refinement]
    F --> G
    G --> H[Fine-grid recompute]
    H --> I[Rotate back and apply the refinement buffer]
    I --> J[Output area, angle, ratio]
```

## Stages

The stages below follow `LIRiAP_pack/approximation_standard_worker.py`.

### 1. Geometry preparation

- Read the polygon geometry.
- For multipolygons, use the largest component.

### 2. Edge-angle candidates

- Build a length-weighted histogram of edge orientations, measured modulo 90 degrees.
- Keep the strongest peaks as likely optimal orientations.

### 3. Upper-bound pruning

- Compute a cheap area upper bound per angle.
- Skip every angle whose bound cannot beat the current best.

### 4. Coarse grid solve

- Rotate the polygon to the candidate angle.
- Solve the largest rectangle in histogram problem on a `GRID_STEPS_COARSE` grid.

### 5. Uniform sweep (conditional)

- Runs when no candidate survived, or when at most four candidates exist.
- Sweeps 0 to 180 degrees in `ANGLE_STEP` steps and reduces each angle modulo 90.

### 6. Angle refinement

- Run a bounded scalar search (Brent method) around the best angle.
- The search window follows the median gap between the candidate angles.

### 7. Fine-grid recompute

- Rebuild the rectangle on a `GRID_STEPS_FINE` grid at the refined angle.
- Rotate the rectangle back to the map orientation.

### 8. Output

- When `REFINE_BUFFER` is enabled, apply `REFINE_BUFFER_VALUE` as a buffer to the final rectangle. A negative value shrinks the rectangle.
- Write area, angle and ratio.

## Semantics

The Approximation family is not a strict containment solver. No certification stage runs, so on a coarse grid the rectangle can cross the polygon boundary. Use the family for:

- Quick candidate finding.
- Exploratory analysis.
- Initial screening before Skeleton or BCRS.

## Parameters

| Parameter | Default | Effect on Result |
|-----------|---------|------------------|
| `ANGLE_STEP` | 5 | Uniform sweep step in degrees |
| `GRID_STEPS_COARSE` | 40 | Coarse search resolution |
| `GRID_STEPS_FINE` | 100 | Refinement resolution |
| `MAX_RATIO` | 1.6 | Aspect ratio cap (0 = unlimited) |
| `REFINE_BUFFER` | False | Apply a buffer to the final rectangle |
| `REFINE_BUFFER_VALUE` | -0.5 | Buffer distance in CRS units |
| `N_WORKERS` | 1 | Worker count (0 = auto) |
| `USE_CHUNKING` | False | Chunk-based parallel execution |
| `AUTO_INSTALL_NUMBA` | False | Attempt a Numba auto-install if missing |

The full reference is on the [Parameters](Parameters) page.

## Performance

Recorded in the README benchmark run (host i5-12400F with 32 GB DDR4, numba installed, N_WORKERS=1), over the datasets `tests/real_world_data/realworld.geojson` (290 features) and `tests/real_world_data/realworld_5406.geojson` (5406 features):

- Standard: about 7 s for 290 features, about 127 s for 5406 features.
- Fast: about 7 s for 290 features, about 126 s for 5406 features.

No script in this tree reproduces these times. The README best-mode table recommends 12 workers for 290 features and 12 workers with chunking for 5406 features. The [Performance](Performance) page carries the full tables.

## References

The search combines edge-direction analysis with grid-based sampling. See [Foundations](Foundations) for the axis-aligned theory used inside the rotated-frame solve.

---

**Navigation**

- [Home](Home) | [Installation](Installation)
- [Algorithms](Algorithms) | [Approximation](Approximation) | [Skeleton](Skeleton) | [BCRS](BCRS) | [Axis-Aligned](Axis-Aligned)
- [Complexity](Complexity) | [Foundations](Foundations) | [Performance](Performance)
- [Parameters](Parameters) | [Folder Layout](Folder-Layout) | [Usage](Usage)
