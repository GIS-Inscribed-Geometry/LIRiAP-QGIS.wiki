# Geometric Foundations

Background on the Largest Inscribed Rectangle problem and the geometric principles underlying LIRiAP algorithms.

## Problem Definition

Given a simple polygon P (possibly with holes), find the rectangle R of maximum area such that R is strictly contained in P. The rectangle may be rotated (non-axis-aligned).

### Variants

1. **Axis-aligned**: Rectangle sides parallel to coordinate axes
2. **Rotated**: Rectangle may have any orientation
3. **With constraints**: Maximum aspect ratio, minimum area, etc.

## Theoretical Background

### Axis-Aligned Case

For axis-aligned rectangles, Daniels et al. (1997) proved that the optimal rectangle always has at least two sides determined by vertex coordinates of the polygon. This enables efficient exact solvers using vertex-coordinate grids.

### Rotated Case

The general (rotated) case is NP-hard to solve exactly. Approaches include:
- Heuristic search over orientation space
- Grid-based approximation
- Boundary-coordinate raster methods (BCRS)

## Key Algorithms and References

### Largest Rectangle in Histogram (LRH)

The classic stack-based algorithm for finding the largest rectangle in a histogram. Runs in O(n) time.

**Reference**: Klingel, E. (1986). [Finding the largest rectangle in a polygon](https://doi.org/10.1007/BF01840358). Algorithmica.

### Alt/Amenta (Convex Polygons)

For convex polygons, the optimal axis-aligned rectangle has its top and bottom edges tangent at polygon vertices. This enables O(n²) exact solving via vertex-pair enumeration.

**References**:
- Alt, H., Hagerup, T., Mehlhorn, K., Preparata, F.P. (1987). [Deterministic simulation of idealized parallel computers](https://doi.org/10.1016/0016-7035(87)90126-0). Information and Computation.
- Amenta, N. (1994). [A short proof of an interesting heuristic result](https://dl.acm.org/doi/10.5555/180602.180610). Proc. 5th ACM-SIAM SODA.

### Daniels et al. (General Polygons)

**Core Theorem**: The largest axis-aligned rectangle in a simple polygon always has at least two sides determined by vertex x- or y-coordinates. This is the foundation for the exact axis-aligned solvers.

**Reference**: Daniels, K., Milenkovic, V., Roth, D. (1997). [Finding the largest axis-aligned rectangle in a polygon](https://cgm.cs.mcgill.ca/~athena/workshop/2.html). Proc. 13th Canadian Conf. Computational Geometry.

### Brent Optimization

Bounded scalar optimization for angle refinement. Used for local search around candidate orientations.

**Reference**: Brent, R.P. (1973). *Algorithms for Finding Zeros and Extrema of Functions Without Calculating Derivatives*. Prentice-Hall.

### Computational Geometry Foundations

**References**:
- Bentley, J.L. (1977). [Programming Pearls: Fast Algorithms for Polygon Containment](https://dl.acm.org/doi/10.1145/1283920.3283334). Communications of the ACM.
- Preparata, F.P., Shamos, M.I. (1985). *Computational Geometry: An Introduction*. Springer-Verlag.

---

## Novel Contributions in LIRiAP

### Boundary-Coordinate Raster Solve (BCRS)

BCRS is a novel method that uses polygon vertex coordinates as grid lines rather than uniform spacing. This creates a variable-pitch histogram solver that adapts to the polygon boundary distribution.

**How it works**:
1. Extract all unique x and y coordinates from polygon vertices (including hole vertices)
2. Build a grid using these coordinate values as grid lines
3. For each row (y-coordinate), compute horizontal spans inside the polygon
4. Apply the LRH algorithm to find the maximum rectangle

**Advantages**:
- Adapts to polygon complexity - more grid cells where the polygon has more detail
- Exact at vertex coordinates - no approximation from uniform grid
- Handles holes seamlessly

### Coordinate-Ascent Boundary Fitting (CABF)

After the initial BCRS solve, CABF expands each rectangle side via coordinate-ascent binary search, then clamps to the nearest boundary coordinates.

**Why clamping matters**:
- Prevents floating-point overreach that could push the rectangle outside containment
- Snaps to actual polygon vertices for exact boundary alignment
- Iterative expansion until no further improvement is possible

### Variable-Pitch LRH Kernel

Traditional LRH uses uniform-width bins. BCRS adapts bin spacing based on actual boundary coordinates, which:
- Reduces unnecessary computation in sparse regions
- Increases resolution where the polygon has more detail

---

## Algorithm Families in LIRiAP

### Approximation Family
- Heuristic edge-direction analysis
- Grid-based search with refinement
- No containment guarantee

### Skeleton Family
- Medial-axis skeleton decomposition for seed generation
- SDF-guided boundary expansion
- BCRS-free alternative
- Best-effort fallback when strict fails

### BCRS Family (Historical)
- Boundary-coordinate raster solve (BCRS)
- Uses polygon vertex coordinates as grid lines
- CABF expansion for boundary fitting (historical earlier implementation)
- Novel contributions in variable-pitch LRH and coordinate-ascent fitting

### Axis-Aligned LIR
- Exact solvers for fixed-orientation
- Alt/Amenta for convex polygons
- Daniels et al. vertex-grid for general polygons
- Vertex-coordinate precision

## Practical Considerations

### Polygon Complexity
- Low vertex count (<100): Exact methods feasible
- Medium vertex count (100-1000): Grid-based methods appropriate
- High vertex count (>1000): Need downsampling or approximation

### Containment Guarantees
- Approximation: No guarantee
- Skeleton: Strict when certification passes
- BCRS: Strict when certification passes (historical)
- Axis-Aligned: Exact (vertex-coordinate precision)

### Performance Tradeoffs
- Speed vs. accuracy
- Strictness vs. always-return
- Single-threaded vs. parallel

---

**Navigation**

- [Home](Home) | [Installation](Installation) | [Algorithms](Algorithms) | [Approximation](Approximation) | [Skeleton](Skeleton) | [BCRS](BCRS) | [Axis-Aligned](Axis-Aligned) | [Performance](Performance) | [Complexity](Complexity) | [Parameters](Parameters) | [Folder Layout](Folder-Layout) | [Usage](Usage)