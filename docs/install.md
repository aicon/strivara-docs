# Install

Strivara Server runs as a container next to PostgreSQL. Activity files, profile photos, logs, and terrain tiles live on host mounts so an image update does not wipe them.

## Compose

Clone the application repository, then copy the example files:

```bash
git clone https://github.com/aicon/strivara.git
cd strivara
cp docker-compose.yml.example docker-compose.yml
cp .env.example .env
```

Edit `.env` before the first start. Replace at least:

| Variable | Role |
| --- | --- |
| `DB_PASSWORD` | Password the app uses for PostgreSQL |
| `POSTGRES_PASSWORD` | Password PostgreSQL itself expects |
| `SECRET_KEY` | Signs sessions and related tokens |
| `FERNET_KEY` | Encrypts stored secrets |
| `STRIVARA_HOST` | Public origin people use to open the site, including `http://` or `https://` |
| `TZ` | Clock used when a stored instant is shown |

`DB_PASSWORD` and `POSTGRES_PASSWORD` must match. Generate long random values for `SECRET_KEY` and `FERNET_KEY`; do not leave the example placeholders.

Default host path for mounts is `/var/opt/strivara`. Override it with `LOCAL_PATH` if you prefer another directory. On Linux, create the folders and give them to UID 1000 before the first start (the container runs as a non-root user):

```bash
sudo mkdir -p /var/opt/strivara/backend/data /var/opt/strivara/backend/logs /var/opt/strivara/postgres
sudo chown -R 1000:1000 /var/opt/strivara
```

Start:

```bash
docker compose up -d
```

Open `http://localhost:8080` on the machine itself, or the hostname you put in `STRIVARA_HOST`. Create the first account. Registration can be closed later from server settings; see [Accounts](accounts.md).

Pull `ghcr.io/aicon/strivara:latest` for a normal install. Use `:dev` only when you intend to follow the development image.

## A public address

For an internet-facing host, put HTTPS in front with a reverse proxy, then set:

```env
STRIVARA_HOST=https://strivara.example
BEHIND_PROXY=true
```

`STRIVARA_HOST` is the origin the browser and OAuth redirects trust. A wrong value breaks login cookies and external provider returns.

## What gets stored on the host

| Mount | Contents |
| --- | --- |
| `backend/data` | Activity files, media, user photos, server images, DEM tiles |
| `backend/logs` | Application logs |
| `postgres` | Database files |

Keep these directories in your backup set. See [Looking after it](care.md).

## Next

After the UI loads, configure SMTP only if you want email verification and password reset. Connect Garmin or Strava when you are ready to import; see [Imports](imports.md). Elevation tiles for Hungary download on first start unless you change `DEM_REGIONS`; see [Runtime](runtime.md).
