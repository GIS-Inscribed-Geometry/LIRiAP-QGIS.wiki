# BCRS Algorithms

BCRS computes the largest rectangle in an arbitrarily-oriented polygon through a multi-stage pipeline: heuristic angle candidates, Brent angle polishing, a vertex-coordinate grid solve, SDF-guided expansion and SDF-based containment certification.

## Algorithm Flow

```mermaid
flowchart TD
    A[Stage 1: Geometry preparation] --> B[Stage 2: Heuristic candidates]
    B --> C[Stage 3: Angle refinement]
    C --> D[Stage 4: BCRS boundary-coordinate solve]
    D --> E[Stage 5: SDF-guided expansion]
    E --> F[Stage 6: SDF-based containment certification]
    F --> G{Certification passes?}
    G -- Yes --> H[Stage 7: Select best and output]
    G -- No --> I{Fallback enabled?}
    I -- Yes --> J[Best-effort symmetric shrink]
    I -- No --> K[No rectangle]
    J --> H
```

## Variants

| Variant | Description | TOP_K |
|---------|-------------|-------|
| Standard | Full BCRS workflow | 3 |
| Fast | Trial ranking, reduced expensive runs | 3 |

---

## Mathematical Background

**Theorem [1]**: The largest axis-aligned rectangle inscribed in a simple polygon always has at least two sides aligned with polygon vertex x- or y-coordinates.

**Implication**: At a fixed angle, the vertex-coordinate grid search returns the optimal axis-aligned rectangle in the rotated frame.

**Corollary**: When a polygon has more than 300 unique coordinates on either axis, the vertex-coordinate grid becomes too fine, so the worker aborts BCRS and uses a uniform grid seed instead. The cap is a tuning constant in `bcrs_worker.py`.

---

## Stage-by-Stage

### Stage 1: Geometry Preparation

1. Validate the polygon: check `is_valid` and `is_empty`.
2. For multipart input, extract the largest component by area.
3. Extract the coordinate bounds: `minx, miny, maxx, maxy`.

### Stage 2: Edge-Oriented Candidate Generation

1. Extract all polygon edges from the exterior and the interiors.
2. Compute the edge orientation with `atan2(dy, dx)`.
3. Map each orientation to modulo 90 to handle symmetry.
4. Bin the orientations into a histogram of unique edge angles.
5. Compute a convex hull upper bound on the maximum area.
6. Prune each angle whose upper bound is at most 0.90 times the current best area.
7. Run the coarse uniform grid (40 by 40 by default) at each remaining angle.
8. Sort the candidates by area and keep the best TOP_K.
9. When fewer than 3 candidates survive, fill the list with a sweep from 0 to 90 degrees in ANGLE_STEP steps.

### Stage 3: Angle Refinement (Brent Optimization)

For each candidate angle from Stage 2:

1. Set the search bounds to the angle plus or minus 3 degrees.
2. Objective function: run the coarse grid solve at angle a and return the area.
3. Apply bounded Brent minimisation (maxiter=60, xatol=0.02 degrees).
4. Re-solve on the fine grid (120 by 120 by default) at the polished angle.
5. Evaluate the polished angle plus or minus 0.5 degrees.

### Stage 4: BCRS Solve

```mermaid
flowchart TD
    A[Extract vertex X coordinates] --> B[Extract vertex Y coordinates]
    B --> C[Add min and max bounds]
    C --> D[Sort unique X and Y arrays]
    D --> E{More than 300 unique X or Y values?}
    E -- Yes --> F[Abort BCRS, use a uniform grid seed]
    E -- No --> G[Build occupancy mask at cell centers]
    G --> H[For each row: accumulate the mask into heights]
    H --> I[Stack-based LRH on the heights array]
    I --> J[For each span compute width, height and depth]
    J --> K[Return the rectangle with the maximum area]
```

This stage finds the maximum-area axis-aligned rectangle at vertex-coordinate precision.

#### Step 1: Extract coordinate sets

```
Input: polygon P
Output: sorted unique X, Y arrays

1. Collect all vertex x-coordinates from the exterior
2. Collect all vertex x-coordinates from each interior ring
3. Add minx and maxx to the set
4. Remove duplicates and sort into X = [x0, x1, ..., xm]
5. Repeat for y-coordinates into Y = [y0, y1, ..., yn]
```

When `len(X) > 300` or `len(Y) > 300`, the worker aborts BCRS and uses a uniform grid seed instead.

#### Step 2: Build the occupancy mask

```
For each grid cell [Xi, Xi+1] x [Yj, Yj+1]:
    Compute the cell centre: ((Xi + Xi+1)/2, (Yj + Yj+1)/2)
    Test whether the centre is inside the polygon with shapely prep.covers
    Set mask[j][i] = 1 when inside, 0 otherwise
```

#### Step 3: Variable-pitch LRH

For each row j from 0 to n-1:

```
1. For each column i:
   heights[i] += mask[j][i]    // accumulate
   heights[i] *= mask[j][i]    // zero out when not occupied

2. Stack-based largest rectangle:
   Initialize an empty stack

   For i from 0 to n_cols:
       h = heights[i] (or 0 when i == n_cols)
       start = i

       While the stack is not empty and stack.top.height > h:
           pop top -> (start_idx, height)
           width = X[i+1] - X[start_idx]
           depth = Y[j+1] - Y[j - height + 1]  // when height > 0
           area = width x depth
           update the best rectangle when the area is larger
           start = start_idx

       push (start, h) onto the stack
```

The key difference from standard LRH: `width = X[i+1] - X[start_idx]` uses the variable pitch from the actual vertex coordinates, not a uniform step.

#### Step 4: Return the best rectangle

```
best_rect = box(x0, y0, x1, y1) with the bounds of the best area
best_area = (x1 - x0) x (y1 - y0)
```

### Stage 5: SDF-Guided Expansion

```mermaid
flowchart TD
    A[Query SDF at the left side midpoint] --> B[Compute d_max]
    B --> C{SDF less than 0?}
    C -- Yes --> D[d_max equals min x0-minx or absolute SDF]
    C -- No --> E[d_max equals x0 minus minx]
    D --> F[Binary search over 10 steps]
    E --> F
    F --> G{covers expanded rect?}
    G -- Yes --> H[lo equals mid]
    G -- No --> I[hi equals mid]
    H --> J[Update left side x0]
    I --> J
    J --> K[Repeat for right, bottom, top]
    K --> L[3 coordinate ascent iterations]
    L --> M[Return expanded bounds]
```

This stage expands the rectangle outward while it keeps containment.

#### Step 1: Define the SDF query

```
SDF(x, y) returns:
    a positive distance when the point is outside the polygon
    0 when the point is on the boundary
    a negative distance when the point is inside (distance to the nearest boundary, exterior or hole)
```

Implementation:

```
polygon_sdf(point):
    d = polygon.distance(point)
    if d > 0: return d                    // outside
    d_ext = polygon.exterior.distance(point)
    if polygon.contains(point):
        min_d = d_ext
        for hole in polygon.interiors:
            min_d = min(min_d, hole.distance(point))
        return -min_d                      // inside, negative
    if d_ext < 1e-12: return 0             // on the exterior
    for hole in polygon.interiors:
        if hole.contains(point): return hole.exterior.distance(point)
    return 0
```

#### Step 2: Expansion for each side

For the left side (x0):

```
1. Query the midpoint: s = SDF(x0, (y0 + y1)/2)

2. Compute the upper bound:
   When s < 0 (inside): d_max = min(x0 - minx, abs(s))
   Otherwise (outside or on the boundary): d_max = x0 - minx

3. Binary search for the maximum d:
   lo = 0, hi = d_max
   For step in 1 to 10:
       mid = (lo + hi) / 2
       if covers(P, box(x0 - mid, y0, x1, y1)):
           lo = mid
       else:
           hi = mid

   d_left = lo
```

Repeat for the right side (x1), the bottom (y0) and the top (y1).

#### Step 3: Coordinate ascent iterations

```
For iteration in 1 to 3:
    Expand the left side (compute d_left)
    Expand the right side (compute d_right)
    Expand the bottom (compute d_bottom)
    Expand the top (compute d_top)

    Stop when no side expands
```

The expansion bound follows the SDF, not the vertex coordinates, so it uses the actual distance to the boundary. The worker also clamps each expanded side to the nearest boundary vertex coordinate, which prevents the GEOS floating-point tolerance from accepting a side a hair past the boundary.

### Stage 6: Containment Certification

```mermaid
flowchart TD
    A[SDF at corner 1] --> B[SDF at corners 2, 3, 4]
    B --> C[SDF at the 4 edge midpoints]
    C --> D[SDF_max equals the maximum of the 8 values]
    D --> E{SDF_max at most epsilon?}
    E -- Yes --> F[Rectangle certified, return]
    E -- No --> G{shrink at most 20 percent of the shorter half-extent?}
    G -- No --> H[Reject, return None]
    G -- Yes --> I[Apply the symmetric shrink]
    I --> J{SDF_max after the shrink at most 10 epsilon?}
    J -- Yes --> K[Return the shrunk rectangle]
    J -- No --> L[Reject, return None]
```

#### Step 1: Compute the maximum SDF over the rectangle

```
SDF_max = -infinity
For each corner:
    SDF_max = max(SDF_max, SDF(corner))
For each edge midpoint:
    SDF_max = max(SDF_max, SDF(midpoint))
```

Eight SDF evaluations in total (4 corners plus 4 midpoints).

#### Step 2: Certification decision

```
If SDF_max <= epsilon (1e-7):
    Rectangle is certified
    Return the rectangle as-is
Else:
    shrink = SDF_max + epsilon

    new_half_width = a - shrink
    new_half_height = b - shrink

    If new_half_width <= 0 or new_half_height <= 0:
        Return None (cannot certify)

    If shrink > min(a, b) x 0.20:
        Return None (excessive shrink)

    If max_ratio > 0 and new_half_width / new_half_height > max_ratio:
        new_half_width = new_half_height x max_ratio

    Rebuild the rectangle with the shrunk dimensions
    Re-verify: the maximum SDF on the rebuilt rectangle must be <= 10 x epsilon
    If the re-verification passes: return the shrunk rectangle
    Else: return None
```

Here a and b are the half-extents of the rectangle. When every candidate fails certification and ALWAYS_RETURN is true, the worker calls the best-effort shrink (`_best_effort_shrink_to_cover`) and the row carries best_effort = 1. With ALWAYS_RETURN false, the feature returns no rectangle.

### Stage 7: Selection

1. For each angle candidate, keep the best certified rectangle.
2. Sort by area in descending order.
3. Return the highest-area rectangle with diagnostics:
   - area, angle_deg, ratio
   - cand_rank (0 = best)
   - s2_gain (area gain from the angle refinement stage)
   - best_effort (1 when the shrink fallback produced the result)

---

## Algorithm Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| GRID_COARSE | 40 | Coarse uniform grid size |
| GRID_FINE | 120 | Fine grid resolution for the refined solves |
| TOP_K | 3 | Number of angle candidates for refinement |
| MAX_RATIO | 1.6 | Aspect ratio cap (0 = unlimited) |
| ALWAYS_RETURN | True | Use the best-effort shrink fallback |
| ANGLE_STEP | 5 | Fallback sweep step in degrees |
| USE_BUFFER | False | Apply a buffer after certification |
| BUFFER_VALUE | -0.5 | Buffer distance in map units |
| N_WORKERS | 1 | Worker count (0 = auto) |
| USE_CHUNKING | False | Chunk-based parallel execution |
| AUTO_INSTALL_NUMBA | False | Attempt a Numba auto-install if missing |

---

## Performance

Historical records, not reproduced in this tree:

| Variant | TOP_K | Time @290 (s) | Time @5406 (s) |
|---------|-------|---------------|----------------|
| Standard | 3 | 42.35 | not recorded |
| Fast | 3 | 23.61 | 445.01 |

These numbers do not match the README benchmark record. The README records 26.33 s for BCRS (TOP_K=3) and 15.54 s for BCRS Fast (TOP_K=3) at 290 features, and marks the BCRS family at 5406 features as not applicable. Treat the table above as historical and unverified.

Best mode: N_WORKERS=1. Per-feature overhead in the BCRS family exceeds the gain from several workers.

---

## Output Fields

| Field | Description |
|-------|-------------|
| feat_id | Source feature ID |
| area | Rectangle area in CRS units |
| angle_deg | Rotation angle in degrees (0 to 90) |
| ratio | Aspect ratio (long:short) |
| cand_rank | Rank of the selected candidate (0 = best) |
| s2_gain | Area gain from the angle refinement stage |
| best_effort | 1 when the shrink fallback produced the result |

---

## References

[1] Daniels, K., Milenkovic, V., and Roth, D. (1997). Finding the largest area axis-parallel rectangle in a polygon. *Computational Geometry*, 7(1-2), 125-148. https://doi.org/10.1016/0925-7721(95)00041-0

[2] Brent, R. P. (1973). *Algorithms for Minimization without Derivatives*. Prentice-Hall.

[3] Preparata, F. P., and Shamos, M. I. (1985). *Computational Geometry: An Introduction*. Springer-Verlag.

---

**Navigation**

- [Home](Home) | [Installation](Installation)
- [Algorithms](Algorithms) | [Approximation](Approximation) | [Skeleton](Skeleton) | [BCRS](BCRS) | [Axis-Aligned](Axis-Aligned)
- [Complexity](Complexity) | [Foundations](Foundations) | [Performance](Performance)
- [Parameters](Parameters) | [Folder Layout](Folder-Layout) | [Usage](Usage)
