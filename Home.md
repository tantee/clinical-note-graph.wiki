# Clinical Note Graph — User Manual

A short, screenshot-driven walkthrough of the app. Each page targets one screen or workflow; click around in the order below if you're seeing it for the first time.

> **Prototype — not for clinical use.** Every screenshot in this manual was captured against a synthetic demo patient (`HN-DEMO-1`); no real patient data is shown.

## Pages

1. [[Getting started|Getting-Started]] — landing page, top navigation, the patient list
2. [[Ingesting an EMR document|Ingest]] — paste a note, queue it, watch the job
3. [[Patient detail|Patient-Detail]] — Overview, Timeline, Encounters, Notes, Graph, EMR vs facts, AI output
4. [[Config|Config]] — AI provider, pricing, export profiles
5. [[Debug|Debug]] — token spend, AI call log, background jobs

## Where else to look

- `README.md` in the repo — install + run the stack locally.
- `docs/features.md` — full feature reference (slightly more terse than this manual; covers every option).
- `docs/api.md` — HTTP endpoint cheat sheet.
- `docs/compliance.md` — de-identification + audit-trail notes.
- `docs/deployment.md` — production deployment with Caddy + HTTPS.

## Reporting issues

Open an issue at <https://github.com/tantee/clinical-note-graph/issues> with the page name, what you did, and what you expected.
