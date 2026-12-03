# Individual agent prompts dialog

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Status: **reviewed static inventory; accepted for this audit section**. Runtime verification remains pending. Paths are relative to `src/decompnet/app/static/`.

Sources: js/prompt-settings.js.

Entry from session Prompts link; title Prompts · session label. Uses shared form documented in [GLOBAL_PROMPTS](GLOBAL_PROMPTS.md). Each field inherits global defaults when unchecked, Custom override when checked, disabled inherited textarea; placeholders or literal-instructions guidance. Save prompts, Preview, Use global defaults (saves empty overrides), Close. Preview contains APP INSTRUCTIONS and INITIAL PROMPT with project/continuation context. Changes apply next session. App instructions are not CLI provider internal system prompt. Loading/saving/error log, disabled actions while pending, preserve expanded sections; success toast and reload. Backend supplies field labels, keys, values and placeholders; exact dynamic fields to verify in API audit.

Parity: MCP-02–06, MCP-21–22.
