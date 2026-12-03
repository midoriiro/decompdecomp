# Updating application

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: js/pages.js (showUpdating); js/base.js (beginWork, showJobError).

Shared update/source-switch dialog Updating decompdecomp. S.updating guard prevents duplicates. Capture initial version and build. upStep Installing the update… then Restarting… when job.state restarting. upLog tall journal, shared indeterminate work indicator; explanation tab reloads when new version running. Every second GET /api/update, replace log and scroll to end; GET /health cache:no-store. Reload only if version or build differs from initial snapshot. Update job error displays The update didn't go through: reason in step and shared error UI. More than 180 consecutive failed update requests triggers restart failure guidance (start app again or decomp command). Successful request resets failure counter. Finally cleanup and clear updating guard. No explicit cancel-update action.
Parity: SET-18–19, SET-28–29, NAV-21.
