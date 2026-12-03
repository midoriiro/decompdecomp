# Legacy browser compatibility pages

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Source paths are repository-relative. Server-rendered page retained outside the React rewrite.

Sources: src/decompnet/app/routes/pages.py:19–23,34–53; src/decompnet/hostenv.py (in_old_windows_install, WSL_GO_BACK).

GET / on a desktop-only instance without the native window token returns HTTP 401 and standalone HTML with title decompdecomp. Same dark style as [BROWSER_PAIRING](BROWSER_PAIRING.md).
- Normal compatibility page: decompdecomp now opens in a window of its own (it just did, if it was updated): you can close this one. Next time, use its app icon or run decomp.
- Historical Windows installation (hostenv.in_old_windows_install()): bold warning This version of decompdecomp doesn't run on Windows. Windows comes back in 1.0.4. Your projects are safe, and update checks are now off, so 1.0.2 won't update itself again. Go back to 1.0.2: in PowerShell, run; preformatted WSL_GO_BACK command; then start decompdecomp as before.
These are conditional historical compatibility messages, not the current Windows support policy. No interactive controls. Preserve server-side routing and message semantics; do not move them into the authenticated React application.
Parity: NAV-43.
