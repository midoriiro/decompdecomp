# Function inspector — Deep Permuter

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Status: **reviewed static inventory; accepted for this audit section**. Runtime verification remains pending. Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:587–609; js/deep-permuter.js; js/function.js (refreshFn).

## Controls

Local CPU · No AI tokens; verified improvements saved during search.
- deepMinutes: numeric time limit 1–120 minutes, default 10.
- deepVariants: numeric variant limit 1–1000000, default 500.
- deepStart: Start search / Continue searching; eligible only open function with source and non-null best score, disabled while active.
- deepStop: hidden unless active; disabled while starting/stopping, Stopping… label when requested.
- Inputs disabled while starting/running; deepTabState Running suffix.
- deepEligibility: matched message (can review last search) or compile a C candidate in Edit first.
- deepEmpty: no previous job, budget guidance.

## Results and states

deepResults shown when snapshot exists; data-state tracks job state. deepStatus: Starting search…, Searching for a closer match, Stopping search…, Stopped · improvements saved, Search could not finish, Byte-identical match found, Finished with reason. deepTiming elapsed and remaining while active; deepProgress candidate limit percentage (indeterminate when active without known limit).

| Anchor | Data |
| --- | --- |
| deepStarting | Starting match, two decimals or dash |
| deepBest | Best match, two decimals; nonzero score capped at 99.99% |
| deepGain | Positive percentage-point gain, No improvement yet / No improvement this run, or empty |
| deepTested, deepLimit | Tested candidates, allowed limit and repeats skipped |
| deepChart | Best-match step chart with candidate-count axis and adaptive percentage scale; improvement point tooltips; hidden without history |
| deepViewDiff | View best diff, disabled without best score; selects best Diff and invalidates cache |
| deepError | Error text except cancelled state |
| deepLog | Detailed output disclosure, job log |

## Job lifecycle

Start POST /api/deep-permuter with slug/name/minutes/variants. Snapshot keyed by project/function; follower set avoids duplicate polling. Reconnect GET /api/deep-permuter on detail refresh when not active; restore last snapshot and follow running job. Stop requests /api/job/cancel; errors clear stopping flag and display message. Poll only renders current project/function; completion refreshes detail and map when still current. Preserve results when switching functions and returning. Errors fetching status logged to console.

Parity: DPM-01–13. Existing tests: tests/gui_deep_permuter.js checks eligibility, score/gain/progress/time, chart, stopped state, continue, best diff and isolation of old completion.
