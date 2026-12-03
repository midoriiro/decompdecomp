# Close and quit application

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: js/steering.js (decompClose); js/pages.js (quitBtn); src/decompnet/app/gtkwindow.py (native close callback, repository-relative).

Native close calls decompClose(), returns wait, GET /api/close. If not busy POST /api/close empty body directly. Busy dialog Close decompdecomp? displays helper count with singular/plural or A job is still running. Explains work can continue without window; tray icon guidance if tray available, otherwise reopen app. closeKeep Keep them working POST keep:true; closeQuit Stop them and quit POST empty body; Cancel closes dialog only. Request errors toast; initial status failure falls back to close request. Native window fallback when page cannot answer.
Explicit sidebar quitBtn always opens Quit decompdecomp? warning agents and started work stop, work saved. quitGo Quit POST /api/quit (request error swallowed), close dialog and show stopped overlay. Cancel closes without quit. No keep-working choice in explicit quit. See [APPLICATION_STOPPED](APPLICATION_STOPPED.md).
Parity: NAV-20, NAV-28, SET-20.

Related native surfaces: [NATIVE_WINDOW](NATIVE_WINDOW.md), [TRAY_MENU](TRAY_MENU.md). Tray Quit directly invokes parent quit callback, distinct from sidebar confirmation.
