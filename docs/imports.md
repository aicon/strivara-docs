# Imports

Data can enter Strivara through the UI, background bulk jobs, Strava, Garmin Connect, or a full account archive.

## Manual entry and files

Log an activity by hand, or upload `FIT`, `GPX`, `TCX`, and compressed or ZIP files from the web UI. Status and errors for background processing stay on the import views.

## Bulk import

ZIP archives and per-user server-side import directories are processed in the background. Use that path for large drops instead of clicking through one file at a time.

## Strava

Strivara pulls activities and gear **from** Strava. It does not upload activities back to Strava.

There is also an importer for a full Strava account export archive: activities, bikes, shoes, metadata, and attached photos.

## Garmin Connect

When linked, Garmin Connect sync brings activities, gear, and the health metrics Garmin exposes to that link (for example steps, sleep, and weight or body composition when available).

## Google Health & Health Connect

Strivara supports both **Google Health Cloud Sync** (automatic server-side sync for workouts, GPS routes, steps, sleep, RHR, HRV, SpO2, respiration, skin temperature, and weight/body composition) and two-way workout sync with **Android Health Connect** in Strivara Mobile. See [Google Health & Health Connect](google-health.md) for the step-by-step setup guide.

## Deduplication

Matching activities across sources are detected with source ids, file content, and activity metadata. Concurrent imports of the same work should not create two live rows for one outing. A repeated full-account restore also protects against duplicates.

## Missing metrics

An activity can still be kept when some calculated metrics are missing. The import does not discard the whole outing only because one derived field failed.

## Full account export and restore

Each user can export an account archive (activities, source files and media, gear, profile, and related account data) and restore it later into Strivara. That path is separate from activity-only file imports. Restore uses duplicate protection so a second pass does not double the library.
