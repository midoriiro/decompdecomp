# Report a problem

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: js/sidebar.js (reportLink); js/base.js (bugReport, versionLine, copyText, reportPageError).

Sidebar Report a problem external link opens upstream n-delic/decompdecomp/issues/new with prefilled What happened?, What did you expect?, What were you doing? and version/system line; asks user to paste copied report. Click fetches /api/log text (fallback unreadable), copies report including version/build, development or branch/short commit, platform/system, current hash page and last 80 log lines in fenced block. Log not included in URL. Success toast says issue opens and report copied; failure toast says report couldn't be copied and points to Settings > This computer (literal existing guidance; no log control identified there). Does not automatically submit issue. Failed import uses shared report format. JS error and unhandledrejection handlers POST /api/log message/where/stack, ignore logging failures.
Parity: NAV-16–18, NAV-31.
