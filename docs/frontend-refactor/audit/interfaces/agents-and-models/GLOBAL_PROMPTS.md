# Global agent prompts

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: index.html (globalPromptSettings, globalPromptLog); js/prompt-settings.js.

Global defaults for new sessions; project instructions, guides and continuation context appended to initial prompt. Disclosure summary Built-in defaults or number of custom overrides. One disclosure per backend field, label and status Built-in default / Custom override; Use a custom override checkbox controls 12-row textarea (spellcheck off). Placeholder list, literal braces escaping or literal app instructions hint. Preserve open disclosures on reload. Save prompts, Preview, Restore built-in defaults (save empty overrides); preview shows APP INSTRUCTIONS and INITIAL PROMPT TEMPLATES. Busy actions disabled, log errors, success toast/reload. Individual variant [AGENT_PROMPTS](AGENT_PROMPTS.md). 

Parity: MCP-01, MCP-05–06, MCP-21–22.

## Existing fields
Source: src/decompnet/app/prompt_settings.py:8–36,76–88 (repository-relative).

| Key | Label | Placeholders |
| --- | --- | --- |
| initial_rom | Initial prompt — ROM work | title, count, budget, compiler_guide |
| initial_project | Initial prompt — imported projects | title, count, budget, what, guides |
| initial_readable | Initial prompt — polishing | title, count, names |
| instructions | App instructions | None; literal text |

Global form displays all four. Server validates text at most 100,000 characters per field; template fields reject unknown placeholders, format specifiers and conversions. Literal braces escaped with doubled braces for templates; literal instructions not formatted. Invalid saved overrides fall back per field with log warning. Individual dialog displays only task-appropriate initial prompt and instructions.

Additional parity: MCP-29–30.
