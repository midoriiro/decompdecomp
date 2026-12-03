# Collaboration — guest

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths relative to `src/decompnet/app/static/`.

Sources: js/project.js:497–552.

Team drawer for guest; rerender every 4s from S.ov.room while open. Title waiting: Waiting for the host to let you in; out: Not in the room; connected: In a team room; otherwise The room is offline. Waiting explanation names member and approval; connected explains shared claims and host verification; disconnected displays error or waiting fallback and agents wait/resume.

Facts Host, Members, Online. In the room group if nonempty, member dot, name with (you) for self, agent names or no agents yet, matched count, up to three working functions. No host administration controls. roomReconnect label The host shared a new link? when connected, otherwise Reconnect with a new link; opens [RECONNECT_ROOM](RECONNECT_ROOM.md). roomLeave Leave room native confirmation explains local project retained and sync stops; POST /api/collab/leave slug; error toast. Project header/cover in [PROJECT](../project/PROJECT.md), [ROOM_COVER](ROOM_COVER.md).

Parity: COL-12, COL-20–24, COL-26–27.
