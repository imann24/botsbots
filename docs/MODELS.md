# Model catalog

Reviewed December 20, 2026 against the [live Gateway catalog](https://ai-gateway.vercel.sh/v1/models) and [Vercel's model directory](https://vercel.com/ai-gateway/models).

| Provider | Small / economical | Mid tier |
|---|---|---|
| OpenAI | GPT-6 Luna | GPT-6.1 Terra |
| Anthropic | Claude Haiku 5.5 | Claude Sonnet 5.5 |
| Google | Gemini 3.5 Flash Lite | Gemini 3.8 Flash, Gemini 4 Hydrogen, Gemini Helium |
| Meta | Muse Ember, Muse Ember 1.1 | — |
| Mistral | Ministral 14B, Mistral 5 Nano, Mistral 5 Flash | Mistral Medium 3.5 |
| DeepSeek | V4.1 Flash (1017 and 1214 revisions) | — |
| Alibaba | Qwen 3.8 Flash, Qwen 4 35B A3B | — |
| Amazon | Nova 2 Lite | — |
| MiniMax | M3.1 Flash | — |

Small/mid labels describe relative product and spending tiers, not parameter counts. Providers do not consistently disclose sizes. Grok, flagship tiers, batch-only models, image/audio generation, and premium fast routes are excluded.

Defaults: GPT-6 Luna, Claude Haiku 5.5, Gemini 3.5 Flash Lite. These replace older GPT-4.1 / Gemini 3.1 defaults. Meta's Ember replaces Llama 3.3; Nova 2 Lite replaces Nova Micro; Ministral 14B replaces the old Mistral Small alias; DeepSeek uses the October V4.1 revision.

December 2026 additions: Gemini Helium (Hydrogen's successor, priced like Hydrogen, so mid tier), Muse Ember 1.1, Mistral 5 Nano and Flash (preview, always reason), DeepSeek V4.1 Flash 1214, and Qwen 4 35B A3B. The models they succeed stay enabled. Helium and Mistral 5 get the same 4,096-token thinking headroom as Hydrogen, because they cannot turn reasoning off. Mistral 5 rejects reasoning "none", so it is sent "low", its lowest accepted level.

The server refreshes current pricing every five minutes and refuses to start a model call without a valid current price. The UI shows input/output dollars per million tokens. The curated allowlist lives in `src/lib/models.ts`; adding a new model requires an intentional code change. Existing rooms retain their configured model IDs until explicitly edited.
