# Looking after it

## Updates

Pull a newer image and recreate the stack:

```bash
docker compose pull
docker compose up -d
```

Use `ghcr.io/aicon/strivara:latest` for releases and `:dev` only when you want the development build. Migrations run on container start. Keep the data and postgres mounts so files and the database survive the recreate.

## Backups

Copy at least:

- the postgres volume (or a `pg_dump` of the `strivara` database)
- `backend/data` (activities, media, photos, DEM tiles)
- your `.env` (stored offline; it holds secrets)

Test a restore on a spare host before you need it. Account-level export from the UI is for one user; it does not replace a full instance backup. See [Imports](imports.md).

## Logs

Application logs go to the `backend/logs` mount. Container logs from Compose show startup and health-check failures.

## Common failures

| Symptom | Check |
| --- | --- |
| Login loops or blank API calls | `STRIVARA_HOST` matches the browser origin; `BEHIND_PROXY` if TLS is outside the container |
| Database will not start | `DB_PASSWORD` equals `POSTGRES_PASSWORD`; postgres volume permissions |
| Permission errors on mounts | Host directories owned by UID 1000 (or the `user:` you set) |
| No weather on activities | Activity needs a GPS start; outbound HTTPS to Open-Meteo must work |
| Flat elevation after import | DEM tiles present for that area; `DEM_REGIONS` not set to `none` by mistake |
| Cannot register | Admin closed registration in server settings |

## Health of the stack

Postgres has a Compose health check before the app starts. If the app container restarts in a loop, read its logs for migration or env errors first, then confirm postgres is healthy.
