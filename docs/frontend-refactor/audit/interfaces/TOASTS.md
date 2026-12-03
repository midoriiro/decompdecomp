# Floating notifications

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: js/base.js (toast); js/sidebar.js (showNews, markUnread); app.css (.toasts, .toast).

Shared toasts container role=status aria-live=polite. Ordinary toast, match green square, err danger treatment; newest first; ordinary helper trims total container children to three. Ordinary/match 4200ms, error 7000ms, then 500ms fade/removal.
Live event toast uses project swatch, name/time and event text, no Which ones disclosure. Group by project/kind and 30s window while connected; update in place, reset 6000ms removal timer, merge autopilot summary. New group increments unread once. Live helper limits connected event toasts to three, not necessarily total container children. Opening notification center removes event toasts. Project/function navigation same as [NOTIFICATIONS](NOTIFICATIONS.md).
Fixed top 64px right 18px; launcher open moves bottom 18px; drawer open moves left 18px. Container pointer-events none, children auto; max toast width 440px.
Parity: NAV-15, NAV-25–26.
