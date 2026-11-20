# Activities

The home screen shows your feed and a month calendar. The calendar marks days that have activities by sport and opens the matching activity. The feed loads ten activities per page, skips duplicate rows, and keeps cards light so the gallery for each activity is not fetched until you open it.

## List and detail

The activity list is searchable and filterable. Summaries can cover a week or a month.

An activity page can show:

- Interactive map and metric charts
- Laps or splits, workout steps, and strength sets when present
- Photo gallery and gear assignment
- Start city and country when geocoding succeeded
- Links back to Strava or Garmin when the row came from those sources
- Recording device name when the FIT, TCX, or GPX file carried one

Summary cards adapt to the sport. Moving time, distance, pace or speed, elevation, heart rate, calories, power, and step count for foot sports appear only when the value exists and is not hidden by privacy settings.

## Route replay

When a track has GPS points, playback can run on the map: play and pause, a timeline scrubber, speed steps, and place names along the route. Chart hover and the map cursor stay in step. A tilted camera view is available during playback. That tilt is a camera angle only; it is not a 3D terrain mesh.

## Weather

If an activity has a GPS start, Strivara looks up the hour at that place and time through Open-Meteo in the background. Condition, temperature, humidity, and wind are stored on the activity when the lookup succeeds.

## Elevation

GPS elevation often spikes or drifts on flat ground. When local SRTM tiles are present, Strivara can replace suspect elevation with DEM values. On first start the image bootstraps the Hungary pack (28 tiles) unless you change or disable that; see [Runtime](runtime.md).

## Downloads

The owner can download the preserved original FIT, TCX, or GPX file. If the original is missing, Strivara can build a GPX from the stored GPS and sensor streams.

## Visibility

An activity can be private, followers-only, or public, subject to what the server admin allows. Individual fields on shared views can be hidden: start time, map and location, heart rate, power, elevation, pace, laps, workout steps, and gear. That is field-level hiding, not a privacy radius on the map.
