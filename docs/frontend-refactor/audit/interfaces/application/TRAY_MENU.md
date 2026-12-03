# Desktop tray menu

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Source paths below are repository-relative. Native surfaces are retained integration boundaries, not React components to rewrite.

Sources: src/decompnet/app/wintray.py:17–39; src/decompnet/app/tray.py:70–79,127–270; src/decompnet/app/cli.py:237–250.

Windows NotifyIcon uses application icon, title tooltip (up to 63 chars), context menu Open decompdecomp, separator, Quit decompdecomp. Double-click opens/presents window. Linux StatusNotifierItem/D-Bus menu same two actions, tooltip Running. Click to open; the menu quits it. Tray availability depends on host support; when unavailable, reopen by running app again. Parent callbacks open window or quit app; tray Quit directly invokes quit callback, not HTML confirmation. Tray stays available while work continues without window. See [CLOSE_APPLICATION](CLOSE_APPLICATION.md).
Parity: NAV-36–37.
