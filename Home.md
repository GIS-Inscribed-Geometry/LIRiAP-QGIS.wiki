# LIRiAP Documentation

LIRiAP (Largest Inscribed Rectangle in Arbitrary Polygon) provides QGIS Processing algorithms that compute largest inscribed rectangles in polygon features.

## Problem Statement

Given an input polygon, find a large interior rectangle. Four families are implemented:

| Family | Primary Objective | Strict Containment | Boundary Expansion |
|--------|-------------------|--------------------|--------------------|
| Approximation | Fast area-focused search | No | No |
| Skeleton | BCRS-free skeleton-guided solver | Yes (unless fallback enabled) | Yes (SDF) |
| BCRS | Certified contained solve plus fit improvement | Yes (unless fallback enabled) | Yes (SDF) |
| Axis-Aligned | Exact fixed-axis solve | Exact (vertex-coordinate) | Not applicable |

## Algorithm Overview

| Algorithm | Problem | Containment | Expansion |
|-----------|---------|-------------|-----------|
| Approximation Standard | Fast approximation | Not certified | No |
| Approximation Fast | Same as Standard, lower overhead | Not certified | No |
| Skeleton | BCRS-free skeleton-guided solver | SDF certification with a shrink rescue | SDF |
| BCRS | Full contained solve plus expansion | Certified or best-effort | SDF |
| BCRS Fast | Optimized BCRS | Certified or best-effort | SDF |
| Axis-Aligned LIR | Exact fixed-axis solve | Exact (vertex-coordinate) | Not applicable |

The pack exposes six algorithms. The plugin also registers the legacy Contained pair. See [Algorithms](Algorithms) for the install coverage of each tree.

## Quick Start

1. [Install LIRiAP in QGIS](Installation). Choose the script folder or the plugin provider.
2. Open the Processing Toolbox, then the LIRiAP group.
3. Select an algorithm family:
   - **Approximation**: quick candidates, no certification.
   - **Skeleton**: BCRS-free certified solver.
   - **BCRS**: certified contained search with SDF expansion, the most accurate family in the benchmark record.
   - **Axis-Aligned**: exact fixed-axis solution.

## Performance Notes

- Approximation Fast with multithreading: the best throughput for large datasets in the README record.
- Axis-Aligned LIR: fastest single-threaded option for fixed-axis problems, with an exact result.
- BCRS (single-threaded): the best accuracy for rotated rectangles in the benchmark record.
- See [Performance](Performance) for the tables and their provenance.

---

**Navigation**

- [Home](Home) | [Installation](Installation)
- [Algorithms](Algorithms) | [Approximation](Approximation) | [Skeleton](Skeleton) | [BCRS](BCRS) | [Axis-Aligned](Axis-Aligned)
- [Complexity](Complexity) | [Foundations](Foundations) | [Performance](Performance)
- [Parameters](Parameters) | [Folder Layout](Folder-Layout) | [Usage](Usage)
