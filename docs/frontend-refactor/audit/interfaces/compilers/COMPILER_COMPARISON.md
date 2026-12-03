# Find better compiler settings

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: index.html:396–426; js/steering.js:940–998,1046–1120.

## Panel and controls
Project Settings > Compiler > Find better compiler settings disclosure (installedCompilerTest), hidden for forks. Tests saved C locally without AI tokens. compilerFlagsOnly Flag variations only and compilerUsedProfilesOnly Only profiles used in this project are mutually exclusive, both unchecked initially. compilerRetest Retest completed functions unchecked; compilerAutoApply Automatically apply exact matches checked initially (partial improvements require review). compilerTestScope summarizes current compiler/used profiles/all installed and new or changed attempts vs including completed attempts.
testInstalledCompilers Find better settings starts POST /api/compilermap with slug, find_better_settings, flags_only, used_profiles_only, untested_only inverse of retest, auto_apply. Disabled until job starts; becomes Stop comparison with compilerRunState · Running, opens disclosure. Stop sends /api/job/cancel, disabled Stopping…; failure restores Stop and displays compilerTestError. No claim that option checkboxes lock during job.

## Progress
compilerProgress hidden without snapshot, data-finished and data-improved. Two progress bars: data-queue-bar functions checked in eligibility scan or completed/total; data-bar tested/combinations for current function. Queue text variants: Checking eligibility checked/scan_total; Rechecking and applying settings for function; completed of total functions done / left; Comparison finished/stopped/interrupted with tested count. Current function or Preparing… / Comparison finished; tested text eligible/skipped, combinations tested, rechecking or skipped unchanged. Saved match and Best tested two decimals or dash. Improvement style when best > before+.001 or no before. Counts Functions finished, Better settings found, Exact matches found are buttons opening corresponding [COMPILER_RESULTS](COMPILER_RESULTS.md) filter. Profile text best compiler and flags, unchanged-settings explanation, applying message or final applied count.

## Lifecycle
GET /api/compilermap?slug=…&compiler_results=1 returns saved results, ran and existing job. Reset rows/filter on project change; follow existing job without duplicate same-job watcher. Job progress carries counts only; refresh open results on completed-count change, guarded against concurrent fetch and departed project. Finish builds terminal progress and reloads results; cancelled retains counts and shows stopped, other errors interrupted and inline error. Reset start button and running label if same project. Results remain accessible after stopping. Backend compatibility/eligibility rules are not inferred from GUI.

Parity: CMP-18–28, CMP-42–44.
