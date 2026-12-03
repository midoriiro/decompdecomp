# Reconnect to room

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: js/project.js:615–640.

Entry guest roomReconnect. Explains quick-tunnel link changes after host restart, same member and work retained. rLink New invite link, same inviteProblem validation as [JOIN_ROOM](JOIN_ROOM.md); rGo Reconnect disabled until valid; rWhy validation text only after nonempty input; rLog hidden job log. No repeat name or game selection. BeginWork disables inputs and button, POST /api/collab/reconnect slug/link trimmed, follow job. Close only if same log, Back in the room toast. Errors in log; restore controls and check validity again. No explicit cancel-job control.

Parity: COL-20, COL-24, COL-28.
