# Project — Agents

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: index.html:309–381; js/agents.js:35–180, 600 onward; js/steering.js:90–250.

## Local sessions (Your agents here)

Anchors: spendLine, removePaused, stopAll, modelAdvice/modelAdviceText/modelAdviceClose, sessions, noSessions.

- Spend line shows project consumption/cost per match when available. Stop all visible with at least two live agents; Remove paused with count when paused agents exist. Empty-state guidance points to Start agents.
- Model advice displays per-model recommendations; dismissal remembered per project/model for 24h (up to 50 entries; session-only fallback on storage error). Costs refresh at 30s threshold.
- Sessions ordered by task (decompiling then polishing), live before ended, then label; group headings when both tasks present. Stable ordering across live-state transitions.
- Session card fields: colored status dot, label with agent identity tooltip, task, application kind, account, model/default model, matches, compiles, cost or tokens, sessions, restarts, live start time; state text, optional suggested recovery action, last message with tooltip.
- Starting (reason if available), working (function link and compiles or reading duration; picking next if no claim), waiting (reason and resume clock if known), paused (error and recovery), stopped (by user or reason).
- Live: Stop. Ended: Start again and Remove. Prompts, Tools and What it said and did / Back to everything available on cards. Individual actions disabled while request, poll afterward, error toast. See [AGENT_PROMPTS](../agents-and-models/AGENT_PROMPTS.md), [AGENT_TOOLS](../agents-and-models/AGENT_TOOLS.md).

## Activity / individual log

feedTitle, feedHint, helperLogClose, activity, thoughts. Global newest-first feed vs selected session log, mutually exclusive lists; dynamic title/hint and return action, restores title focus on return. Global empty message differs from individual empty message. Global retains 300 lines, per-agent log 400 entries; message/thought display truncates at 1600/1200 characters.

Events: claim, polish/readable, tidy/tidied/tidy_summary, match/link, release/release_pushed, expired/freed, context/source updates, rename/split/files, import/compiler, collaboration, paused/stopped, autopilot, reopen, not_c and knowledge. Compile attempts grouped by agent/function; match closes other active groups for that function; autopilot grouped separately. Time, identity colors and function links. Individual log displays words, reasoning, tool calls and events, simple Markdown for text. Preserve scroll/read state and no duplicate historical notifications.

## Remote computers and model costs

roomPanel/roomAgents: conditional remote computer rows with names/colors and agent activity. costPanel/modelCosts: conditional ranked model rows with model/kind, matches, cost per match or tokens per match, no-match state and total dollars when available.

## Steering panels

- Instructions for agents: instrState, instrEdit, claimOrder, claimOrderHint, claimOrderExceptions, instrSave. Textarea and save; default, smallest, largest, closest, untried. Dynamic hint; disclosure explains starred/dependency/twin priority, strongest-model fallback and waiting/recent-release exceptions. Named claims still honored.
- What agents learned: knowState, knowAuto, knowList. Two-model consensus option; waiting for a second model / agreed · waiting for you / agents get this with model chips, time and content, Give it to agents, Reject, Take it back as applicable; pending count/empty message.
- Waiting for you: suggestPanel/suggestList shown only with suggestions or proposed boundaries; content with author/time, Cut it there/Dismiss, general non-compiler suggestions with Dismiss. Compiler-specific suggestions are filtered out here and appear only in Settings → Compiler, with Use compiler/flags/ranges or Not now.

Related parity: AGT-01–32, STR-01–19, SYN-02, SYN-09–10, SYN-16. See [AGENT_LAUNCHER](../agents-and-models/AGENT_LAUNCHER.md), [FUNCTION_INSPECTOR](../function-inspector/FUNCTION_INSPECTOR.md), [PROJECT_SETTINGS](PROJECT_SETTINGS.md).

## Activity and steering variants
Source: js/agents.js:685–824; js/steering.js:95–204.
Grouped rows distinguish started, working with compile count/best score, last one didn't compile, matched after N compiles, matched by another agent, set aside with notes and best score, polishing and polished still matches. Attempt precedes same-second match in display ordering; updates move group to top. Polish tag tooltip explains names/types/comment. Text log Markdown supports bold, inline code, headings and bullet conversion only; reasoning and tool entries plain text. Remote rows online/away, matched count, agent/function/compile count or no agent working right now.
Boundary card contains function name, proposed hexadecimal end, cut-byte count, reason and remaining bytes; Cut it there or Dismiss, success toast and refresh. Knowledge agreed count excludes single-model proposals; both can be accepted or rejected, accepted can be taken back. General suggestions show suggested or N agents agree, optional verification text with checkmark when matches the game. Compiler suggestions use same card renderer in Settings only.
Additional parity: AGT-33–34, STR-21–22.
