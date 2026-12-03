# Global agent prompts

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Status: **reviewed static inventory; accepted for this audit section**. Runtime verification remains pending. Paths are relative to `src/decompnet/app/static/`.

Sources: index.html (globalPromptSettings, globalPromptLog); js/prompt-settings.js.

Global defaults for new sessions; project instructions, guides and continuation context appended to initial prompt. Disclosure summary Built-in defaults or number of custom overrides. One disclosure per backend field, label and status Built-in default / Custom override; Use a custom override checkbox controls 12-row textarea (spellcheck off). Placeholder list, literal braces escaping or literal app instructions hint. Preserve open disclosures on reload. Save prompts, Preview, Restore built-in defaults (save empty overrides); preview shows APP INSTRUCTIONS and INITIAL PROMPT TEMPLATES. Busy actions disabled, log errors, success toast/reload. Individual variant [AGENT_PROMPTS](AGENT_PROMPTS.md). Backend field enumeration deferred to API audit.

Parity: MCP-01, MCP-05–06, MCP-21–22.
