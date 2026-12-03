# Reimport existing project

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:447–458; js/steering.js:579–607, renderProjectSettings.

Entry About this project / reimportGame, hidden for fork without reimports support. Explains replace analysis, matched C retained only when target bytes unchanged, changed functions reopen, notes/settings/saved progress kept, helpers stop.
reimportBtn Choose game and reimport opens native file picker Choose your own copy of the game to reimport; cancel returns. Native confirm repeats consequences and legal ownership; cancel returns. Then disable button, show reimportWork indeterminate progressbar, clear error, POST /api/reimport slug/path/confirmed:true, followJob with reimportLog. If result.slug differs from current project ignore result. Success fetch overview, renderStats, renderProjectSettings, refreshMap(true), toast Reimported N functions; N matched functions still match. Error log. Finally reenable button and hide progress.
Parity: PST-04, PST-23. Related [PROJECT_SETTINGS](../project/PROJECT_SETTINGS.md).
