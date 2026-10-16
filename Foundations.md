# Geometric Foundations

Background on the Largest Inscribed Rectangle problem and the geometric principles behind the LIRiAP algorithms.

## Problem Definition

Given a simple polygon $P$ (possibly with holes), find the rectangle $R$ of maximum area such that $R$ is contained in $P$. The rectangle may be rotated (non-axis-aligned).

### Variants

1. **Axis-aligned**: Rectangle sides parallel to the coordinate axes.
2. **Rotated**: The rectangle may have any orientation.
3. **With constraints**: Maximum aspect ratio, minimum area, and similar limits.

## Theoretical Background

### Axis-Aligned Case

For axis-aligned rectangles, Daniels et al. (1997) proved that the optimal rectangle always has at least two sides determined by vertex coordinates of the polygon. This enables efficient exact solvers built on vertex-coordinate grids. For convex polygons without holes, the worker runs the sampling sweep as a candidate and the vertex grid as the competing solver, and it keeps the larger result. It falls back to the Alt et al. vertex-pair enumeration when the grid returns nothing.

### Rotated Case

The general (rotated) case has exact polynomial algorithms, but their cost is cubic, which is prohibitive for batch GIS workloads. The Inscribed Geometry Engine paper presents a certifiable heuristic for this case. LIRiAP follows the heuristic route:

- Heuristic search over orientation space.
- Grid-based approximation.
- Boundary-coordinate raster methods (BCRS).
- SDF-guided expansion with containment certification.

## Key Algorithms and References

### Largest Rectangle in Histogram (LRH)

The classic stack-based algorithm for finding the largest rectangle in a histogram. It runs in O(n) time for a fixed histogram. LIRiAP uses a variable-pitch variant for the BCRS vertex grid.

### Alt et al. (Convex Polygons)

For convex polygons, the optimal axis-aligned rectangle has its top and bottom edges tangent at polygon vertices. This enables O(n^2) exact solving through vertex-pair enumeration.

**Reference**: Alt, H., Hsu, D., and Snoeyink, J. (1995). Computing the largest inscribed isothetic rectangle. *Proceedings of the 7th CCCG*, 67-72. The worker cites this result as Alt et al. 1994, and Amenta 1994 gives the short proof of the underlying result.

### Daniels et al. (General Polygons)

**Core Theorem**: The largest axis-aligned rectangle in a simple polygon always has at least two sides determined by vertex x- or y-coordinates. This is the foundation for the exact axis-aligned solvers.

**Reference**: Daniels, K., Milenkovic, V., and Roth, D. (1997). Finding the largest area axis-parallel rectangle in a polygon. *Computational Geometry*, 7(1-2), 125-148.

### Brent Optimization

Bounded scalar minimisation for angle refinement, used for local search around candidate orientations.

**Reference**: Brent, R. P. (1973). *Algorithms for Minimization without Derivatives*. Prentice-Hall.

### Computational Geometry Foundations

**Reference**: Preparata, F. P., and Shamos, M. I. (1985). *Computational Geometry: An Introduction*. Springer-Verlag.

---

## Design Notes in LIRiAP

### BCRS: Vertex-Coordinate Grid plus Variable-Pitch LRH

The BCRS algorithm combines vertex-coordinate grid construction with a variable-pitch variant of the Largest Rectangle in Histogram algorithm. At each candidate angle it finds the optimal axis-aligned rectangle in the rotated frame. The overall rotated search remains a heuristic over candidate angles: the worker samples edge-based angles, polishes each with Brent iteration, and keeps the best TOP_K.

#### Grid Construction

Let $V_x = \{x_i\}$ be the set of unique x-coordinates from all polygon vertices (exterior and interior rings), augmented with the polygon's bounding box limits $\text{minx}$ and $\text{maxx}$. Construct $V_y = \{y_j\}$ from the y-coordinates in the same way.

The resulting grid has $|V_x| - 1$ columns by $|V_y| - 1$ rows. The cell at row $j$, column $i$ spans $[V_x[i], V_x[i+1]] \times [V_y[j], V_y[j+1]]$.

When $|V_x| > 300$ or $|V_y| > 300$, the vertex-coordinate grid becomes too fine, and the algorithm falls back to a coarser uniform grid for the initial seed.

#### Occupancy Mask

Define the occupancy mask $M_{ij} \in \{0, 1\}$ where $M_{ij} = 1$ when the cell centre $((V_x[i] + V_x[i+1])/2, (V_y[j] + V_y[j+1])/2)$ lies inside the polygon, and 0 otherwise.

#### Variable-Pitch LRH

For each row $j$, compute the height array $H_i^j = \sum_{k=0}^{j} M_{ik}$ representing cumulative occupancy from the top. Apply the stack-based LRH algorithm where the width of each span uses the variable pitch:

$$\text{width}(i_{\text{start}}, i_{\text{end}}) = V_x[i_{\text{end}} + 1] - V_x[i_{\text{start}}]$$

rather than a uniform grid step. The depth is:

$$\text{depth}(j, h) = V_y[j+1] - V_y[j-h+1]$$

The area of each candidate rectangle is $\text{width} \times \text{depth}$. This variable-pitch approach exploits the Daniels et al. theorem and accounts for non-uniform vertex spacing.

#### Optimality Guarantee

**Theorem (Daniels et al., 1997)**: The largest axis-aligned rectangle in a simple polygon has at least two sides aligned with vertex x- or y-coordinates.

**Corollary**: At a fixed angle, searching the vertex-coordinate grid $V_x \times V_y$ finds the global optimum for the axis-aligned rectangle within the polygon. The search over rotation angles remains a heuristic.

---

### SDF-Guided Boundary Expansion

After the initial axis-aligned rectangle seed, SDF-guided expansion tightens the rectangle against the polygon boundary by computing the distance to the boundary at each side.

#### Signed Distance Field Definition

Define the signed distance field $\phi: \mathbb{R}^2 \to \mathbb{R}$ as:

$$\phi(p) = \begin{cases}
\text{dist}(p, \partial P) & \text{if } p \notin P \\
-\text{dist}(p, \partial P) & \text{if } p \in P
\end{cases}$$

where $\text{dist}(p, \partial P)$ is the Euclidean distance from point $p$ to the polygon boundary. For points inside $P$, the worker computes the distance to the nearest boundary (exterior ring or any hole).

The SDF gives the distance to the polygon boundary, independent of the vertex coordinates.

#### Expansion Bound Computation

Consider expanding the left side of the rectangle $R = [x_0, x_1] \times [y_0, y_1]$ by distance $d$. Let $m = (x_0, (y_0 + y_1)/2)$ be the midpoint of the left edge.

Evaluate $s = \phi(m)$:

- When $s < 0$ (the midpoint is inside), the expansion is bounded by both the polygon edge and the bounding box:

  $$d_{\text{max}} = \min(x_0 - \text{minx}, |s|)$$

- When $s \geq 0$ (the midpoint is outside), the expansion is bounded only by the bounding box:

  $$d_{\text{max}} = x_0 - \text{minx}$$

This bound uses the actual distance to the boundary $|s|$, not an approximation from vertex-coordinate gaps.

#### Binary Search Refinement

To find the maximum expansion distance that keeps containment, the worker runs a binary search over $d \in [0, d_{\text{max}}]$:

$$d^* = \max \{ d \in [0, d_{\text{max}}] : P \supseteq [x_0 - d, x_1] \times [y_0, y_1] \}$$

The binary search evaluates containment at each step through the prepared polygon (10 iterations provide sufficient precision for the SDF path).

The worker repeats this process for all four sides (left, right, bottom, top) and runs three iterations of coordinate ascent to improve the sides together, because expanding one side can unlock further expansion on the others.

---

### SDF-Based Containment Certification

After expansion, the worker verifies containment with the SDF.

#### Maximum SDF Evaluation

Compute the maximum SDF value over the rectangle boundary:

$$\phi_{\text{max}} = \max_{p \in R} \phi(p)$$

The SDF is continuous and the rectangle is convex, so the maximum on the boundary is the relevant quantity. The worker samples the four corners and the midpoints of each edge (eight samples in total):

$$\phi_{\text{max}} \approx \max \{ \phi(c_i) : i = 1,\ldots,8 \}$$

This step costs O(1) with respect to the polygon size.

#### Certification Decision

- When $\phi_{\text{max}} \leq \epsilon$ (where $\epsilon = 10^{-7}$), the rectangle is certified as contained.
- Otherwise the worker applies a symmetric shrink by $\delta = \phi_{\text{max}} + \epsilon$:

  $$R' = R \oplus (-\delta)$$

  where $\oplus$ denotes Minkowski subtraction (shrink by $\delta$ on all sides).

- The worker rejects the rectangle when $\delta > 0.2 \times \min(a, b)$, where $a$ and $b$ are the half-extents of the rectangle.
- Otherwise the worker re-verifies the shrunk rectangle: the maximum SDF on $R'$ must be at most $10 \epsilon$. When the re-verification passes, the worker returns the shrunk rectangle; otherwise it rejects.

The shrink distance $\delta$ pulls all interior points at least $\phi_{\text{max}}$ inside the boundary plus the safety margin $\epsilon$.

---

**Navigation**

- [Home](Home) | [Installation](Installation)
- [Algorithms](Algorithms) | [Approximation](Approximation) | [Skeleton](Skeleton) | [BCRS](BCRS) | [Axis-Aligned](Axis-Aligned)
- [Complexity](Complexity) | [Foundations](Foundations) | [Performance](Performance)
- [Parameters](Parameters) | [Folder Layout](Folder-Layout) | [Usage](Usage)
