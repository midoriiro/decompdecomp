# API endpoint management

Baseline: `c01ee8ab3a0743258765d9c5e98118643ab9cd3b` (main). Paths are relative to `src/decompnet/app/static/`.

Sources: js/pages.js (renderAgentsPage); js/agents.js (endpointFields, wireEndpointFields, endpointData, renderLauncher).

Models with an API key disclosure, saved endpoint count. Card header name, model and host; new card A new endpoint. Full form: Provider (backend presets), Model, API address, password API key (saved-key placeholder, autocomplete off), Name, Context size (tokens, automatic placeholder), Sessions at once (no limit placeholder). Provider change fills model/address preset. Key stays local and sent to configured address only (UI explanation). Context/concurrency guidance for local servers. Add/Save, Forget the key only if saved key, Remove existing, Cancel new when others exist. New form initially visible if no endpoints, otherwise Add an endpoint; successful changes refresh page and toast; failure toast.

Launcher compact form has only first four fields, saves new endpoint before launch. See [AGENT_LAUNCHER](AGENT_LAUNCHER.md). Presets supplied by backend; global new endpoint starts on Custom, compact launcher starts on DeepSeek.

Parity: MDL-13–24, MDL-28, LCH-14–18.

## Existing provider presets
Source: src/decompnet/agents/api.py:23–34 (repository-relative). Values are from this revision, not a current provider model catalogue.

| Provider key / label | Default model | Base URL | Key expected |
| --- | --- | --- | --- |
| deepseek / DeepSeek | deepseek-chat | https://api.deepseek.com/v1 | yes |
| openrouter / OpenRouter | deepseek/deepseek-chat | https://openrouter.ai/api/v1 | yes |
| ollama / Ollama (local) | qwen3-coder | http://127.0.0.1:11434/v1 | no |
| lmstudio / LM Studio (local) | local-model | http://127.0.0.1:1234/v1 | no |
| llamacpp / llama.cpp (local) | local | http://127.0.0.1:8080/v1 | no |
| openai / OpenAI | gpt-5 | https://api.openai.com/v1 | yes |
| anthropic / Anthropic | claude-opus-5-5 | https://api.anthropic.com/v1 | yes |
| custom / Custom | empty | empty | yes |

Provider change overwrites model/address with preset values; fields remain editable. Key expected is backend preset metadata, not a claim that the form requires a nonempty key.
Additional parity: MDL-29.
