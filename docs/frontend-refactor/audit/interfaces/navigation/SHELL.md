# Application shell and navigation

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:16–66; js/sidebar.js:6–139; js/base.js:245–355.

## Structure and controls

| Surface | DOM anchor / route | Existing behavior |
| --- | --- | --- |
| Brand (desktop and mobile) | .brand / #/ | Return home |
| Sidebar | nav | Main navigation |
| Mobile header | .mbar | Brand, menu opener, notification button |
| Mobile sidebar controls | navOpen, navClose, navShade | Open, close, dismiss on backdrop |
| New project | navNew, newMenu | Five actions listed below |
| Project list | navProjects | Dynamic links and status |
| Project filter | navFilter | Shown at 12 or more projects; case-insensitive title/platform matching |
| Global pages | #/agents, #/tools, #/settings | Agents & models, Compilers & tools, Settings |
| Report a problem | reportLink | Opens upstream GitHub issue with report template; copies report including last 80 log lines; fallback toast on clipboard failure |
| Branch indicator | navBranch | Branch name and abbreviated commit, links to settings; hidden for releases/dev builds |
| Version | navVersion | Installed version |
| Update | navUpdate | Conditional update action |
| Theme | themeBtn | Cycle appearance; saved selection and system fallback; dynamic accessible label |
| Quit | quitBtn | Explicit quit flow |
| Notifications | data-notif, .notif-count | Desktop/mobile triggers and unread counters; see [NOTIFICATIONS](../application/NOTIFICATIONS.md) |

## New project menu

- Open a game file: routes home if necessary, opens file picker.
- Open a saved project: opens [RESTORE](../project-management/RESTORE.md).
- Continue a community decomp: routes to [PUBLIC_DECOMPS](PUBLIC_DECOMPS.md).
- Join a team's room: opens [JOIN_ROOM](../collaboration-and-forks/JOIN_ROOM.md).
- Try the demo: triggers Demo Quest 64 import.
- Opens with focus on first item; ArrowUp/ArrowDown wrap; Escape closes and restores trigger focus; outside click closes; selection closes menu and mobile navigation.

## Project list variants

Normal entries show title, one of six project colors, platform, progress percentage and bar. Working agents take precedence over autopilot indicator; autopilot queued/running has distinct tooltip. Room host/guest has distinct tooltip. Fork not ready shows set up rather than percentage. Missing folder and inaccessible project have separate broken rows and explanatory tooltips. Progress error replaces platform text with progress needs attention. Empty project list, no filter match and initial load error have dedicated messages. Active route/project highlighted. Refresh every five seconds, skips hidden window with cached projects, uses signature and single-flight guard; explicit refresh queued if needed. Avoid unchanged redraw.

## Navigation lifecycle

Routes: #/ (home/fallback), #/catalog, #/agents, #/tools, #/settings, #/p/:slug[/tab] (overview default). Hashchange closes drawers, mobile navigation and launcher; same-project tab changes reuse project; other routes stop project polling and invalidate stale responses. Show one of six views and reset scrolling. Initial state populates version, branch, platform support, agent detection and migration notice.

Related parity: NAV-01–21; SYN-01, SYN-13–14, SYN-17. Related overlays: [NOTIFICATIONS](../application/NOTIFICATIONS.md), [UPDATE_AVAILABLE](../application/UPDATE_AVAILABLE.md), [CLOSE_APPLICATION](../application/CLOSE_APPLICATION.md), [SHARED_DIALOG](../application/SHARED_DIALOG.md). Runtime keyboard/responsive and test coverage validation deferred to later audits.

Native frame and tray: [NATIVE_WINDOW](../application/NATIVE_WINDOW.md), [TRAY_MENU](../application/TRAY_MENU.md).
