# Notification center

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: index.html:630–635; js/sidebar.js (notification centre); app.css (.notif-panel).

## Panel
Global desktop/mobile data-notif triggers, notif-count hidden at zero, display capped 99+, aria-label actual unread and aria-expanded. notifPanel role=dialog, What happened / in all your projects; notifClear Clear all hidden when empty; notifClose; ordered notifList newest group first. Project swatch consistent with sidebar, project link, local HH:MM, event text. Paused row bad style. Match groups have Which ones disclosure with every function link; project link routes to project, function link closes panel and opens project then inspector (up to 50 waits of 100ms). Empty message Nothing yet. Matches, paused agents and compiler news from all your projects show up here.
## Events
match agent/function; link file linked; autopilot summary; compiler; reopen; not_c; knowledge consensus; collab; import; analysis; files; paused; stopped; generic fallback agent/kind/detail. Text escaped. Group same project and event kind within 30 seconds of previous group event, regardless of agent. Latest event text and +N more (special plural wording for match/link/reopen). Autopilot summary merges preceding own-match burst within window, replaces text.
## Lifecycle
Poll /api/events every 2s, single flight; first response sets cursor without live notifications. Subsequent events stored by ID, trim to 300, show live [TOASTS](TOASTS.md), rerender open panel. On first open GET recent=1, merge history, reset unread, remove live event toasts, focus close. Close via trigger, close button, Escape, outside click (no focus restoration on outside click); otherwise restore trigger. Clear all removes history/live toasts, records greatest cursor/history ID via POST /api/settings notes_cleared_to; errors swallowed. Poll failure retains cursor.
Desktop fixed left of content adjacent to sidebar, max width 440px, scrollable list; <=900px left/right 8px, top 62px.
Parity: NAV-10–14, NAV-22–24, SYN-08.
