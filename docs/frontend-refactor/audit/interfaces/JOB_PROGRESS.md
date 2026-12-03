# Shared job progress and errors

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: js/base.js (beginWork, followJob, showJobError).

beginWork inserts/reuses status role=status before log, label… and running state, indeterminate workbar role=progressbar aria-label, remembers disabled states of supplied controls and disables them. Cleanup removes bar, sets completed message only if still running, restores initial disabled states. Element-local references avoid mutating replaced panels.
followJob polls /api/job?id every 500ms, updates text log and scrolls to bottom unless _followTail false, invokes optional update callback. Optional active guard before/after request; done returns result, error/cancelled throws error with snapshot attached, fallback Cancelled. or The job failed. Try again. Closing a panel is not inherently cancellation.
showJobError sets status Stopped/error, first line in persistent role=alert above log; append new nonempty remaining lines absent from existing log, retain details. If log has content add Job log toolbar and Copy log. Clipboard success/failure toast, manual selection guidance on failure. Clearing error resets text and hides error/toolbar. Domain-specific progress and cancel buttons remain in respective files.
Parity: NAV-21, NAV-29–30, SYN-11, SYN-16.
