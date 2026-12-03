# Function inspector shell

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Status: **reviewed static inventory; accepted for this audit section**. Runtime verification remains pending. Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:535–621; js/function.js:1–323; js/deep-permuter.js (fnExpand); js/steering.js:1–55.

## Structure and controls

| Element | Anchor | Existing behavior |
| --- | --- | --- |
| Modal drawer | drawer / .drawer-card | Dialog with aria-modal and labelled by fnName |
| Metadata | fnAddr | ROM project: hexadecimal address, ROM offset, instruction count; fork: source unit, instruction count, current match percent when available |
| Name | fnName | Full function symbol |
| Status | fnStatus | matched, set aside, not C, agent working, best percentage, compile count with no best, or not started |
| Priority | fnPin | Open functions only; ☆ Do this first / ★ Agents do this first; pressed state |
| More actions | fnActionsMenu, fnSetAside | Open functions only; native reason prompt, see [FUNCTION_SET_ASIDE](FUNCTION_SET_ASIDE.md) |
| Expand | fnExpand | Toggle expanded drawer, accessible label/title/pressed state; redraw history chart when selected |
| Previous/next | fnPrev, fnNext | Wrap around filtered/sorted L.rows on Functions when nonempty, otherwise S.map order |
| Close | data-close | Close drawer, release manual reservation |
| Set-aside notice | fnAside, fnAsideWhy, fnReopen | Conditional reason and Give it back to the agents |
| Tabs | data-ftab | Diff, Edit (code), Deep permuter, History; selected styling and aria-selected |
| Search state | deepTabState | Running suffix while local search active |

## Lifecycle and keyboard

Entry points include map cells, function list, active claim cards, activity feed, recent matches, cross-references and compiler function links. Open selects map/table function, fetches details, updates all panes. New function resets selected tab, diff choice/cache and dirty editor state; repeat opening retains state. Initial tab is Edit for matched/no compile history, otherwise Diff. Refresh retains explicit tab choice; background refresh does not overwrite dirty editor. First-load errors toast; refresh has single-flight guard and checks function name. Do not treat these guards as a comprehensive concurrency guarantee.

J/K navigate next/previous outside input controls and modifier combinations; Escape closes highest-priority overlay (launcher, notifications, generic dialog, then inspector); backdrop and close action dismiss. Opening stores previous focus, locks page scrolling, focuses close when focus is outside. Closing restores focus if element remains visible/connected; unlock only when both drawers closed. No explicit Tab focus trap was found in the inspected drawer handler. Route change closes drawers. Leaving a function releases manual claim, except when remaining on same function. Expand toggle persists on drawer element; history chart rerenders on toggle.

Related reports: [FUNCTION_DIFF](FUNCTION_DIFF.md), [FUNCTION_EDIT](FUNCTION_EDIT.md), [FUNCTION_DEEP_PERMUTER](FUNCTION_DEEP_PERMUTER.md), [FUNCTION_HISTORY](FUNCTION_HISTORY.md), [FUNCTION_SET_ASIDE](FUNCTION_SET_ASIDE.md), [SHARED_DIALOG](SHARED_DIALOG.md).
Parity: FNC-12–19, FNC-30, FNC-35, NAV-19. Existing tests: tests/gui_function.js (best/latest defaults, priority visibility, no-best badge); tests/gui_deep_permuter.js (per-function result isolation).
