# Ingesting an EMR document

The Ingest page is where you paste a clinical note (text, JSON, or a FHIR bundle) and queue it for AI extraction + graph build.

![Ingest form — empty](images/03-ingest-empty.png)

## The form

| Section | Fields |
|---|---|
| **Patient** | Patient ID *(required)*, Name *(optional)*, Gender, Birth date. If the Patient ID matches an existing patient, the row is updated; otherwise a new patient is created. |
| **Encounter** | Encounter ID (optional, auto-generated if blank), Type (`admission`, `progress_note`, `discharge_summary`, …), Date/time (ISO-8601), Department, Provider. |
| **Source** | Format (`text` / `markdown` / `fhir`), Source document ID, Version, Source system, Idempotency key (the same key + version is treated as a duplicate and skipped). |
| **Content** | The body of the note. Drag-and-drop a `.txt` / `.md` / `.json` file, paste, or type. |

### Load sample

Don't have an EMR handy? Click **Load sample** at the bottom of the form to populate the Content textarea (and a synthetic patient header) from a few canned examples:

- Admission note
- Progress note
- Discharge summary
- FHIR bundle

![Ingest form — sample loaded](images/04-ingest-filled.png)

## Submit & confirmation dialog

Click **Submit**. The work runs in the background — a confirmation dialog pops up immediately with the **Job ID**:

![Confirmation dialog after submit](images/05-ingest-confirmation-dialog.png)

The dialog gives you three things:

1. The **Job ID** with a copy-button — paste it into Debug → AI calls (filter by `q` field) to trace every model call the job makes.
2. Chips identifying the **Patient** and **Type** of work being queued (`EMR ingest` here; the same dialog is reused for `Patient summary`, `Patient coding`, `Encounter summary`, `Encounter coding`).
3. Two CTAs: **Open patient** (jumps into the patient detail page so you can watch progress live) or **Back to patients** (default — for batch workflows).

## Background jobs

The clock icon at the top right of every page is the **Active jobs** popover:

![Jobs popover with recently failed jobs](images/06-jobs-popover.png)

- **Active jobs** count badge — present only when the queue has something running (warning colour) or zero jobs (no badge).
- **Recently failed** section — failures from the last hour with a **Re-queue** button so you can retry without leaving the page. Re-queue resets attempts to 0.
- **View all** — jumps to Debug → Jobs (see [[Debug|Debug#jobs-tab]]).

Smart polling: the popover refreshes every 5 s while open or when jobs are running, every 30 s while closed and idle, and stops polling entirely after 60 s of inactivity (wakes back up when you click the icon).

> Next: [[Patient detail|Patient-Detail]]
