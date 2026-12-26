---
order: 5
---

# Configuration File Reference

This page describes LynkAuth's main configuration file, `config.json`.

## Loading Rules

- By default, LynkAuth reads `config.json` from the project root. You can use the `LYNKAUTH_CONFIG` environment variable to specify another path (relative paths are resolved from the project root).
- Missing file → generated with default values; missing fields → filled with default values and written back; unknown fields → ignored at runtime but **preserved in the file**.
- Writes use a "temporary file + atomic replace" strategy. Before writing, a corrupt existing file is renamed as a backup.
- Fields saved on the "Settings" page in the admin console are written to `config.json` immediately and take effect right away. The exceptions are `server.host` / `server.port` (the UI displays a notice that the process must be restarted after saving) and database switching (which forces a new login).

::: warning Note
`config.json` contains highly sensitive settings such as the JWT private key and the admin password hash. **Do not share it directly with others.**
:::

## `brand`

| Field | Default | Description |
| --- | --- | --- |
| `name` | `LynkAuth` | Platform name |
| `tagline` | `{"zh-CN":"统一身份认证平台","en":"Unified identity platform"}` | Login page subtitle as a multilingual object; if a language is left empty, it is not shown in that language's UI |
| `logo` | `/media/logo.png` | Logo URL; after re-uploading in the admin console, it becomes `/branding/logo?v=...` |
| `background_image` | `""` | Login page background image; after upload, it becomes `/branding/background?v=...` |
| `theme_color` | `#5b7cfa` | Theme color |
| `footer_text` | `""` | Footer copyright or notice text |
| `footer_links[]` | Two entries: Terms of Service and Privacy Policy | Footer links: `id`, `label` (multilingual; if empty for a language, the link is hidden in that language), `type` (`doc` for a built-in page / `external` for an external link), `doc`, `url`, `new_tab` |
| `robots_txt` | Built-in default rules | Output verbatim at `/robots.txt`, up to 4000 characters |
| `terms.mode` | `internal` | `internal` uses the built-in page; `external` redirects to an external URL |
| `terms.url` | `""` | Redirect URL when `mode=external` |
| `terms.title` | Multilingual title | Terms page title |
| `terms.content` | Multilingual Markdown | Terms content; Markdown is supported |
| `terms.updated_at` | `0` | Last update timestamp (seconds), written automatically when saved in the admin console |
| `privacy.*` | Same as above | Privacy Policy; field structure is identical to `terms` |


## `server`

| Field | Default | Description |
| --- | --- | --- |
| `host` | `127.0.0.1` | Listen address; restart required after changing |
| `port` | `2501` | Listen port; restart required after changing |
| `issuer` | `http://127.0.0.1:2501` | **Must** exactly match the externally accessible URL (no trailing slash or path). It appears in discovery, the ID Token `iss` claim, and all endpoint URLs |
| `cookie_secure` | `false` | Whether to add the `Secure` attribute to cookies. Set to `true` in production when using HTTPS |
| `enforce_host` | `false` | Force the domain and port in the `Host` request header to exactly match the `issuer` (`/api/public/health` is exempt) |
| `ip.mode` | `auto` | `auto`: trust forwarded headers only when the direct peer is in `trusted_proxies`; `header`: always trust forwarded headers; `remote`: use only the TCP peer address |
| `ip.header` | `X-Forwarded-For` | Request header used to read the real IP |
| `ip.index` | `-1` | Value position: `0` is the leftmost, `-1` is the rightmost (the closest proxy) |
| `ip.trusted_proxies` | `["127.0.0.1/32","::1/128"]` | List of trusted proxy CIDRs; used only when `mode=auto` |

## `admin`

| Field | Default | Description |
| --- | --- | --- |
| `password_hash` | Generated on first startup | PBKDF2-SHA256 hash of the administrator password |
| `totp_secret` | `""` | AES-256-GCM ciphertext of the administrator TOTP secret; **do not edit manually** |
| `totp_enabled` | `false` | Whether two-factor authentication is enabled for the administrator |
| `totp_last_counter` | `0` | The most recent successfully verified time step |
| `totp_confirmed_at` | `0` | When administrator two-factor authentication was enabled (Unix seconds) |

If you lose access to your authenticator, stop the service, clear all four `totp_*` fields above, and restart.

## `database`

| Field | Default | Description |
| --- | --- | --- |
| `type` | `sqlite` | `sqlite` or `mysql` |
| `sqlite_path` | `sqlite.db` | Fixed filename inside the data directory; cannot be changed in the admin console. The actual path is `<data_dir>/sqlite.db` |
| `mysql.host` / `port` | `127.0.0.1` / `3306` | MySQL address |
| `mysql.user` / `password` | `lynkauth` / `""` | MySQL credentials |
| `mysql.database` | `lynkauth` | Database name; LynkAuth attempts to create it automatically if it does not exist |
| `mysql.charset` | `utf8mb4` | Connection character set |

## `redis`

| Field | Default | Description |
| --- | --- | --- |
| `enabled` | `false` | When disabled, an in-process memory cache is used |
| `host` / `port` | `127.0.0.1` / `6379` | Redis address |
| `password` | `""` | Password; leave empty if none |
| `db` | `0` | Database number |
| `prefix` | `lynkauth:` | Key prefix |
| `timeout` | `3` | Connection/read/write timeout (seconds) |

## `storage`

| Field | Default | Description |
| --- | --- | --- |
| `data_dir` | `data` | Data directory containing the SQLite file and `backups/` |
| `image_mode` | `database` | Image storage location: `database` stores images as base64 in the database; `filesystem` writes them to `<data_dir>/images/` |

When `image_mode=filesystem`, the directory structure is `images/avatars/`, `images/brand/`, and `images/channels/`. Both modes share the same read endpoints (`/avatar/{id}`, `/branding/{kind}`, `/channel-icon/{token}`). **Switching modes only affects subsequent writes**.

## `session`

| Field | Default | Description |
| --- | --- | --- |
| `ttl_hours` | `72` | Normal login session lifetime (hours) |
| `remember_ttl_hours` | `720` | Session lifetime after selecting "Remember me" (hours, 30 days) |
| `idle_timeout_hours` | `168` | Idle timeout (hours); sessions unused for longer than this are signed out. `0` disables the check |
| `cookie_name` | `lynkauth_session` | Session cookie name; only letters, digits, underscores, and hyphens are allowed, 3–32 characters |
| `same_site` | `lax` | `lax` / `strict` / `none`; when set to `none`, `cookie_secure` must also be enabled |

## `tokens`

| Field | Default | Description |
| --- | --- | --- |
| `access_ttl` | `3600` | Access Token lifetime (seconds) |
| `id_ttl` | `3600` | ID Token lifetime (seconds) |
| `refresh_ttl` | `2592000` | Refresh Token lifetime (seconds) |
| `code_ttl` | `600` | Authorization code lifetime (seconds) |

## `registration`

| Field | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Whether self-service registration is open; when disabled, the registration page shows "Closed" |
| `require_email` | `false` | When enabled, self-service registrations must provide and verify an email address. Accounts created automatically on first upstream login may remain unlinked initially; after signing in, the user console prompts the user to link an email address |

## `password_policy`

| Field | Default | Description |
| --- | --- | --- |
| `min_length` / `max_length` | `8` / `128` | Password length range |
| `min_classes` | `3` | Minimum number of character classes used (uppercase, lowercase, digits, special characters), from 0–4; `0` means no restriction |

## `username_policy`

| Field | Default | Description |
| --- | --- | --- |
| `min_length` / `max_length` | `3` / `32` | Username length range |
| `pattern` | `^[A-Za-z0-9_.-]+$` | Username regular expression; `admin` is always reserved |

## `avatar`

| Field | Default | Description |
| --- | --- | --- |
| `max_size_kb` | `512` | Maximum avatar file size (KB) |
| `size_px` | `256` | Maximum side length (pixels); larger images are proportionally resized to WebP in the browser before upload |

## `email`

| Field | Default | Description |
| --- | --- | --- |
| `enabled` | `false` | Whether email features are enabled; when disabled, email verification code options are not offered |
| `mode` | `smtp` | `smtp` / `resend` / `console` (prints to the terminal only, useful for local debugging) |
| `from_name` / `from_address` | `LynkAuth` / `""` | Sender display name and address |
| `reply_to` | `""` | Reply-to address; leave empty to omit |
| `smtp.host` / `smtp.port` | `""` / `465` | SMTP server address and port |
| `smtp.username` / `smtp.password` | `""` | SMTP credentials |
| `smtp.security` | `ssl` | `ssl` (465) / `starttls` (587) / `none` (25, internal networks) |
| `smtp.timeout` | `15` | Sending timeout (seconds) |
| `resend.api_key` | `""` | Resend API Key |
| `resend.endpoint` | `https://api.resend.com/emails` | Resend API endpoint |
| `code_ttl_minutes` | `10` | Verification code lifetime (minutes) |
| `code_length` | `6` | Number of digits in a verification code (4–10) |
| `max_attempts` | `5` | Maximum number of failed verification attempts allowed for a single code |
| `resend_interval` | `60` | Resend cooldown for the same email address (seconds) |
| `domain_mode` | `none` | `none`: no restriction; `whitelist`: allow only listed domains; `blacklist`: reject listed domains |
| `domains[]` | `[]` | Domain list; entries may be written as `example.com` or `@example.com` |
| `templates` | Built-in Chinese and English templates | Verification code email templates, with `subject` / `html` / `text` grouped by language |
| `login_code` | `true` | Whether "verification code login" is allowed |
| `login_alert` | `false` | Whether to send a "new device login alert" email |
| `security_alert` | `true` | Whether to send a "sensitive information change alert" to the original email address after the password or sign-in email address changes |
| `alert_templates` | Built-in Chinese and English templates | Login alert templates, using the same structure as `templates` |

## `captcha`

| Field | Default | Description |
| --- | --- | --- |
| `provider` | `none` | `none` / `cap` / `turnstile` |
| `cap.endpoint` | `""` | Cap service URL |
| `cap.site_key` / `cap.secret_key` | `""` | Cap site public key and secret key |
| `turnstile.site_key` / `turnstile.secret_key` | `""` | Cloudflare Turnstile keys |
| `scenarios.login` | `false` | Whether CAPTCHA is required when signing in |
| `scenarios.register` | `false` | Whether CAPTCHA is required when registering |
| `scenarios.email_code` | `false` | Whether CAPTCHA is required when sending an email verification code |
| `scenarios.sensitive` | `true` | Whether CAPTCHA is required for admin confirmation dialogs and sensitive operations in the user console |

## `upstreams`

| Field | Description |
| --- | --- |
| `id` / `key` | Internal identifier and URL segment (`/oauth/upstream/{key}/start`); cannot be changed after creation |
| `name` | Display name (plain string, shown on the login page button) |
| `preset` | `github` / `microsoft` / `custom`; determines default endpoints and mappings |
| `icon` | Icon identifier (`github` / `microsoft` / `globe`) |
| `enabled` | Whether to show the provider on the login page |
| `client_id` / `client_secret` | Upstream application credentials |
| `authorization_url` / `token_url` / `userinfo_url` / `email_url` | OAuth2/OIDC endpoints; `email_url` is used only by services such as GitHub that require a separate request for the email address |
| `scopes` | Space-separated scope string |
| `auth_style` | Client authentication method for token requests: `post` / `basic` |
| `pkce` | Whether to use PKCE in the upstream flow |
| `auto_register` | Whether to automatically create a local account on first login |
| `trust_email` | Whether to treat the email address returned by the upstream provider as verified |
| `extra_authorize_params` | Query string appended to the authorization URL, for example `prompt=consent` |
| `mapping` | Field mapping: `id`, `username`, `name`, `email`, `email_verified`, `avatar`; values are field paths in the upstream JSON |
| `created_at` / `updated_at` | Timestamps (seconds) |

The default values for built-in presets can be found in `DEFAULT_CONFIG.upstreams` in `backend/config.py`.

## `announcements`

An array whose items contain: `id`, `title` (multilingual), `content` (multilingual Markdown), `level` (`info` / `warning` / `danger`), `enabled`, `dismissible`, `allow_html`, `created_at`, and `updated_at`. Announcements are managed in the admin console and normally do not need to be edited manually.

## `audit`

| Field | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Whether to record audit logs |
| `retention_days` | `90` | Retention period in days |
| `geo_enabled` | `true` | Whether to asynchronously enrich entries with IP location data |
| `geo_endpoint` | `https://v2.xxapi.cn/api/ip` | IP location lookup endpoint |
| `geo_rate_per_second` | `20` | Global lookup rate limit (token bucket) |
| `geo_timeout` | `5` | Lookup timeout (seconds) |
| `geo_cache_ttl` | `86400` | IP location cache lifetime for the same IP (seconds) |

## `rate_limit`

| Field | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Master switch |
| `login_per_minute` | `10` | Login attempts per IP per minute |
| `register_per_hour` | `5` | Registrations per IP per hour |
| `email_code_per_hour` | `10` | Verification code sends per IP per hour |
| `email_code_per_email_hour` | `5` | Verification code sends per email address per hour |
| `token_per_minute` | `120` | Token requests per client per minute |
| `token_ip_per_minute` | `600` | Token requests per IP per minute (failures are also counted) |

## `i18n`

| Field | Default | Description |
| --- | --- | --- |
| `default` | `en` | Language used when a language cannot be determined; the frontend also falls back to English if a language pack fails to load |
| `supported` | `["zh-CN","en"]` | List of supported languages. Adding a language also requires adding a `frontend/js/i18n/<locale>.js` dictionary |

## `jwt`

| Field | Description |
| --- | --- |
| `private_key_pem` | RSA 2048 private key (PKCS#8 PEM), generated automatically on first startup |
| `public_key_pem` | Corresponding public key, used for JWKS and signature verification |
| `kid` | Base64url encoding of the first 9 bytes of the public key's SHA-256 hash, generated automatically |

## `security`

| Field | Default | Description |
| --- | --- | --- |
| `secret_key` | Generated on first startup | Base64-encoded 32-byte random key |
| `csp_extra` | `[]` | Additional allowed script/style sources (CAPTCHA and HTTPS images are allowed by default) |
| `allow_private_outbound` | `true` | Whether the server is allowed to request private network addresses |

## `password_reset`

| Field | Default | Description |
| --- | --- | --- |
| `enabled` | `false` | Whether password recovery is available; also requires `email.enabled=true`, otherwise it remains disabled |

## `mcp`

| Field | Default | Description |
| --- | --- | --- |
| `enabled` | `false` | Whether `/mcp` is enabled |
| `tokens[]` | `[]` | Multiple-token list: `id`, `note`, `access` (readonly/limited/full), `token_hash` (SHA-256), `hint`, `created_at`, `expires_at`, `last_used_at` |
| `tool_prefix` | `false` | Add the `lynkauth_` prefix to all tool names |

## `applications`

| Key | Default | Description |
|---|---|---|
| `enabled` | `false` | Whether users may create downstream applications through self-service |
| `require_approval` | `true` | Whether administrator approval is required after a user submits or modifies an application |
| `max_per_user` | `5` | Maximum number of applications per user; `0` means unlimited (hard upper limit of 1000) |

## `passkey`

| Field | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Whether passkey registration and use are allowed |
| `skip_totp` | `false` | Whether to skip TOTP two-factor verification after a successful passkey verification |

## `backup`

| Field | Default | Description |
| --- | --- | --- |
| `scope.config` / `scope.database` / `scope.data` | `true` | Backup scope: configuration, database, and data directory |
| `destination` | `local` | `local` / `webdav` / `s3` |
| `webdav.url` / `username` / `password` / `path` | `""` / `lynkauth` | WebDAV destination and subdirectory |
| `s3.endpoint` / `region` / `bucket` | `""` / `us-east-1` / `""` | S3 destination; if `endpoint` is empty, the AWS default address is used |
| `s3.access_key` / `secret_key` / `prefix` / `path_style` | `""` / `lynkauth` / `true` | S3 credentials and object prefix |
| `password` | `""` | Password for the backup archive |
| `auto` | `false` | Whether automatic backups are enabled |
| `schedules[]` | `[]` | `frequency` (daily/weekly/monthly/yearly), `weekday`, `day`, `month`, `hour`, `minute`, `second`, `last_run` |

## `update`

| Field | Default | Description |
| --- | --- | --- |
| `auto` | `true` | Check GitHub Releases once per hour |
| `channel` | `stable` | `all`: all updates / `stable`: stable releases only / `none`: do not check |
| `repo` | `Jitaimei-Studio/LynkAuth` | Repository to check |

## `geo`

| Field | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Whether to look up IP locations |
| `mode` | `dbip` | `dbip` (built-in DB-IP Lite) / `xxapi` / `custom` |
| `endpoint` | XXAPI URL | Required when `custom`; ignored when `dbip` |
| `expression` | `data.country+data.city` | JSON path expression for `custom`, concatenated with `+` |
| `rate_per_second` | `50` | Applies only to `xxapi` / `custom` |
| `timeout` / `cache_ttl` | `5` / `86400` | Request timeout and result cache lifetime (seconds) |

## `export` and `deletion`

| Field | Default | Description |
| --- | --- | --- |
| `export.enabled` | `true` | Allow users to export their personal data through self-service (email must be available) |
| `deletion.enabled` | `true` | Allow users to delete their accounts through self-service |
| `deletion.grace_days` | `7` | Grace period in days; `0` deletes the account immediately |
| `deletion.allow_cancel` | `true` | Whether signing in during the grace period cancels account deletion |
| `deletion.purge_audit` | `true` | Whether to also delete the user's audit logs when deleting the account |