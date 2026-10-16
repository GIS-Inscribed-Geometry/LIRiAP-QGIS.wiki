# Axis-Aligned LIR

The Axis-Aligned LIR algorithm solves the Largest Inscribed Rectangle problem under a fixed-axis orientation constraint. Unlike the other LIRiAP families, it provides an exact solution at vertex-coordinate precision.

## Overview

- Exactness: the optimal rectangle for the given axis orientation, up to the vertex-coordinate cap.
- Complexity: O(n^2) in the polygon vertex count.
- Orientation: fixed axis, or rotated through the `AXIS_ANGLE` parameter.
- Supports convex and concave polygons, with and without holes.

## Algorithm Flow

```mermaid
flowchart TD
    A[Input polygon] --> B[Detect polygon type]
    B --> C{Convex and no holes?}
    C -- Yes --> D[Sweep candidate and vertex grid]
    D --> D2{Sweep larger and polygon covers it?}
    D2 -- Yes --> F[Epsilon-inset certification]
    D2 -- No --> D3[Grid result, then Alt et al. when the grid is empty]
    D3 --> F
    C -- No --> E[Daniels et al solver: vertex-coordinate grid]
    E --> E2{Grid above 500 cells on an axis?}
    E2 -- Yes --> E3[Uniform grid fallback]
    E2 -- No --> F
    E3 --> F
    F --> G{Certification passes?}
    G -- Yes --> H[Apply the ratio clamp and the axis rotation]
    G -- No --> I{ALWAYS_RETURN}
    I -- yes --> J[Best-effort shrink to cover]
    I -- no --> K[No rectangle]
    J --> H
```

## Exact Solvers

The worker dispatches on polygon topology through `_detect_polygon_type`. The solver paths cover the four polygon cases:

| Polygon Type | Solver | Complexity | Guarantee |
|--------------|--------|------------|-----------|
| Convex, no holes | Sampling sweep (Chung et al. 2025) as a candidate, then Daniels et al. | O(n log n + n/h) for the candidate, then O(n^2) | Exact at vertex-coordinate precision; the sweep wins only when it is larger |
| Convex with holes | Daniels et al. | O(n^2) | Exact, vertex-coordinate grid |
| Concave, no holes | Daniels et al. | O(n^2) | Exact, vertex-coordinate grid |
| Concave with holes | Daniels et al. | O(n^2) | Exact, vertex-coordinate grid |

### Alt et al. Solver (Convex, No Holes)

For convex polygons, the optimal axis-aligned rectangle has its bottom and top sides tangent to the polygon boundary, and each contact lands at a vertex y-coordinate.

The worker runs the sampling sweep and the Daniels vertex grid for every convex polygon that is not a triangle. It keeps the sweep result only when the sweep area is larger and the polygon covers the rectangle. The sweep samples a fixed set of y levels, so it underestimates: on a regular 20-gon it returns 0.63 of the grid area. When the grid returns nothing, the worker runs the Alt et al. solver, which:

- Enumerates all O(n^2) pairs of vertex y-coordinates as (y_lo, y_hi) candidates.
- Computes the horizontal polygon chord intersection at each level.
- Takes the maximum-width rectangle.

A rectangle inscribed exactly touches the polygon boundary, and GEOS can reject the same tangent cell on one build and accept it on another. The grid therefore accepts a cell, or a candidate rectangle, when the uncovered sliver stays below 1e-9 of its area, and the certification inset removes that sliver. Before this rule the same diamond returned 0, 12.5, 25 or 50 across coordinate changes of 1e-13.

Polygons with fewer than 4 unique y-values fall through to the vertex-grid solver, which handles those cases with the midpoint-augmented grid.

The worker cites this result as Alt et al. 1994. The matching publication is in the reference list.

### Daniels et al. Solver (All Other Cases)

Daniels et al. (1997) proved that the largest axis-aligned rectangle inscribed in a simple polygon always has at least two sides determined by vertex x- or y-coordinates.

- Build the vertex-coordinate grid from all unique vertex x and y values.
- Augment the grid with midpoints between consecutive values.
- Create the cell-centre point-in-polygon mask.
- Run the largest-rectangle-in-histogram (LRH) stack sweep row by row.
- Return the exact answer at vertex-coordinate precision.

When the augmented grid passes 500 cells on an axis, or 50000 cells in total, the worker switches to a uniform grid fallback. The fallback uses `min(augmented grid size, GRID_FINE)` cells per axis, with `GRID_FINE` at 500 by default, so a triggered feature can receive a grid smaller than `GRID_FINE`. That fallback is an approximation. For comparison, the canonical Rust engine (IGE) sets 4096 unique coordinates and a 120-cell grid cap for the same class of solve, so the Python cap is tighter and the fallback resolution differs.

## Vertex-Grid Midpoint Augmentation

The solver augments the raw vertex coordinates with the midpoint between every consecutive pair of unique values on each axis. This doubles the grid density and handles cases where the optimal rectangle interior lies between two vertex coordinates, for example right triangles and regular hexagons.

Without the augmentation, the single cell centre can land exactly on the polygon boundary, and the strict `contains` test in Shapely would return false for a cell that is geometrically inside.

## Rotation Axis

The `AXIS_ANGLE` parameter in degrees rotates the frame in which "axis-aligned" is interpreted:

- Rotate the polygon by minus `AXIS_ANGLE` before solving.
- Solve the exact axis-aligned problem in the rotated frame.
- Rotate the result rectangle back by plus `AXIS_ANGLE`.

This gives exact solutions for tilted-but-rectangular inscribed rectangles.

## Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| AXIS_ANGLE | Rotation of the axis-aligned frame (0 = horizontal) | 0.0 |
| GRID_FINE | Uniform fallback grid resolution, used when the vertex-coordinate grid exceeds the cap | 500 |
| MAX_RATIO | Aspect ratio cap (long:short), 0 = unlimited | 1.6 |
| ALWAYS_RETURN | Return the best-effort result when the epsilon-inset certification fails | True |
| USE_BUFFER | Apply a buffer after certification | False |
| BUFFER_VALUE | Buffer distance in map units (negative = inward) | -0.5 |
| N_WORKERS | Worker count (0 = auto) | 1 |
| USE_CHUNKING | Chunk-based parallel execution | False |
| AUTO_INSTALL_NUMBA | Attempt a Numba auto-install if missing | False |

## Output Fields

| Field | Type | Description |
|-------|------|-------------|
| feat_id | int | Source feature ID |
| area | double | Rectangle area in CRS map units |
| axis_angle | double | Axis angle used (echoes the input parameter) |
| poly_type | string | convex_no_holes / convex_with_holes / concave_no_holes / concave_with_holes |
| ratio | double | Actual long:short aspect ratio |
| best_effort | int | 1 when the result comes from the shrink fallback, 0 otherwise |

## Semantics

- Exact: the rectangle sides snap to vertex coordinates, or to midpoint-augmented grid lines.
- Containment: guaranteed up to floating-point epsilon through a light-weight inset certification. When certification fails and `ALWAYS_RETURN` is true, the worker uses the best-effort shrink fallback.
- Ratio: `MAX_RATIO` is enforced on every return path, including the best-effort shrink and the uniform fallback, by shortening the long side about the rectangle centre.
- No expansion needed: the exact vertex-coordinate solve means no SDF expansion runs.

## Performance

The algorithm is O(n^2) in the vertex count. In the README record it takes 11.81 s for the 290-feature dataset and 120.24 s for the 5406-feature dataset (N_WORKERS=1, numba installed). Polygons whose augmented grid passes 500 cells on an axis go through the uniform grid fallback.

## References

1. Alt, H., Hsu, D., and Snoeyink, J. (1995). Computing the largest inscribed isothetic rectangle. *Proceedings of the 7th Canadian Conference on Computational Geometry (CCCG)*, 67-72.
2. Amenta, N. (1994). A short proof of an interesting heuristic result. *Proc. 5th ACM-SIAM SODA*.
3. Daniels, K., Milenkovic, V., and Roth, D. (1997). Finding the largest area axis-parallel rectangle in a polygon. *Computational Geometry*, 7(1-2), 125-148.

---

**Navigation**

- [Home](Home) | [Installation](Installation)
- [Algorithms](Algorithms) | [Approximation](Approximation) | [Skeleton](Skeleton) | [BCRS](BCRS) | [Axis-Aligned](Axis-Aligned)
- [Complexity](Complexity) | [Foundations](Foundations) | [Performance](Performance)
- [Parameters](Parameters) | [Folder Layout](Folder-Layout) | [Usage](Usage)
