# Compiler profile test dialog

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: js/steering.js:719–830.

## Entry and modes
Non-default profile action menu, Compiler + arguments grouping, non-fork. Three modes share compiler-default-test dialog. Opening immediately starts POST /api/compiler/test-default slug/profile/action; no separate start or confirmation.
| Action | Title | Scope and effect |
| --- | --- | --- |
| Test this profile as default | Test compiler profile as default | Existing default-profile matches only; other profiles excluded; no settings or matches changed |
| Replace default with this profile | Replace project default compiler | Make profile default, preserve old default overrides for matches that need them, other profiles unchanged, rescore saved attempts |
| Test all non-matches | Test all non-matches | All unmatched profiles, test only, ready functions tested while others load, report missing saved C; apply later |

Compiler to test displays name and flags. Explanation varies by mode. See [COMPILER_PROFILE_COMPARE](COMPILER_PROFILE_COMPARE.md) for fourth menu action.

## Progress and results
data-default-status phase or fallback; data-default-count checked/total and rounded percent only if total positive; data-default-work indeterminate work indicator when total unknown, data-default-bar determinate when positive or zero total (zero complete); data-default-function Last checked or Checking during apply. Passed, Did not pass, Remaining (dash if unknown); verified count during Verifying selected matches. Stop visible after job ID, Stopping… disabled on request, restores on cancel failure. data-default-error role alert, data-default-verdict, Technical log disclosure. Errors Test stopped or Could not finish, keep measured progress, stop indeterminate motion.
Functions that match this profile disclosure with clickable function links. Functions that did not pass disclosure: group by category or reason, No saved C / Verification or compiler error / raw category; open groups show counts, function cards and reason. Links close dialog and open inspector.
## Verdicts
Test: compatible candidate for tested population, failures need prior profile, no default matches means no conclusion, stale inputs means rerun; nothing changed. Replace success: Default compiler replaced, count preserved profiles, all existing matches remain verified; reload project/settings/compiler answer.
Nonmatches: passed of total, no changes; stale warning. Apply N matches or Recheck & apply N matches if stale; only if matches nonempty. Apply POST same route action apply-matches and functions list; rechecks saved C, skips busy, assigns profile and saves exact matches. Progress reused; final Matches saved, new count and skipped/failed count, hide apply action and refresh project. Stop available during apply too.
Active dialog identity guard prevents old job updating replacement dialog. Follow stops watching if closed; no automatic cancellation on close specified in this handler.

Parity: CMP-35–40, CMP-46–48.
