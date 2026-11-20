# Runtime

Runtime settings belong to the operator of the instance. Most live in `.env` or in the admin server-settings UI after the first start.

## Public host and proxy

| Variable | Meaning |
| --- | --- |
| `STRIVARA_HOST` | Origin browsers use, with scheme, no trailing slash |
| `BEHIND_PROXY` | Set `true` when TLS terminates on a reverse proxy |
| `TZ` | Display timezone for stored instants |

Wrong `STRIVARA_HOST` breaks cookies, OAuth return URLs, and signed asset links.

## Secrets

| Variable | Meaning |
| --- | --- |
| `SECRET_KEY` | Session and token signing |
| `FERNET_KEY` | Encryption for stored secrets |
| `DB_PASSWORD` / `POSTGRES_PASSWORD` | Must match each other |

Rotate only when you intend to invalidate sessions or re-encrypt. Keep `.env` off the public tree.

## Sessions

`REFRESH_TOKEN_EXPIRE_DAYS` defaults to `30`. Access tokens stay in browser memory; refresh uses an HTTP-only cookie. See [Accounts](accounts.md).

## Mail

SMTP is optional. Without it, local password login still works, but email verification and password-reset mail do not. Configure SMTP in server settings when you need those flows.

## Elevation tiles

`DEM_REGIONS` controls which SRTM packs download on start:

- unset or `hungary` — default Hungary pack (28 tiles)
- `central-europe` — larger surrounding set
- `none` — create the DEM directory and download nothing

Tiles land under the backend data mount. Activities outside the downloaded area keep GPS elevation unless you add more regions later.

## Maps

Public tile URL and attribution for Leaflet come from server settings. Change them if you run your own tile endpoint; the default OpenStreetMap-style tiles are fine for many private installs.

## Version label

The footer shows the running image version (`API_VERSION` inside the container). The `dev` image reports `dev`; release images report their tag.
