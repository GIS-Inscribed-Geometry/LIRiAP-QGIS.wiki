# Programmatic Usage

Call worker functions directly from Python without QGIS.

## Basic Usage Pattern

The worker modules share a common pattern:

1. Import the worker module with the pack directory on `sys.path`.
2. Prepare the geometry as WKB bytes.
3. Call the worker function with a single argument tuple.
4. Check for `None` before using the result.

The workers use flat module names. Each algorithm module inserts its own directory on `sys.path` before the worker import, so the imports resolve in both install paths.

## Approximation Standard

```python
import sys
from pathlib import Path
sys.path.insert(0, str(Path(__file__).parent.parent / "LIRiAP_pack"))

from approximation_standard_worker import _worker_process_feature
from shapely.wkb import dumps as wkb_dumps
from shapely.geometry import Polygon

polygon = Polygon([(0,0), (10,0), (10,5), (5,5), (5,10), (0,10)])
wkb_bytes = bytes(wkb_dumps(polygon))

# (feat_id, wkb, angle_step, grid_steps_coarse, grid_steps_fine,
#  max_ratio, buf_enabled, buf_value)
args = (1, wkb_bytes, 5.0, 40, 100, 1.6, False, -0.5)

result = _worker_process_feature(args)

# Result: (feat_id, wkt, area, angle, ratio) or None
if result:
    feat_id, wkt, area, angle, ratio = result
    print(f"Area: {area}, Angle: {angle}, Ratio: {ratio}")
```

`buf_enabled` and `buf_value` are the worker names for the `REFINE_BUFFER` and `REFINE_BUFFER_VALUE` parameters.

## Approximation Fast

`approximation_fast_worker.process_slice` processes a slice of a job list.

```python
from approximation_fast_worker import process_slice

job_array = [(feat_id, wkb_bytes), ...]

results = process_slice(
    job_array,
    0, len(job_array),
    5.0, 40, 100, 1.6, False, -0.5,
)

# Result: {feat_id: (wkt, area, angle, ratio)}
```

## Skeleton

```python
from skeleton_worker import _worker_process_feature
from shapely.wkb import dumps as wkb_dumps
from shapely.geometry import Polygon

polygon = Polygon([(0,0), (10,0), (10,5), (5,5), (5,10), (0,10)])
wkb_bytes = bytes(wkb_dumps(polygon))

# (feat_id, wkb, angle_step, grid_coarse, grid_fine, max_ratio,
#  buf_enabled, buf_value, top_k, always_return)
args = (1, wkb_bytes, 5.0, 40, 120, 1.6, False, -0.5, 3, True)

result = _worker_process_feature(args)

# Result: (feat_id, wkt, area, angle, ratio, rank, gain, best_effort) or None
```

## BCRS

```python
from bcrs_worker import _worker_process_feature
from shapely.wkb import dumps as wkb_dumps
from shapely.geometry import Polygon

polygon = Polygon([(0,0), (10,0), (10,5), (5,5), (5,10), (0,10)])
wkb_bytes = bytes(wkb_dumps(polygon))

# (feat_id, wkb, angle_step, grid_coarse, grid_fine, max_ratio,
#  buf_enabled, buf_value, top_k, always_return)
args = (1, wkb_bytes, 5.0, 40, 120, 1.6, False, -0.5, 3, True)

result = _worker_process_feature(args)

# Result: (feat_id, wkt, area, angle, ratio, cand_rank, s2_gain, best_effort) or None
```

## BCRS Fast

BCRS Fast uses the same interface as BCRS. `bcrs_fast_worker.process_slice` processes a job list:

```python
from bcrs_fast_worker import process_slice

job_array = [(feat_id, wkb_bytes), ...]

results, best_effort_count = process_slice(
    job_array,
    0, len(job_array),
    5.0, 40, 120, 1.6, False, -0.5, 3, True,
)

# results: {feat_id: (wkt, area, angle, ratio, cand_rank, s2_gain, best_effort)}
```

## Axis-Aligned LIR

```python
from axis_aligned_lir_worker import _worker_process_feature
from shapely.wkb import dumps as wkb_dumps
from shapely.geometry import Polygon

polygon = Polygon([(0,0), (10,0), (10,5), (5,5), (5,10), (0,10)])
wkb_bytes = bytes(wkb_dumps(polygon))

# (feat_id, wkb, axis_angle, grid_fine, max_ratio,
#  buf_enabled, buf_value, always_return)
args = (1, wkb_bytes, 0.0, 500, 1.6, False, -0.5, True)

result = _worker_process_feature(args)

# Result: (feat_id, wkt, area, axis_angle, poly_type, ratio, best_effort) or None
```

## Using the Exact Solvers Directly

```python
from axis_aligned_lir_worker import (
    _detect_polygon_type,
    _exact_solve_convex,
    _exact_solve_vertex_grid,
)
from shapely.geometry import Polygon

hexagon = Polygon([
    (10, 0), (5, 8.66), (-5, 8.66),
    (-10, 0), (-5, -8.66), (5, -8.66)
])

poly_type = _detect_polygon_type(hexagon)
# One of: 'convex_no_holes', 'convex_with_holes',
#         'concave_no_holes', 'concave_with_holes'

if poly_type == "convex_no_holes":
    rect, area = _exact_solve_convex(hexagon, 1.6)
else:
    rect, area = _exact_solve_vertex_grid(hexagon, poly_type, 1.6)

if rect is not None:
    print(f"Area: {area}")
```

Both exact solvers return a `(rectangle, area)` pair, or `(None, 0.0)` on failure.

## Error Handling

Workers return `None` for invalid inputs:

- Empty geometry.
- Invalid parameters.
- Certification failures when the best-effort path is disabled.

Always check for `None` before accessing the result.

## Worker Argument Tuples

The tuple starts with `(feat_id, wkb_bytes)`. The extra elements are listed per worker:

| Worker | Extra parameters |
|--------|------------------|
| approximation_standard_worker | angle_step, grid_steps_coarse, grid_steps_fine, max_ratio, buf_enabled, buf_value |
| approximation_fast_worker | same as Approximation Standard |
| skeleton_worker | angle_step, grid_coarse, grid_fine, max_ratio, buf_enabled, buf_value, top_k, always_return |
| bcrs_worker | same as Skeleton |
| bcrs_fast_worker | same as Skeleton |
| axis_aligned_lir_worker | axis_angle, grid_fine, max_ratio, buf_enabled, buf_value, always_return |

---

**Navigation**

- [Home](Home) | [Installation](Installation)
- [Algorithms](Algorithms) | [Approximation](Approximation) | [Skeleton](Skeleton) | [BCRS](BCRS) | [Axis-Aligned](Axis-Aligned)
- [Complexity](Complexity) | [Foundations](Foundations) | [Performance](Performance)
- [Parameters](Parameters) | [Folder Layout](Folder-Layout) | [Usage](Usage)
