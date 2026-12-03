# Update available

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: js/pages.js (checkUpdate, offerUpdate); index.html (navUpdate).

Entry automatic check after 4s and every 10min, manual sidebar Update or Settings Update now. Development copies skipped. GET /api/update with optional refresh=1; navUpdate hidden unless available. Active installing/restarting job opens [UPDATING](UPDATING.md). Automatic offer only when available, target not deferred, dialog and inspector hidden.
Title A new decompdecomp is ready. Release: latest and current version; branch: name and seven-character latest/current commits. Optional notes list and Every change external link. If can_apply, explains restart and helper pause/resume; otherwise backend why_not and disabled Update now (upGo). Later (upLater) saves target commit or version in localStorage decomp-wtf-skip-update, closes all; ordinary close does not save deferral. Manual offer ignores deferral. Update now appends job log, beginWork disables button, POST /api/update apply:true; error inline and controls restored; success opens updating dialogue.
Parity: SET-08–12, SET-26–27.
