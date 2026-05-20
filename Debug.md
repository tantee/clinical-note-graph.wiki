# Debug

`/debug` is the operational dashboard — token spend, AI call log, and the background-job timeline.

## Overview tab (KPIs)

![Debug — KPIs + Spend by day + By model](images/16-debug-kpis.png)

Four KPI cards at the top (filterable by **Range** in the top-right):

- **Total spend** — sum of `cost_usd` across every AI call in the range.
- **AI calls** — total count.
- **Avg latency** — wall-clock ms averaged across all calls.
- **Failures** — count of rows with a non-null `error`.

Below:

- **Spend by day** — stacked bar chart broken down by call type (`extract` / `summary` / `coding` / `embed`). Easy to spot a runaway day.
- **By model** — pivoted by model: calls, prompt tokens, cost. Sorted by cost descending.

## AI calls tab

Virtualised log of every individual AI call — one row per `ai_outputs` entry:

![Debug — AI calls log](images/17-debug-ai-calls.png)

Filters:
- **Search error / model** — free-text filter on `error` and `model` columns.
- **Status** — `ok` / `failed`.
- **Range** (top-right) — same as Overview.

Columns: Time, Type (`extract` / `summary` / `coding` / `embed` / `rag`), Model, Prompt tokens, Completion tokens, Latency, Cost, Status. Click a row to open the full raw model response in a side drawer.

**CSV** (top-right) — streamed CSV export of the filtered log; handy for spreadsheet review.

## Jobs tab

Every background job that's been queued:

![Debug — Jobs log](images/18-debug-jobs.png)

Columns: Created, Type (`emr_ingest` / `patient_summary` / `patient_coding` / `encounter_summary` / `encounter_coding`), Patient, Status (`pending` / `running` / `completed` / `failed`), Attempts.

- **Re-queue** button on `failed` rows resets attempts to 0 and re-queues. Same affordance as the in-popover Re-queue (see [[Ingest|Ingest#background-jobs]]).
- Click a row to see the job's `progress` dict (per-stage breakdown — handy for diagnosing where a long ingest got stuck).

> The auth on every Debug endpoint is the same `X-API-Key` middleware as `/api/config` and `/api/emr`.
