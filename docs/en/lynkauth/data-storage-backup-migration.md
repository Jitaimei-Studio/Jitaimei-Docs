---
order: 10
---

# Data Storage, Backup, and Migration

This page describes how LynkAuth stores data and how to back up and migrate it.

## Data Locations

| Data | Location |
| --- | --- |
| All business data (users, identities, sessions, clients, tokens, authorizations, announcements, audit logs, TOTP secrets, login devices, password reset tickets) | Database |
| Avatars, brand assets, provider icons | Database by default; `data/images/` when `image_mode=filesystem` |
| Runtime configuration, JWT keys, admin password hash, upstream credentials, email templates | `config.json` |
| Backup files | `data/backups/*.zip` |
| DB-IP Lite database | `data/geoip/dbip-city-lite.mmdb` (can be downloaded or updated from the admin console) |

With the default configuration, migration requires `config.json` and the `data/` directory (which contains the database and files). Alternatively, you can restore a full zip backup from 11.2.

If you have changed `storage.image_mode` to `filesystem`, you must also copy `data/images/` (otherwise avatars, brand assets, and provider icons will return 404). In this mode, the database no longer keeps copies of the images.

The `security.secret_key` in `config.json` must be migrated together with the database; otherwise, existing two-factor authentication bindings will become invalid and users will need to bind them again.

## Backup and Restore

Go to Admin → Backups. You can select the backup scope (`config.json`, database, and the `data` directory; all are selected by default), backup destination (local `/data`, WebDAV, or S3), and automatic backup schedules (daily, weekly, monthly, or yearly; multiple times of day can be configured and are executed according to the server's local time). The manual backup button is always available.

Backup files are named `lynkauth-backup-YYYYMMDD-HHMMSS.zip` and contain:

| Path | Contents |
| --- | --- |
| `manifest.json` | Format, version, timestamp, scope, and counts |
| `config.json` | Configuration and keys (optional) |
| `database.json` | Row data exported table by table (optional) |
| `data/...` | Avatars, brand assets, provider icons, and other files (optional) |

In SQLite mode, exporting `data` automatically excludes the database file and its `-wal`/`-shm` companion files. `backups/`, `geoip/`, and `logs/` are not packaged again either.

Restoring requires typing `RESTORE`. LynkAuth first restores `config.json` (then reloads the configuration and database connection), rebuilds the database tables inside a transaction, extracts the files under `data/`, and finally revokes all sessions and clears the cache. A failed remote upload will not lose the local copy, and the settings page will display a notice.

## Migration

1. Stop the old instance.
2. Copy `config.json` to the same location on the new machine (or point to it with `LYNKAUTH_CONFIG`).
3. Copy `data/sqlite.db` (for MySQL, run `mysqldump` and then import the dump).
4. If the domain or port changes, update `server.issuer` and `server.port`; adjust `cookie_secure` for the new environment.
5. Start the new instance and access `/api/public/health` to verify that the database connection is working.

## Upgrade Notes

- New tables are created automatically. Missing columns on existing tables (such as `refresh_tokens.family_id`, `login_devices.label`, `sessions.auth_time`, and `clients.backchannel_logout_uri`) are added automatically at startup through `ALTER TABLE`. Backing up before upgrading across major versions is still recommended.
- The publicly provided `config.json` contains only defaults and empty secrets. The `jwt` key pair and `security.secret_key` are generated automatically on first startup and written back to the local copy. Deleting the `jwt` section invalidates all issued tokens, so downstream applications must sign in again. Changing `security.secret_key` makes encrypted TOTP secrets impossible to decrypt.