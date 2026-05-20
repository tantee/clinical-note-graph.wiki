# Getting started

When you load the app for the first time (default URL: `http://localhost`) you land on the **Patients** view.

![Patient list](images/01-patient-list.png)

## Top bar — common to every page

From left to right:

| Element | What it does |
|---|---|
| `Clinical Note Graph` logo + `AI-assisted · review required` chip | Reminds you that every AI output needs human verification. |
| Global **Search patients…** box | Vector search across patient notes and facts. Type to see live matches; click one to jump straight into that patient. |
| `Patients` / `Ingest` / `Config` / `Debug` / `Vector` / `API` tabs | Primary navigation. The current page is highlighted. |
| Clock-icon button (rightmost) | **Active jobs** popover — see [[Ingest|Ingest#background-jobs]]. |
| Moon / sun toggle | Light / dark theme. |

## Patient list

The body of the **Patients** page is a paged data table. Each row shows:

- **Patient ID** (the hospital number — the canonical identifier the app uses internally)
- **Name** (optional; some rows are HN-only)
- **Gender** chip (colour-coded)
- **Birth date**
- **Updated** (when this patient row last changed)

Two ways to find a patient:

1. **Right-side filter** — the `Search patientId or name` input. ILIKE-style server-side filter; instant.
2. **Click `View patient`** on the row, or click the chevron to expand inline details.

## Adding a new patient

There is no dedicated "Create patient" form — patients are created **implicitly** when you ingest their first EMR document. Click the blue **Ingest EMR** button (top right of the patient list) to jump to the ingest flow.

> Next: [[Ingesting an EMR document|Ingest]]
