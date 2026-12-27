# Strivara

Strivara is a self-hosted fitness and health log. You run the server yourself. Each person keeps workouts, GPS tracks, gear, and daily health readings on that instance.

This repository is the handbook for **Strivara Server**: the API, the web UI, imports, and the database. Native recording on a phone is the separate **Strivara Mobile** app, which signs in to your server and can upload activities to it.

Strivara builds on [Endurain](https://github.com/joaovitoriasilva/endurain). Endurain’s sync path has long centered on Garmin Connect. Strivara keeps that foundation and aims to stay useful when training data arrives from more than one brand. Garmin Connect and Strava imports work today. Strava remains useful for many athletes, but newer API terms make third-party access harder and often paid; hosting Strivara is one way to keep your own history without depending only on that platform. **Google Health Cloud Sync** (automatic server-side sync for workouts and daily health metrics) and **Android Health Connect** in Strivara Mobile (two-way workout sync on your phone) are both available; see [Google Health & Health Connect](google-health.md) for setup.

Image: `ghcr.io/aicon/strivara`. Default tag for a stable install is `latest`. Day-to-day testing often uses `dev`.

## Where to go

- [Install](install.md) covers Compose, the data folders, and the first start.
- [Activities](activities.md) covers the feed, calendar, maps, replay, weather, and elevation cleanup.
- [Health](health.md) covers blood pressure, steps, sleep, weight, and the other daily logs.
- [Imports](imports.md) covers file upload, Strava, Garmin, and full-account export or restore.
- [Google Health](google-health.md) covers step-by-step setup for Google Health Cloud Sync and Android Health Connect.
- [Runtime](runtime.md) covers settings that belong to the operator, not to one account.
- [Accounts](accounts.md) covers sign-in, 2FA, SSO, API keys, and privacy.
- [Looking after it](care.md) covers updates, backups, and common failures.

## License

Strivara is free software under the GNU Affero General Public License, version 3. The license text is the `LICENSE` file in the [strivara](https://github.com/aicon/strivara) application repository.

Strivara is an independent project. It is not affiliated with, endorsed by, or maintained by Endurain. Upstream copyright notices stay in the source tree where the license requires them.
