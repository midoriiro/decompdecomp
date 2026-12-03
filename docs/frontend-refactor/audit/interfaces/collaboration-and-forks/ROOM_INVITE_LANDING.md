# Room invitation landing page

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Source paths are repository-relative. Server-rendered page retained outside the React rewrite.

Sources: src/decompnet/app/collab.py:492–501.

The room's separate HTTP server serves the same standalone HTML at GET / and GET /join/{code}. Browser tab title and heading: decompdecomp room. System font 16px, maximum width 36em, margin 4rem auto, horizontal padding 1rem.

Text: This is an invite to decompile a game together. Open decompdecomp, choose Join a friend, and paste this page's address. You'll need your own copy of the game.

Don't have the app? decompdecomp links to https://github.com/n-delic/decompdecomp (upstream repository, not this fork). The page has no join form, ownership checkbox, download button or direct application launch. It does not validate the invitation code or join the room merely by being opened. The literal Join a friend instruction differs from the current desktop menu label Join a team's room. Actual membership and game validation occur via the [JOIN_ROOM](JOIN_ROOM.md) workflow.

Parity: COL-30.
