# Skeleton Algorithm

The Skeleton family generates seeds from a medial-axis ridge of the polygon. Each seed angle goes through a `GRID_COARSE` grid solve (40 by 40 at the default), an SDF-guided binary expansion and an SDF-based containment certification. The family is BCRS-free and replaces the superseded Contained family.

## Algorithm Flow

```mermaid
flowchart TD
    A[Input polygon] --> B{Fast path? Rectangle or simple convex}
    B -- yes --> C[Return instantly]
    B -- no --> D[Rasterize polygon to grid]
    D --> E[Compute distance transform]
    E --> F[Detect ridge points]
    F --> G[Cluster into regions]
    G --> H[Filter by clearance threshold]
    H --> I[PCA per region gives skeleton seeds]
    I --> J[Augment with nearest edge angles]
    J --> K[Grid solve per seed, 40 by 40]
    K --> L[SDF-guided binary expansion]
    L --> M[Delta test plus or minus 2 degrees]
    M --> N[SDF containment certification]
    N --> O[Select best certified]
```

## Stage-by-Stage

### Stage 0: Fast-path detection

Before any skeleton work, the worker checks whether the polygon is a trivial case:

- **Rectangle**: 4 vertices with right angles and no holes. The worker returns the polygon itself.
- **Simple convex**: at most 8 vertices, concavity below 0.5 percent, no holes. The worker grid-solves at each unique edge angle on a `GRID_FINE` grid (120 by 120 at the default), applies the SDF expansion, certifies, and returns the best rectangle. No skeleton extraction runs.

These fast paths skip the whole pipeline. They apply to trivial polygons only.

### Stage 1: Geometry preparation

1. Validate the polygon: check `is_valid` and `is_empty`.
2. For multipart input, use the largest component by area.
3. Extract the bounds: `minx, miny, maxx, maxy`.
4. Compute the aspect ratio as long axis divided by short axis.

### Stage 2: Medial-axis skeleton extraction

The medial axis (skeleton) of a polygon is the set of points equidistant from the boundary.

#### Step 1: Rasterize the polygon

The worker builds a dense grid over the polygon bounds. The long axis gets 150 cells. The short axis scales by the aspect ratio and keeps at least 3 cells. When the height exceeds the width, the worker swaps the dimensions.

#### Step 2: Compute the distance transform

For each grid cell inside the polygon, the worker computes the Euclidean distance to the nearest boundary point with `scipy.ndimage.distance_transform_edt`. Higher values mean more clearance.

#### Step 3: Detect ridge points

Ridge points are local maxima of the distance field, and they form the skeleton branches. A cell qualifies when its distance reaches the maximum of its 3 by 3 neighbourhood. The worker marks every qualifying cell as a ridge point.

#### Step 4: Cluster into regions

`scipy.ndimage.label` finds the connected components. Each cluster is one skeleton branch or chamber. The worker discards regions with fewer than 5 pixels as noise.

#### Step 5: Filter by clearance

The worker keeps only regions at or above the 60th percentile of ridge clearance values. This prunes narrow corridors and noise spurs.

#### Step 6: Principal component analysis

For each surviving region, the worker runs PCA on the real-world pixel coordinates:

- Centre the coordinates.
- Build the 2 by 2 covariance matrix.
- Take the eigenvector of the largest eigenvalue as the principal direction.
- Convert the direction to an angle in the range 0 to 90 degrees.

### Stage 3: Hybrid seed generation

#### Step 1: Build skeleton seeds

For each region, the worker stores the centre, the angle, the maximum clearance, the total clearance and a score. The score is the maximum clearance squared times the total clearance. Seeds sort by score in descending order. A seed is discarded when its distance to a higher-ranked seed is below half of the larger clearance of the two. The worker keeps at most `TOP_K` seeds.

#### Step 2: Augment with edge angles

The worker extracts edge orientations (atan2 of the edge vectors, modulo 90 degrees) and always includes 0 and 45 degrees as fillers. Each skeleton seed gains the nearest two edge angles. An edge angle joins a seed when it sits within 10 degrees below the seed angle, modulo 90. The seed angle carries the structural orientation; the edge angles carry the exact boundary alignment.

#### Step 3: Fallback

When fewer than 2 skeleton seeds survive, the worker falls back to pure edge-angle candidates. When fewer than 3 candidates exist after that, it fills the list with a sweep by `ANGLE_STEP`. The fallback returns at most twice `TOP_K` candidates.

### Stage 4: Coarse grid solve

For each candidate angle:

1. Rotate the polygon by minus the angle around the polygon centroid.
2. Run the uniform grid solve at 40 by 40:
   - Build the binary occupancy mask.
   - Apply the stack-based largest-rectangle-in-histogram (LRH) sweep.
   - Return the best axis-aligned rectangle.
3. The SDF-guided binary expansion pushes the rectangle to the boundary.
4. The plus or minus 2 degree delta test re-solves at both offset angles and keeps the largest candidate before certification.

### Stage 5: SDF-guided boundary expansion

For each side (left, right, bottom, top):

1. Query the SDF at the side midpoint. The value gives the distance to the nearest boundary.
2. The upper bound is the minimum of the distance to the bounding box edge and the absolute SDF value.
3. A binary search of 10 steps finds the maximum safe expansion.
4. The worker repeats the four sides for 3 coordinate-ascent iterations.

The inside test uses `prep.covers(box(...))`, the whole-box containment check in GEOS.

### Stage 6: SDF containment certification

The certificate is SDF certification with a symmetric-shrink rescue. Certification samples 8 points: the 4 corners and the 4 edge midpoints.

- When the maximum SDF is at most 1e-7, the rectangle is certified.
- Otherwise the worker shrinks the rectangle symmetrically by the maximum SDF plus 1e-7.
- With `ALWAYS_RETURN` false, the rescue does not run, and a failed certificate returns no rectangle.
- The worker rejects the shrink when it exceeds 20 percent of the shorter half-extent, or when the re-verified rectangle still has a maximum SDF above 1e-6.
- A failed rescue returns no rectangle. The family has no best-effort fallback stage that always produces a rectangle; every Skeleton result reports `best_effort=0`.
- A ratio clamp applies `MAX_RATIO` after the shrink.

### Stage 7: Selection

Among all seeds, the worker selects the highest-area certified rectangle and records the rank (0 = best), the ratio and the diagnostics.

---

## Algorithm Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| TOP_K | 3 | Maximum seeds kept for refinement (3 = accuracy, 1 = speed) |
| MAX_RATIO | 1.6 | Aspect ratio cap (0 = unlimited) |
| ALWAYS_RETURN | True | Certification shrink gate: True keeps the shrink rescue, False returns no rectangle when the certificate fails |
| ANGLE_STEP | 5 | Step in degrees for the fallback candidate fill only |
| GRID_COARSE | 40 | Per-seed grid solve resolution |
| GRID_FINE | 120 | Fine grid resolution for the fast-path solves |
| USE_BUFFER | False | Apply a buffer after certification |
| BUFFER_VALUE | -0.5 | Buffer distance in map units (negative = inward) |
| N_WORKERS | 1 | Worker count (0 = auto, 1 = serial) |
| USE_CHUNKING | False | Chunk-based parallel execution |
| AUTO_INSTALL_NUMBA | False | Attempt a Numba auto-install if missing |

The per-seed grid solve uses `GRID_COARSE` (40 by 40 at the default). The fast-path solves use `GRID_FINE` (120 by 120 at the default).

---

## Performance (N_WORKERS=1)

Recorded numbers from the README benchmark run (host i5-12400F with 32 GB DDR4, numba installed):

- TOP_K=3: 24.64 s for 290 features.
- TOP_K=1: 8.41 s for 290 features. The README carries no Skeleton TOP_K=1 fill row, so the fill for this setting is not recorded.

The fill rate for TOP_K=5 (54.99 percent mean, re-measured on 16 October 2026 after `GRID_FINE` was wired to the fast path) was measured by `tests/benchmark_fill_rate.py` over `tests/real_world_data/realworld.geojson` (290 valid features). The README claims that TOP_K=1 gives about 3 times the speed at about 1.5 percent fill rate loss. That figure is an estimate, and no script in this tree reproduces it.

---

## Output Fields

| Field | Description |
|-------|-------------|
| feat_id | Source feature ID |
| area | Rectangle area in CRS units |
| angle_deg | Rotation angle in degrees (0 to 90) |
| ratio | Aspect ratio (long:short) |
| cand_rank | Seed rank (0 = best) |
| s2_gain | Area gain from the angle refinement stage (BCRS and BCRS Fast); stays 0.0 in the Skeleton family |
| best_effort | Best-effort flag (0 in the current build) |

---

## Comparison with BCRS

| Aspect | Skeleton | BCRS |
|--------|----------|------|
| Seed generation | Skeleton PCA plus edge angles | Edge histogram |
| Grid solve | 40 by 40 uniform | Coarse grid, vertex-coordinate grid, fine grid |
| Angle refinement | Plus or minus 2 degree delta test | Brent bounded optimisation |
| Expansion | SDF-guided | SDF-guided |
| Certification | SDF | SDF |
| Fill rate (mean) | 54.99 percent (TOP_K=5, fill script) | 55.74 percent (TOP_K=3, fill script) |
| Time @290 (TOP_K=3) | 24.64 s | 26.33 s |
| Time @290 (TOP_K=1) | 8.41 s | 10.82 s |

All numbers in the table are records: the fill rates come from `tests/benchmark_fill_rate.py` and the times from the README benchmark run. Skeleton is BCRS-free: no vertex-coordinate raster, no Brent polish and no grid histogram. It trades about 1 percent of fill rate for a different seed generation path that avoids the BCRS overhead. At TOP_K=1, the skeleton is the fastest certified solver in the pack per the README record.

---

## References

[1] Blum, H. (1967). A transformation for extracting new descriptors of shape. In W. Wathen-Dunn (Ed.), *Models for the Perception of Speech and Visual Form* (pp. 362-380). MIT Press.

[2] Osher, S., and Fedkiw, R. (2003). *Level Set Methods and Dynamic Implicit Surfaces*. Springer.

---

**Navigation**

- [Home](Home) | [Installation](Installation)
- [Algorithms](Algorithms) | [Approximation](Approximation) | [Skeleton](Skeleton) | [BCRS](BCRS) | [Axis-Aligned](Axis-Aligned)
- [Complexity](Complexity) | [Foundations](Foundations) | [Performance](Performance)
- [Parameters](Parameters) | [Folder Layout](Folder-Layout) | [Usage](Usage)
