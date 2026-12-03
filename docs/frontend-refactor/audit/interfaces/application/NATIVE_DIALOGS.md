# Native dialogs and file selection

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Source paths below are repository-relative. Native surfaces are retained integration boundaries, not React components to rewrite.

Sources: src/decompnet/app/macwindow.py:128–162; src/decompnet/app/winwindow.py:135–150; src/decompnet/app/static/js/home.js:610–615; src/decompnet/app/static/js/function.js:82; src/decompnet/app/static/js/project.js:538,601,606,683,699; src/decompnet/app/static/js/steering.js:538,586.

Native JS confirm/prompt and file input are distinct from shared HTML drawer. macOS NSAlert: alert with message; confirmation Continue/Cancel; text prompt OK/Cancel and prefilled field, cancel returns null. NSOpenPanel supports multiple selection and directory selection when requested; NSSavePanel suggests download filename, permits creating directories, cancellation returns no destination. Windows uses pywebview/WebView2 native dialogs and downloads; Linux uses GTK/WebKit. Do not substitute invented identical styling across platforms.
Path pick buttons call POST /api/pick with kind and title, disable while waiting, fill field and dispatch input only for returned path, error toast, restore button. Domain-specific path/consent/cancellation rules remain in respective interface documents. Native confirmation entry points: leave/remove member, rotate invite, proprietary install, remove compiler range with reopen, reimport; reason prompt for set aside. See [SHARED_DIALOG](SHARED_DIALOG.md).
Parity: NAV-38–39.

## Path-returning picker implementation
Source: src/decompnet/app/picker.py:15–75 (repository-relative). Distinct from WebView file inputs and download dialogs. POST /api/pick opens a separate process: Tkinter topmost file/folder dialog on Windows, activated NSOpenPanel single selection on macOS, GTK FileChooserNative on Linux. Only a selected path is returned; cancel, nonzero exit, unavailable chooser or 30-minute subprocess timeout return empty path, preserving typed input. Native picker behavior is retained. The generic wirePick disables and restores its own button and dispatches input on selection; the ROM library uses a separate handler that fills the field without dispatching input or disabling its button.
Additional parity: NAV-44.
