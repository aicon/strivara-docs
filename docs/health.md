# Health

Health pages keep daily trends: chronological lists, charts, and goals or manual entry where the metric supports them.

## Blood pressure

Cuff readings store systolic, diastolic, pulse, optional weight, an arrhythmia flag, and the measurement time. Strivara classifies the reading with age-banded informational categories (low, normal, elevated, high). The chart keeps coloured systolic bands and a diastolic limit line; the lines themselves are not filled underneath.

You can log a reading in the UI. External tools can create, update, or delete readings with an API key that has the `health:write` scope and an optional external id (for example OmroLog sync). See [Accounts](accounts.md).

## Steps

Daily steps combine manual entries, Garmin or Google Health sync totals when present, and steps taken from eligible foot activities (walking, running, and similar). A day already covered by a manual, Garmin, or Google Health total is not doubled from activities. Deleting the activity removes that contribution.

## Sleep and recovery

Sleep duration, sleep stages, resting heart rate, HRV, SpO2, respiration rate, and skin temperature can come from import sources such as Garmin or Google Health when available. See [Google Health & Health Connect](google-health.md) for setup details.

## Weight and body composition

Weight can be entered manually or imported from Garmin or Google Health. Body fat percentage, BMI, and muscle mass appear when the source provides them.

## Other logs

Fasting sessions, water intake, and bowel-movement logs sit beside the metrics above. Each has its own list and entry form.

## Goals

Personal targets for supported health metrics are set under the user’s goals settings and shown on the health views when configured.
