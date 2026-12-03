# Remove missing project

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: js/home.js:70–87; js/project.js (renderMissingProject).

Entry Remove project… on missing home card or project notice. Dialog Remove project identifies project, explains missing folder means only decompdecomp records (matches and notes) deleted; displays backend missing reason. No delete-folder checkbox. rmMissingGo Remove POST /api/delete slug only; success closes dialog, showHome, reloads nav and toast Project removed from decompdecomp. Error toast, dialog remains. Cancel closes without mutation. See [REMOVE_PROJECT](REMOVE_PROJECT.md), [HOME](../navigation/HOME.md), [PROJECT](../project/PROJECT.md).

Parity: IMP-28, PRJ-24, PST-12.
