# Restore saved project

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: js/home.js:615–740; tests/gui_restore.js (existing behavior).

## Form and entry
New project > Open a saved project. Explains matched C, notes, names, settings; game not in save, user's copy checked against expected game. Dialog kind restore.
| Anchor | Control |
| --- | --- |
| rsSource | Save folder or Git address; native folder Choose… and manual text |
| rsGame | Game path; native file Choose… and manual text |
| rsOwn | Legal ownership and personal use consent |
| rsGo | Open it / Opening…; disabled if no consent or busy |
| rsCancel | Cancel / Cancel opening / Cancelling…; disabled while cancellation pending |
| rsStatus | role=status, hidden when no message |
| rsWork | Indeterminate progressbar, hidden when idle/error |
| rsLog | Tall job log, hidden when empty |

restoreInput retains raw source/path/own while dialog closed or reopened; picker dispatches input. Explicit idle Cancel resets remembered inputs, job and error and closes. Start requires both trimmed paths (otherwise inline status and error log), consent, not busy. POST /api/restore source/path/confirmed:true.

## Lifecycle
Starting: Starting saved project… log, Opening saved project… status; lock fields/pickers/submit. Running: poll /api/job at JOB_POLL_MS, latest log. Cancel while request pending remembers intent, sends /api/job/cancel when ID received; active cancel sends immediately and restarts watcher if needed. Cancelling… status and disabled cancel. Cancelled: Saved project opening cancelled.; inputs unlocked, retry possible. Error: Opening saved project stopped: reason, job log plus error, progress hidden. Polling failure leaves running snapshot and permits watcher retry on reopen/cancel; single-flight guard. Closing drawer does not cancel job.

Done: clear remembered inputs/job/error, toast Saved project opened: N matched function(s) back; optional N no longer match. Close only if current dialog kind restore, reload sidebar, navigate restored slug. Saved project opened. terminal status before close. No fabricated percent progress.

Parity: IMP-25–27, IMP-31–33.
