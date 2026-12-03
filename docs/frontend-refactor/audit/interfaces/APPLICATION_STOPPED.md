# Application stopped overlay

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: js/pages.js (showStopped); app.css (.stopped).

After explicit quit, clear timeout and interval IDs through newest allocated ID. Append fixed full-screen opaque overlay role=alert, z-index 100, centered text decompdecomp has stopped. Close this window. Underlying DOM remains intact for pending handlers. No restart button or navigation controls on overlay.
Parity: SET-30.
