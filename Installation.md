# Installation & Usage

LIRiAP supports two install paths in QGIS.

## Option 1: Script Folder (Quick Testing)

This path is useful for quick testing and experiments without enabling a plugin.

### Steps

1. Locate the QGIS scripts folder:
   - Windows: `C:\Users\<username>\AppData\Roaming\QGIS\QGIS3\profiles\default\processing\scripts\`
   - Linux: `~/.local/share/QGIS/QGIS3/profiles/default/processing/scripts/`
   - macOS: `~/Library/Application Support/QGIS/QGIS3/profiles/default/processing/scripts/`
2. Copy the `LIRiAP_pack` folder into the scripts folder.
3. Restart QGIS if it is already open.
4. Open the Processing Toolbox (`Processing`, then `Toolbox`) and search for "LIRiAP". The algorithms appear under **Scripts**, then **LIRiAP**.

### Notes

- Does not require enabling a plugin.
- Changes require a QGIS restart.
- Exposes all six pack algorithms: Approximation Standard, Approximation Fast, Skeleton, BCRS, BCRS Fast and Axis-Aligned LIR.

---

## Option 2: Plugin Provider (Recommended)

Recommended for regular use. The plugin adds the LIRiAP group with the six pack algorithms plus the legacy Contained pair.

### Steps

1. Create a folder for the plugin in the QGIS plugins directory:
   - Windows: `C:\Users\<username>\AppData\Roaming\QGIS\QGIS3\profiles\default\python\plugins\LIRiAP\`
   - Linux: `~/.local/share/QGIS/QGIS3/profiles/default/python/plugins/LIRiAP/`
   - macOS: `~/Library/Application Support/QGIS/QGIS3/profiles/default/python/plugins/LIRiAP/`
2. Copy the contents of `LiRiAP_provider/` into the folder. QGIS loads a plugin through an `__init__.py` at the root of the plugin folder, next to `metadata.txt`. That module exposes `classFactory(iface)`, which the loader calls to build the plugin.
3. Copy `LIRiAP_pack/` into the same folder. The release zip `LIRiAP_<version>.zip` uses this layout: the plugin modules at the root, the `LIRiAP_pack` folder, the README and the LICENSE.
4. Open QGIS.
5. Enable the plugin: `Plugins`, then `Manage and Install Plugins`, find "LIRiAP" and enable it.
6. Verify: a "LIRiAP" group appears in the Processing Toolbox.

---

## Running an Algorithm

1. Open the Processing Toolbox (`Ctrl+Alt+T`).
2. Find the algorithm by search, or expand the **LIRiAP** group.
3. Select the input layer, adjust the parameters and click **Run**.
4. The output layer appears in the map.

---

## Dependencies

**Required**: NumPy, SciPy, Shapely (typically included with QGIS).

**Optional**: Numba for JIT acceleration. Install it with `pip install numba`, or enable `AUTO_INSTALL_NUMBA` in the algorithm settings.

---

## Troubleshooting

**Algorithms not appearing**

- Verify the folder location.
- Check the Log Messages panel (`View`, then `Panels`, then `Log Messages`, then `Python`).

**"Module not found"**

Run `pip install numpy scipy shapely numba`.

---

**Navigation**

- [Home](Home) | [Installation](Installation)
- [Algorithms](Algorithms) | [Approximation](Approximation) | [Skeleton](Skeleton) | [BCRS](BCRS) | [Axis-Aligned](Axis-Aligned)
- [Complexity](Complexity) | [Foundations](Foundations) | [Performance](Performance)
- [Parameters](Parameters) | [Folder Layout](Folder-Layout) | [Usage](Usage)
