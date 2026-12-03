# Save project progress

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:460–470; js/steering.js:621–647, renderProjectSettings.

## Panel variants
savePanel in project Settings; saveTitle and saveState. Classic saveAbout explains authoritative progress folder (matched C, notes, names, compiler ranges/settings, not game), automatic saving, external edits/git contributions automatically rejudged; restore via New project. Fork saveAboutFork explains matches in source/git, save closest unmatched attempts to best/<function>.c with match closeness/source file, useful for ports.
saveFolder manual path, remembered per project, empty uses progress folder; Choose… native folder picker (Where to save this project). saveGo Save now; saveLog hidden initially. On project slug change reload input from ov.save_folder and clear state/log, not on ordinary refresh.

## Save action
POST /api/save slug/folder trimmed or undefined; beginWork disables button, clear old error. Ignore result if slug changed. Success store returned folder in S.ov and input, saveState saved HH:MM; show log: Saved to folder: N matched functions, N best attempts, or Saved N closest attempts to folder/best for fork. Error log only if current slug; finish work. No separate export or save-folder commit action.

Parity: PST-06–09, PST-24–25. Related [RESTORE](RESTORE.md), [PROJECT_SETTINGS](../project/PROJECT_SETTINGS.md).
