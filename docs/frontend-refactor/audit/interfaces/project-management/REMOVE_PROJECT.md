# Remove project

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:472–476; js/steering.js:912–925.

Entry project Settings danger zone Remove project… (deleteBtn). Dialog Remove project names current project and warns matched functions and notes are deleted. delFiles checkbox unchecked by default: Also delete the project folder (your ROM copy and exported sources in it). Remove (delGo) POST /api/delete slug/files boolean; no second typed-name confirmation or explicit busy lock in inspected handler. Success closes dialog, loads navigation and routes home. Error toast, dialog remains. Cancel closes without mutation. Missing-folder variant in [REMOVE_MISSING_PROJECT](REMOVE_MISSING_PROJECT.md).

Parity: PST-10–12.
