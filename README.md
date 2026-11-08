# quadlet-linkding

Quadlet setup for [linkding](https://github.com/sissbruecker/linkding) — a minimal, self-hosted bookmark manager (`ghcr.io/sissbruecker/linkding`).

This project was created with the help of Claude Code and https://github.com/mkoester/quadlet-my-guidelines/blob/main/new_quadlet_with_ai_assistance.md.

## Files in this repo

| File | Description |
|---|---|
| `linkding.container` | Quadlet unit file |
| `linkding.env` | Default environment variables |
| `linkding.override.env.template` | Template for local overrides (CSRF origin, superuser credentials) |
| `linkding-backup.service` | Systemd service: SQLite snapshot of the database |
| `linkding-backup.timer` | Systemd timer: triggers the backup daily |

## Setup

```sh
# 1. Create service user (regular user, home in /var/lib)
sudo useradd -m -d /var/lib/linkding -s /usr/sbin/nologin linkding

REPO_URL=https://github.com/mkoester/quadlet-linkding.git
REPO=~linkding/quadlet-linkding
```

```sh
# 2. Enable linger
sudo loginctl enable-linger linkding

# 3. Clone this repo into the service user's home
sudo -u linkding git clone $REPO_URL $REPO

# 4. Create quadlet and data directories
sudo -u linkding mkdir -p ~linkding/.config/containers/systemd
sudo -u linkding mkdir -p ~linkding/data

# 5. Create .override.env from template and fill in required values
sudo -u linkding cp $REPO/linkding.override.env.template $REPO/linkding.override.env
sudo -u linkding nano $REPO/linkding.override.env

# 6. Symlink all quadlet files from the repo
sudo -u linkding ln -s $REPO/linkding.container ~linkding/.config/containers/systemd/linkding.container
sudo -u linkding ln -s $REPO/linkding.env ~linkding/.config/containers/systemd/linkding.env
sudo -u linkding ln -s $REPO/linkding.override.env ~linkding/.config/containers/systemd/linkding.override.env

# 7. Reload and start
sudo -u linkding XDG_RUNTIME_DIR=/run/user/$(id -u linkding) systemctl --user daemon-reload
sudo -u linkding XDG_RUNTIME_DIR=/run/user/$(id -u linkding) systemctl --user start linkding

# 8. Verify
sudo -u linkding XDG_RUNTIME_DIR=/run/user/$(id -u linkding) systemctl --user status linkding
```

After it is up, log in at the reverse-proxied URL with the superuser credentials from the override file.

## Configuration

### Environment variables

`linkding.env` contains the defaults:

| Variable | Default | Description |
|---|---|---|
| `LD_SERVER_PORT` | `9090` | HTTP port the uWSGI server listens on inside the container |
| `LD_DB_ENGINE` | `sqlite` | Database engine (`sqlite` or `postgres`) |
| `LD_DISABLE_BACKGROUND_TASKS` | `False` | Disable background tasks (e.g. Internet Archive snapshots) |
| `LD_DISABLE_URL_VALIDATION` | `False` | Disable URL validation for bookmarks |
| `LD_LOG_X_FORWARDED_FOR` | `True` | Log the real client IP from the reverse proxy |

`linkding.override.env` (created from template) must set:

| Variable | Description |
|---|---|
| `LD_CSRF_TRUSTED_ORIGINS` | Public HTTPS origin(s), e.g. `https://links.example.com` — **required** behind a reverse proxy, otherwise logins fail with HTTP 403 |
| `LD_SUPERUSER_NAME` | Username of the initial admin user (created on first start) |
| `LD_SUPERUSER_PASSWORD` | Password for the initial admin user |

Generate a strong superuser password (not stored in shell history):

```sh
tr -dc 'A-Za-z0-9' </dev/urandom | head -c 32; echo
```

To apply changes after editing the override file:

```sh
sudo -u linkding nano ~linkding/quadlet-linkding/linkding.override.env
sudo -u linkding XDG_RUNTIME_DIR=/run/user/$(id -u linkding) systemctl --user restart linkding
```

> The superuser is only created if it does not already exist. To change an existing user's password later, use the Django admin or `manage.py`:
> ```sh
> sudo -u linkding XDG_RUNTIME_DIR=/run/user/$(id -u linkding) \
>   podman exec -it systemd-linkding python manage.py changepassword <username>
> ```

## Reverse proxy (Caddy)

Add a site block to your Caddyfile:

```
links.example.com {
    reverse_proxy localhost:9090
}
```

After editing the Caddyfile, reload Caddy:

```sh
sudo systemctl reload caddy
```

Make sure the same hostname is listed in `LD_CSRF_TRUSTED_ORIGINS` (with the `https://` scheme).

## Backup

linkding stores everything under `/etc/linkding/data` inside the container (`~linkding/data/` on the host): the SQLite database `db.sqlite3` plus the `favicons`, `previews` and bookmark archive assets. The backup service snapshots the database; the asset directories can be picked up by a separate file-level backup if desired. See the [general backup setup](https://github.com/mkoester/quadlet-my-guidelines#backup) for the one-time server-wide setup.

The backup service uses `sqlite3 .backup` for a consistent online snapshot that correctly handles WAL files.

```sh
# 1. Install sqlite3 on the host if not already present
which sqlite3 || sudo apt-get install -y sqlite3

# 2. Create backup staging directory (owned by linkding, readable by backup-readers group)
sudo mkdir -p /var/backups/linkding
sudo chown linkding:backup-readers /var/backups/linkding
sudo chmod 2750 /var/backups/linkding
sudo setfacl -R -m g:backup-readers:rX,d:g:backup-readers:rX /var/backups/linkding

# 3. Symlink the backup service and timer from the repo
sudo -u linkding mkdir -p ~linkding/.config/systemd/user
sudo -u linkding ln -s $REPO/linkding-backup.service ~linkding/.config/systemd/user/linkding-backup.service
sudo -u linkding ln -s $REPO/linkding-backup.timer ~linkding/.config/systemd/user/linkding-backup.timer

# 4. Enable and start the timer
sudo -u linkding XDG_RUNTIME_DIR=/run/user/$(id -u linkding) systemctl --user daemon-reload
sudo -u linkding XDG_RUNTIME_DIR=/run/user/$(id -u linkding) systemctl --user enable --now linkding-backup.timer
```

### On the remote (backup) machine

```sh
rsync -az backupuser@linkding-host:/var/backups/linkding/ /path/to/local/backup/linkding/
```

## Notes

- Port `9090` is bound to `127.0.0.1` only — Caddy handles TLS termination.
- All persistent data is stored at `~linkding/data/` on the host.
- The image sets no `USER`, so it runs as root (UID 0). In rootless Podman this maps to the `linkding` service user on the host, so no `UserNS=keep-id` is required.
- For bookmark previews / single-file HTML archives you can switch `Image=` to the `ghcr.io/sissbruecker/linkding:latest-plus` variant (bundles Chromium) and set `LD_ENABLE_SNAPSHOTS=True`.
- `AutoUpdate=registry` is enabled; activate the timer once to get automatic image updates:
  ```sh
  sudo -u linkding XDG_RUNTIME_DIR=/run/user/$(id -u linkding) systemctl --user enable --now podman-auto-update.timer
  ```
- To prune old images automatically, enable the system-wide prune timer (see [image pruning setup](https://github.com/mkoester/quadlet-my-guidelines#image-pruning)). Replace `30` with the desired retention period in days:
  ```sh
  sudo -u linkding XDG_RUNTIME_DIR=/run/user/$(id -u linkding) systemctl --user enable --now podman-image-prune@30.timer
  ```
