# Code Structure

LIRiAP code organization and folder layout.

## Top-Level Structure

```
LIRiAP/
|-- LIRiAP_pack/              Core algorithm implementations
|   |-- *_algorithm.py        QGIS Processing wrappers
|   |-- *_worker.py           Geometry solvers (QGIS-independent)
|   |-- sdf_oracle.py         Standalone SDF oracle module
|   |-- event_emitter.py      Progress and event emission helpers
|   |-- numba_bootstrap.py    Numba JIT helper
|   +-- help_descriptions.py  Shared help text
|-- LiRiAP_provider/          QGIS plugin integration
|   |-- __init__.py           Plugin entry point (classFactory)
|   |-- LIRiAP_plugin.py      Plugin class
|   |-- metadata.txt          Plugin metadata
|   +-- algorithms/           Algorithm provider files
|-- tests/                    Test and benchmark scripts
|-- visualisation/            Visualization helpers
|-- media/                    Screenshots used by the README
|-- requirements.txt          Dependencies
|-- sync_to_provider.sh       Packaging sync script (POSIX shell)
|-- sync_to_provider.ps1      Packaging sync script (PowerShell)
+-- README.md                 Main readme
```

## LIRiAP_pack/

### Algorithm Wrappers (`*_algorithm.py`)

Each algorithm has a QGIS Processing wrapper that declares parameters, serializes features, manages parallel execution and writes the output.

| File | Algorithm |
|------|-----------|
| `approximation_standard_algorithm.py` | Approximation Standard |
| `approximation_fast_algorithm.py` | Approximation Fast |
| `skeleton_algorithm.py` | Skeleton |
| `bcrs_algorithm.py` | BCRS |
| `bcrs_fast_algorithm.py` | BCRS Fast |
| `axis_aligned_lir_algorithm.py` | Axis-Aligned LIR |

### Worker Modules (`*_worker.py`)

Geometry solvers independent of the QGIS and Qt runtime:

- Pure computational logic.
- Safe to call from plain Python.
- Numba JIT compilation where available.

| File | Solves |
|------|--------|
| `approximation_standard_worker.py` | Approximation geometric search |
| `approximation_fast_worker.py` | Approximation with slice execution |
| `skeleton_worker.py` | Skeleton with SDF expansion |
| `bcrs_worker.py` | BCRS with boundary expansion |
| `bcrs_fast_worker.py` | BCRS with trial ranking |
| `axis_aligned_lir_worker.py` | Exact axis-aligned solvers |

### Support Files

| File | Purpose |
|------|---------|
| `sdf_oracle.py` | Standalone signed distance oracle. The SDF primitive is inlined in `bcrs_worker.py`, `bcrs_fast_worker.py` and `skeleton_worker.py`, so the workers do not import it. |
| `event_emitter.py` | Progress and event emission for the visualization pipeline. |
| `numba_bootstrap.py` | Safe Numba import and install helper. |
| `help_descriptions.py` | Shared right-panel algorithm descriptions. |

## LiRiAP_provider/

QGIS plugin integration. The plugin tree holds `__init__.py` (the loader entry point, which exposes `classFactory(iface)`), `LIRiAP_plugin.py`, `metadata.txt`, `icon.png`, and `algorithms/` with the algorithm modules that the plugin registers. This tree also ships the legacy `contained_standard_algorithm.py` and `contained_fast_algorithm.py` pair, which does not exist in the pack.

The `sync_to_provider.sh` and `sync_to_provider.ps1` scripts copy the algorithm modules, the worker modules, `numba_bootstrap.py` and `help_descriptions.py` into the provider tree. `sdf_oracle.py` and `event_emitter.py` stay in the pack.

## tests/

Test and benchmark scripts:

- `benchmark_fill_rate.py`: fill rate and wall time over the real-world dataset.
- `benchmark_sdf_vs_bcrs.py`: SDF oracle compared against the BCRS path.
- `test_axis_aligned_lir.py`: Axis-Aligned LIR exactness tests.
- `test_event_emission.py`: event emission tests.
- `test_numba_bootstrap.py`: Numba bootstrap safety tests.
- `test_plugin_wiring.py`: loads the plugin package by path with stubbed QGIS modules and asserts that every pack algorithm is registered.
- `test_real_world_comparison.py`: integration tests over real-world data.
- `test_sdf_oracle.py`: SDF oracle tests.
- `test_tuning_constants.py`: tuning constant guardrails.
- `test_worker_edge_cases.py`: worker edge case tests.
- `real_world_data/`: `realworld.geojson` (290 features), `realworld_5406.geojson` (5406 features), `test3.gpkg` and `realworld_5406.qmd`.

## Module Dependencies

```
QGIS Processing Framework
    |
    |-- algorithm.py (wrapper)
    |       |
    |       |-- worker.py (geometry solver)
    |       |       |
    |       |       |-- numpy, shapely
    |       |       +-- numba (optional, for acceleration)
    |       |
    |       |-- help_descriptions.py
    |       +-- numba_bootstrap.py
    |
    +-- QGIS Runtime (Qt)
```

## Calling Workers Directly

Worker modules can be imported and used programmatically without QGIS. Insert the pack directory on `sys.path`; the workers use flat module names.

```python
import sys
sys.path.insert(0, 'LIRiAP_pack')

from approximation_standard_worker import _worker_process_feature
from skeleton_worker import _worker_process_feature as skeleton_worker
from bcrs_worker import _worker_process_feature as bcrs_worker
from axis_aligned_lir_worker import _worker_process_feature as axis_aligned_worker
```

See [Usage](Usage) for detailed examples and the argument tuples of each worker.

---

**Navigation**

- [Home](Home) | [Installation](Installation)
- [Algorithms](Algorithms) | [Approximation](Approximation) | [Skeleton](Skeleton) | [BCRS](BCRS) | [Axis-Aligned](Axis-Aligned)
- [Complexity](Complexity) | [Foundations](Foundations) | [Performance](Performance)
- [Parameters](Parameters) | [Folder Layout](Folder-Layout) | [Usage](Usage)
