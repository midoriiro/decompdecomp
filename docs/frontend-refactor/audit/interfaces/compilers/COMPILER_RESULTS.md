# Compiler comparison results dialog

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: js/steering.js:986–1060,1121–1150.

Entry clicking one progress count in [COMPILER_COMPARISON](COMPILER_COMPARISON.md): Functions finished (all), Better settings found (improved), Exact matches found (exact). Filter determines dialog title; no internal filter tabs. Sort results select Best score descending (null -1), Function locale order, Most recent completed_at descending; shown when any rows. No comparison results yet / No eligible saved C attempts were compared yet / No results in this view are distinct.
Each details.compiler-result: clickable function name opens inspector and closes dialog; before → best percent two decimals/dash, signed delta in points if both present, byte identical when exact. Detail Score, Previous settings, Best tested settings (fallback previous; Unavailable for earlier comparisons if absent), Status precedence stale > applied > apply_error > improved > unchanged. Error text shown if present.
Status text Inputs changed; retest before applying / Applied and rechecked / Could not apply / Ready to apply / No better settings found. Winner Apply these settings only improved, not applied/stale and ranked winner exists. Other candidates disclosure excludes winning profile and null percent, at most 12; compiler flags score exact marker. Alternative apply only not applied/stale and exact or before null or percent > before+.001.
Single apply disables button, POST /api/compilermap slug/apply_compiler_result/function/toolchain/flags, reload comparison; error toast restores. Apply all improvements appears if any improved nonstale unapplied row with profile in entire dataset, regardless of filter. Sequential requests, individual error toast and continue; reload at end. Preserve expanded result and alternative disclosures, sort and scrollTop on refresh; single-flight result fetch while dialog open, refresh on completed count change. Project change resets data. No new UI or filter behavior proposed.

Parity: CMP-25–33, CMP-40, CMP-49–51.
