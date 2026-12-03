# Switch release or branch

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: js/pages.js (switchSource); js/base.js (loadState, installName).

Entry Settings Switch to it / Back to releases. Empty branch rejected with toast before opening. Title Switch where decompdecomp comes from. Explanation installs newest from selected branch/releases, restarts, future updates follow source, helpers pause and carry on. Branch-only risk warning and sidebar/report attribution. srcGo Switch disables on request POST /api/update channel/branch; error toast and reenable; success opens [UPDATING](UPDATING.md). srcCancel Cancel closes all. No alternate repository field. Sidebar branch label and bug report include short commit.
Parity: SET-15–17, SET-25, NAV-16.
