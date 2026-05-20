# Patient detail

The patient detail page is the workhorse of the app — everything you've extracted from a patient's documents lives behind seven tabs across the top.

The header always shows:

- **Patient HN-…** with the human name, gender, and DOB underneath.
- **Add note** — free-text note attached to the patient (saved as a vault markdown).
- **Regenerate summary** / **Regenerate coding** — fire a new AI call (uses the smart hierarchical payload — see `docs/features.md`).

Below the header are the seven tabs.

## Overview tab

Patient-wide deduplicated view of every fact ever extracted:

![Overview tab](images/07-patient-overview.png)

- **Active problems** card — distinct conditions across all encounters. Same diagnosis from three notes collapses to one row, with all evidence text accumulated. Each row shows the ICD-10 code, value, and an **AI suggested** chip until you confirm or reject it.
- **Medications** card — distinct meds with the latest known `action` (`continue` / `start` / `stop`).
- Scroll for further cards: Observations, Procedures, Allergies, Plans.

## Timeline tab

Chronological view of every encounter the patient has ever had:

![Timeline tab](images/08-patient-timeline.png)

Each card shows the encounter type, date/time, department, provider, and counts of attached documents + extracted facts. Click a card to **focus** that encounter (the EMR vs facts and AI output tabs then show data for that encounter).

The icons on the left are colour-coded by encounter type (admission / progress / discharge / etc).

## Encounters tab

Tabular alternative to Timeline — same data, more compact, filterable:

![Encounters tab](images/09-patient-encounters.png)

Use this tab when you have a long-history patient and need to filter / sort.

## Notes tab

Browser for the patient's Obsidian-style vault folder:

![Notes tab](images/10-patient-notes.png)

The vault layout (under `patients/<HN>/` on disk):
- `index.md` — the patient header markdown auto-generated from the latest facts.
- `visits/` — one folder per encounter with `admission_note.md`, `discharge_summary.md`, etc.
- `summaries/` — patient-level summaries (one per run, timestamped).
- `coding/` — encounter-scoped coding (`<eid>/coding.md`) + patient-level coding (`patient-level-<ts>.md`).
- `exports/` — every `/api/export` call is mirrored here.
- `Problems` / `Medications` / `Labs` — derived index pages.

Click any file on the left to view it inline.

## Graph tab

Force-directed graph of the patient's clinical entities:

![Graph tab](images/11-patient-graph.png)

- Node colours: **Patient** (centre), **Encounters**, **Problems**, **Medications**, **Observations**, **Procedures**.
- Edges express derived relationships (e.g. `HAS_PROBLEM`, `PRESCRIBED`, `OBSERVED_IN`).
- Use the filter drawer (top-right) to scope by encounter, fact type, review status, or confidence threshold.
- **Rebuild graph from Postgres** — only appears if the Neo4j graph is empty or out-of-date (e.g. after a manual fact edit).

## EMR vs facts tab

Side-by-side view: raw clinical document on the left, extracted facts on the right.

![EMR vs facts tab — empty state](images/12-patient-emr-vs-facts.png)

To populate, first focus an encounter on the **Timeline** tab, then pick a document from the **Documents** list on the left. The middle panel shows the original EMR text and the right panel lists every fact the extractor pulled — click a fact to highlight its evidence text inside the document, click the check/X to confirm or reject.

## AI output tab

The structured JSON the extractor returned, plus the rendered Summary and Coding cards.

![AI output tab — empty state](images/13-patient-ai-output.png)

Empty by default. To populate: focus an encounter on **Timeline**, then pick a document on **EMR vs facts**. The AI output panel then shows:
- the raw `ai_outputs.raw_response` JSON
- the decoded extraction result
- the latest patient-level Summary (markdown)
- the latest patient-level Coding (primary diagnosis + ICD-10 / SNOMED candidates + warnings)

> Next: [[Config|Config]]
