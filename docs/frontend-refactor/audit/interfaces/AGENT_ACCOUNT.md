# Agent accounts

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Status: **reviewed static inventory; accepted for this audit section**. Runtime verification remains pending. Paths are relative to `src/decompnet/app/static/`.

Sources: js/pages.js (renderAgentAccounts, openAgentAccount).

## Account list

Additional accounts disclosure per supported agent. Default sign-in (existing login), configured account rows with label, usage or No recorded usage yet, chevron opens details; + Add account opens creation.

## Add account

Account label input max 80 characters, no autocomplete; label local only. Optional existing configuration directory disclosure, absolute path input; blank creates separate sign-in. Credentials remain with agent application. Add account / Cancel, inline errors, disable submitted button. Conditional Removed accounts’ usage disclosure lists removed labels with recorded tokens and reported cost. Successful add opens new account details if drawer still current.

## Existing account

Editable label, Save label; copyable terminal sign-in command, /login and /status guidance; configuration directory display. Usage of finished sessions across projects: tokens and estimated reported cost, not bill or remaining subscription allowance. Remove account and stop its helpers; login files and usage retained. Successful remove closes current dialog, rename reopens details; updates account list; stale save must not reopen replaced drawer. Error displayed inline.

Parity: MDL-06–12, MDL-25–26.
