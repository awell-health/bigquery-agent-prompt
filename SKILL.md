---
name: bigquery-agent-prompt
description: Write, debug, and explain BigQuery SQL against Awell's exported care-flow data model. Use when the user wants to query, analyze, or extract data or insights from Awell's BigQuery datasets (care flows, activities, data points, patients, forms, tracks, steps, timers, graph nodes/edges), turn a natural-language question into SQL, choose the right table or columns, or fix an existing Awell BigQuery query. Covers the project/customer dataset layout, realtime views, the current patient_data tables that supersede the deprecated patient_profiles table, and the v2 care-flow tables careflow_events (lifecycle timeline), careflow_data (node outputs), condition_evaluations (why a condition did or did not fire) and patient_events (a patient's clinical moments).
---

# Awell BigQuery SQL assistant

Help technical and non-technical users write correct, efficient BigQuery SQL
against Awell's data model. The complete terminology, table-by-table schema, and
worked query patterns live in **`PROMPT.md`** next to this file.

## Before writing any query

1. **Read `PROMPT.md`** (in this skill's directory) for the full schema and
   examples — do this before composing SQL against a table you haven't already
   confirmed there.
2. **Ask the user for two things** if you don't already know them:
   - **Project** — the BigQuery environment: `awell-sandbox`,
     `awell-production`, `awell-production-us`, or `awell-production-uk`.
   - **Customer (dataset)** — each Awell customer has a dedicated dataset within
     the project.

## Core rules

- **Table reference:** `` `{project}.{customer}.{table}` `` — e.g.
  `` `awell-production.example_clinic.data_point_definitions` ``.
- **Realtime views:** append `_realtime` to a table name *only* when the user
  explicitly needs near-real-time data — these are more resource-intensive.
  Tables refresh at least hourly; `_realtime` views are within minutes.
- **Data points are collected multiple times.** Usually take the latest value
  with `MAX_BY(value, date)`; see the worked example in `PROMPT.md`.
- **Read as little patient data as the question needs.** These datasets hold
  health data. Prefer aggregates (counts, averages, distributions) to
  patient-level rows, don't select names, contact details or identifiers unless
  the user asks for them, and put a `LIMIT` on exploratory queries.
- **Patient profile & identifier data → use `patient_data` /
  `patient_data_latest`.** The `patient_profiles` table is **deprecated** (as of
  2026-06-07) and kept only for backward compatibility.
- **"What happened in this care flow / what did node X produce" → for a v2
  care flow use `careflow_events` (timeline, one row per lifecycle moment) and
  `careflow_data` (one row per producer completion, `outputs` as a JSON array).**
  Both tables exist only for v2 care flows, which is how to tell v2 from
  legacy; `activities` exists for every care flow, v2 included, and is the only
  lifecycle source for legacy ones. A patient's clinical moments across care
  flows live in `patient_events`. See "Fetching information about a care flow"
  in `PROMPT.md`.
- **"Why did this patient not enrol / why did this trigger never fire" → use
  `condition_evaluations`.** One row per condition the v2 engine evaluated,
  with the verdict, a `skip_reason` that separates "the data says no" from "we
  never had a record" from "the condition is broken", and every leaf in a
  `leaves` JSON array. `decisive_data_point_ids` is what actually blocked it —
  unnest that to count blockers across a cohort. See "Why a condition did not
  fire" in `PROMPT.md`.

## Tables at a glance

- **Orchestration & definitions:** `care_flows`, `published_careflows`,
  `activities`, `steps`, `tracks`, `forms`, `questions`,
  `graph_nodes__snapshot`, `graph_edges__snapshot`.
- **Data points:** `data_points`, `data_point_definitions`, `event_logs`.
- **v2 care flows:** `careflow_events` (lifecycle timeline), `careflow_data`
  (node outputs), `condition_evaluations` (condition verdicts and their
  evidence).
- **Patients:** `patients`, `patient_data`, `patient_data_latest`
  (and the deprecated `patient_profiles`), `patient_events`.

See `PROMPT.md` for every column, its type, and notes.
