# Export and source code

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: js/steering.js:307–384; index.html (phExport, nextStep).

## Structure
Entry header Export or completed-project next step. Dialog kind export; title Export the source code (classic) or The source code (fork).
srcText description, srcWhen relative last export time (classic only), srcState, srcExport Export project / Export again, srcOpen Open folder (calls openFolder for project folder, not necessarily export subfolder), expLog tall hidden until work, expResult immediate result. Export button hidden for fork or !exportable.

## Classic projects
Unsupported: explains rebuildable export unavailable for platform, matched C kept in project, no export action. Supported: complete tree with matched C, remaining assembly, linker script, build.py, build verification, game code/data stay out of git; no previous export Not exported yet. Existing export: relative time, rebuilds byte for byte or last rebuild differed (identical===false), matched/total functions in C if known, new matches since if current matched > exported matched, path if available.

Export job POST /api/export slug; disable button via beginWork, clear log errors and result, follow job. Identical result notice Rebuilds byte for byte with count and copyable command cd "path" && python build.py. Different result bad notice Exported, but the rebuild differs plus last nonempty log line. Refresh project state and renderSource. If dialog closed, toast outcome instead; error in log, additionally toast if closed. Finish restores busy controls.

## Fork projects
Project is already source tree, no classic export. Community fork explains source repo (external link if URL exists) and matches committed to decomp-wtf branch ready upstream. Scratch: layout or decomp fallback, rebuilds each build, matches committed to git; optional rebuild result: exact, exact up to end padding (detail contains padding), different with reason and function comparison still works. srcWhen blank.
srcState actions: forkMeasure Re-measure with objdiff always; romCheck Rebuild the game and compare only when ov.rebuild present; sourceCheckLog. _working guard avoids replacing controls during job. Both buttons disabled during active task; measure POST /api/fork/check, toast progress updated and refresh map; rebuild POST /api/fork/rom-check, toast exact or not identical and reason, reload overview and rerender when same panel. Error log, restore buttons. Open folder remains available.

Parity: PST-13–17, PST-18–22. Related [PROJECT](../project/PROJECT.md), [PROJECT_OVERVIEW](../project/PROJECT_OVERVIEW.md).
