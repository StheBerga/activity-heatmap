# Intervals.icu activity-summary JSON experiment

## Goal

Evaluate replacing the FIT download + FITfileR parsing path with the
Intervals.icu activity-summary endpoint:

`GET /api/v1/athlete/0/activities?oldest=YYYY-MM-DD&newest=YYYY-MM-DD&limit=...`

The endpoint returns one JSON object per activity. The fields needed for the
current heatmap are:

- `id`: stable activity identifier for deduplication
- `start_date_local`: local activity start timestamp
- `type`: activity type (informational; do not filter activities)
- `moving_time`: duration in seconds

## Proposed experimental pipeline

1. Keep the existing FIT implementation unchanged on `main`.
2. Fetch activity-summary JSON for the same rolling date window, starting
   after the latest date in the historical CSV.
3. Validate every activity record and normalize it to the existing internal
   activity contract: local calendar date + duration in seconds.
4. Combine API activities with the historical CSV, then pass the combined
   activity-level CSV through the existing R daily aggregation and JSON export.
5. Keep the current daily JSON schema and SVG rendering unchanged initially.
6. Retain the raw activity-summary JSON only in temporary/private storage; never
   commit activity-level records to this public repository.

## Critical equivalence check

The current heatmap uses Garmin FIT session `total_timer_time` (seconds).
The API exposes `moving_time` (seconds), but matching units and similar names
do not prove identical semantics. Before replacing FIT in production, compare
both values for a representative set of activities, including paused and
multi-session activities. Quantify exact matches and differences, and inspect
whether the API value is available for manual activities and non-FIT uploads.

If the API's `moving_time` differs materially, decide explicitly whether to
adopt Intervals.icu's moving-time definition or retain FIT as the canonical
source. Do not silently change the metric.

## Potential benefits of retaining the API JSON

The activity-level records can support future private analyses without parsing
FIT files, for example activity-type breakdowns, distance/elevation summaries,
training-load trends, and per-activity metadata. Time-series streams are a
separate endpoint and should not be downloaded unless a future feature needs
them.

## Acceptance criteria

- API pagination/limits are handled without silently truncating the date range.
- All activity types are included, including activities with no original FIT.
- Duplicate activity IDs are removed.
- Missing, null, zero, negative, or malformed durations fail safely or are
  handled by an explicit documented rule; they are never silently converted
  into plausible values.
- Europe/Rome local dates match the current pipeline's calendar assignment.
- Historical CSV overlap is prevented.
- Daily totals and the existing versioned JSON contract remain unchanged when
  supplied with equivalent activity records.
- Automated tests cover normalization, validation, deduplication, date-window
  handling, and aggregation.
- A real-data comparison against FIT is completed before enabling this path in
  the scheduled production workflow.
