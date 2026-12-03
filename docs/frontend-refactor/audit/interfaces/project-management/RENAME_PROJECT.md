# Rename project

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: js/steering.js:151–168; index.html (phRename).

Entry pencil next to project title. Dialog Rename this project. Name input renameText maxlength 80, current title prefilled and selected on open. Explanation Only the name it shows by changes; its folder and history stay as they are. Rename button renameGo or Enter invokes POST /api/title with slug and raw input title; no additional frontend validation or busy lock. Success replaces S.ov, rerenders header, closes dialog and reloads navigation. Error toast, dialog remains. Cancel closes without mutation. See [PROJECT](../project/PROJECT.md).

Parity: PRJ-04.
