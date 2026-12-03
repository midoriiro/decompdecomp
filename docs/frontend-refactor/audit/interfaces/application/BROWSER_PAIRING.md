# Browser pairing

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Source paths are repository-relative. Server-rendered page retained outside the React rewrite.

Sources: src/decompnet/app/routes/pages.py:19–33,43–85; src/decompnet/app/sessions.py:28–100.

## Unpaired page
When running decomp serve, GET / without a valid paired session or window token returns HTTP 401 and standalone HTML titled decompdecomp, dark background #0b0c0e, light text, system font 16px/1.5, 3rem padding, maximum width 46rem. Heading Pair this browser with decompdecomp (1.4rem). Explains running decomp serve again in another server shell to obtain a fresh one-time link, or pressing b in its terminal interface. Open the link in the browser; substitute the local SSH tunnel port if different. No input, password form or button.
## Pairing outcomes
GET /pair?code=... trades an unused code for a session cookie and redirects to / (303). Code expires after 15 minutes; at most eight pending codes. Incorrect, used or expired code gives plain text 403: this link was used already, is too old, or is wrong: get a fresh one in the server's terminal. Sessions end at server restart. Browser pairing is tied to the loopback hostname (localhost or 127.0.0.1) and port; switching either requires pairing again. Unsupported host returns JSON 403 bad host. Desktop-only instance returns plain text 404 for /pair explaining it has a window of its own. Fresh codes are issued by the server's own commands, not by a web form. The existing session and host checks must remain unchanged.
Parity: NAV-41–42.
