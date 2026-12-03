# Native startup errors

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Source paths below are repository-relative. Native surfaces are retained integration boundaries, not React components to rewrite.

Sources: src/decompnet/app/window.py:64–143; src/decompnet/app/cli.py:200–250.

Before the HTML loads, window readiness checks can report missing pywebview, WebView2 or .NET Framework 4.8 (Windows); missing PyObjC Cocoa/WebKit (macOS); no graphical session or missing GTK/WebKitGTK (Linux). Messages give dependency installation or restart guidance; no desktop case mentions decomp serve via SSH tunnel. CLI uses title decompdecomp can't open its window. Windows displays MessageBoxW with error icon; macOS NSAlert, AppleScript fallback if PyObjC unavailable; Linux desktop notification via gdbus if available. Notification failures may be silent; terminal diagnostics remain. No HTML retry wizard. Existing native layer retained; packaging details to be audited separately.
Parity: NAV-40.
