# Native window and desktop menus

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Source paths below are repository-relative. Native surfaces are retained integration boundaries, not React components to rewrite.

Sources: src/decompnet/app/winwindow.py:32–192; src/decompnet/app/winchrome.cs; src/decompnet/app/macwindow.py:166–196; src/decompnet/app/gtkwindow.py; src/decompnet/app/static/js/base.js:19–41.

## Windows
WebView2 through pywebview; initial 1440 × 920, minimum 480 × 320. Custom native caption above web content, title and app icon, Minimize, Maximize/Restore and Close buttons. Accessible button names update on maximize; buttons excluded from Tab traversal. DPI-scaled caption, borders and button geometry; no resize border when maximized, inset from monitor edge. Windows native hit tests preserve dragging, resizing, snap and double-click maximize/restore. Press cancellation on deactivation, hover colors, close danger color with white glyph. Maximized bounds respect monitor working area.
native=1 adds windows-window class. pywebviewready synchronizes computed background/text and hover/danger tokens through set_theme (converted to sRGB), on theme mutation and system preference change. External HTTP(S) opens default browser; internal navigation stays in window. Downloads permitted. Renderer failure logged and reloads; browser-process failure ends window process. Native close uses decompClose; fallback allows close if page cannot answer.
## Other desktop hosts
macOS WKWebView: native window title, 1440 × 920 initial, native window controls. Menus: application Quit (Cmd+Q); Edit Undo/Cut/Copy/Paste/Select All (Cmd+Z/X/C/V/A); View Reload (Cmd+R). Linux GTK/WebKit window: native desktop frame. External links handled by host; see native dialogs. Window process can present or close on parent commands. See [CLOSE_APPLICATION](CLOSE_APPLICATION.md), [TRAY_MENU](TRAY_MENU.md), [NATIVE_DIALOGS](NATIVE_DIALOGS.md).
Parity: NAV-32–35.
