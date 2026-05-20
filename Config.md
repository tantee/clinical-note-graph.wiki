# Config

`/config` is where you point the app at an AI provider, set per-model pricing, and define export profiles. Every change is written to the `app_config` table and merged over environment defaults — **no restart required**.

## AI provider + coding standards

![AI provider + Coding standards cards](images/14-config.png)

### AI provider card (left)

- **Provider** — pick a preset (`openai`, `openrouter`, `groq`, `vllm`, …) or `openai` for any OpenAI-compatible endpoint.
- **API base URL** — e.g. `https://openrouter.ai/api/v1`.
- **API key** — write-only. The current value is shown masked (`***last-4-chars`); leave blank to keep the existing key.
- **Default chat model** — the model used for any chat task that doesn't have a per-task override below.
- **Model — EMR extract / Summary / Coding suggest / Embedding** — per-task overrides. Use a stronger model for **EMR extract** (it handles severity, temporality, inter-fact relationships); a cheaper model for **Summary** is usually fine.
- **Quick setup** (top-right) — one-click presets that fill the provider URL + recommended models for OpenRouter / OpenAI / Groq.

### Coding standards & storage card (right)

- Toggle the coding systems the app should normalise to. Disabled systems still get persisted in the raw response but won't be requested or surfaced.
- **Markdown vault path** — where the per-patient `patients/<HN>/` folder lives (bind-mounted at `/data/vault` by default).

Click **Save changes** to persist.

## Model pricing + Export profiles

Scroll down for the pricing table and the export-profile editor:

![Model pricing + Export profiles](images/15-config-pricing-profiles.png)

### Model pricing

One row per model. Columns: `Prompt $/1M tokens`, `Completion $/1M`, `Embedding $/1M`, source (`seed`, `openrouter`, `manual`). The Debug page uses these rates to compute cost on every AI call.

- **Refresh from OpenRouter** (button, not shown) — pulls current rates for every model present.
- **Edit** / **Delete** per row for hand-tuning.
- Models without a pricing row record NULL cost and appear as `?` in the Debug breakdown.

### Export profiles

Profiles drive the `custom` branch of `POST /api/export`. The screenshot shows the auto-seeded **Default Summary** profile. Click **+ New profile** to define a new one.

The config blob shape is documented in detail at [`docs/features.md` → Configuring export profiles](https://github.com/tantee/clinical-note-graph/blob/main/docs/features.md#configuring-export-profiles) — including the available `fields`, `format` values, and a worked curl example.

> Next: [[Debug|Debug]]
