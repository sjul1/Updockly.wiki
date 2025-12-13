# Environment Variables

This page is aligned with the repo’s `.env.example` and the backend config loader.

## Server (Backend + Frontend)

| Variable                   | Required | Default            | Notes                                                                             |
| -------------------------- | -------- | ------------------ | --------------------------------------------------------------------------------- |
| `DATABASE_URL`             | Yes      | -                  | PostgreSQL DSN, e.g. `postgres://updockly:updockly@postgres:5432/updocklydb`.     |
| `JWT_SECRET`               | No       | auto-generated     | If empty, the backend generates one on startup and persists it into the env file. |
| `VAULT_KEY`                | No       | auto-generated     | Encryption key for sensitive data; also auto-generated + persisted if empty.      |
| `CLIENT_ORIGIN`            | Yes      | -                  | Public URL of the frontend; used for CORS and redirects.                          |
| `SERVER_ADDR`              | No       | `:5000`            | Backend listen address.                                                           |
| `LOG_LEVEL`                | No       | `info`             | Backend logging level.                                                            |
| `TIMEZONE`                 | No       | `UTC`              | Default timezone for scheduling.                                                  |
| `AUTO_PRUNE_IMAGES`        | No       | `false`            | Automatically clean unused Docker images after updates.                           |
| `HIDE_SUPPORT_BUTTON`      | No       | `false`            | Hide the “Support the project” button in the sidebar.                             |
| `AGENT_REQUIRE_IP_BINDING` | No       | `false`            | Require agents to always connect from the same IP address.                        |
| `BACKEND_HOST`             | No       | `updockly-backend` | Used by the frontend Nginx proxy to reach the backend service in Compose.         |

### TLS Certificate SANs (agent TLS)

| Variable             | Default | Notes                                                                  |
| -------------------- | ------- | ---------------------------------------------------------------------- |
| `SERVER_SAN_IPS`     | -       | Comma-separated IP SANs added when Updockly auto-generates TLS certs.  |
| `SERVER_SAN_DOMAINS` | -       | Comma-separated DNS SANs added when Updockly auto-generates TLS certs. |

### Secret Rotation / Compatibility

| Variable              | Notes                                                                                                               |
| --------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `JWT_SECRET_PREVIOUS` | Optional previous JWT secret for key rotation/transition.                                                           |
| `VAULT_KEY_PREVIOUS`  | Optional previous vault key for key rotation/transition.                                                            |
| `SECRET_KEY`          | Legacy key (deprecated). If set (and dedicated keys are empty), Updockly migrates it to `JWT_SECRET` + `VAULT_KEY`. |

### `*_FILE` support

For many values, you can provide `FOO_FILE=/path/to/file` instead of `FOO=...` (e.g. `DATABASE_URL_FILE`, `JWT_SECRET_FILE`, `VAULT_KEY_FILE`). The backend will read the file contents and trim whitespace.

## SSO (OIDC)

| Variable            | Default | Notes                                                  |
| ------------------- | ------- | ------------------------------------------------------ |
| `SSO_ENABLED`       | `false` | Enable Single Sign-On.                                 |
| `SSO_PROVIDER`      | -       | Provider identifier (e.g. `authentik`, `keycloak`).    |
| `SSO_ISSUER_URL`    | -       | OIDC issuer URL.                                       |
| `SSO_CLIENT_ID`     | -       | OIDC client id.                                        |
| `SSO_CLIENT_SECRET` | -       | OIDC client secret.                                    |
| `SSO_REDIRECT_URL`  | -       | Must match backend address + `/api/auth/sso/callback`. |

## Notifications

| Variable                       | Default | Notes                                                              |
| ------------------------------ | ------- | ------------------------------------------------------------------ |
| `NOTIFICATION_WEBHOOK_URL`     | -       | Generic webhook URL.                                               |
| `NOTIFICATION_DISCORD_TOKEN`   | -       | Discord bot token.                                                 |
| `NOTIFICATION_DISCORD_CHANNEL` | -       | Discord channel id/name.                                           |
| `NOTIFICATION_ON_SUCCESS`      | `false` | Notify on successful update.                                       |
| `NOTIFICATION_ON_FAILURE`      | `false` | Notify on failed update.                                           |
| `NOTIFICATION_RECAP_TIME`      | -       | Recap time value (format depends on your scheduler configuration). |
| `NOTIFICATION_CRON`            | -       | Cron expression for recap.                                         |

## SMTP

| Variable        | Default | Notes                                   |
| --------------- | ------- | --------------------------------------- |
| `SMTP_ENABLED`  | `false` | Enable SMTP client.                     |
| `SMTP_HOST`     | -       | SMTP server host.                       |
| `SMTP_PORT`     | `587`   | SMTP server port.                       |
| `SMTP_USER`     | -       | SMTP username.                          |
| `SMTP_PASSWORD` | -       | SMTP password.                          |
| `SMTP_FROM`     | -       | “From” address (supports display name). |
| `SMTP_TLS`      | `false` | Enable SMTP TLS.                        |

## Agent

| Variable                | Required | Default | Notes                                                            |
| ----------------------- | -------- | ------- | ---------------------------------------------------------------- |
| `UPDOCKLY_SERVER`       | Yes      | -       | Base URL of your Updockly server.                                |
| `UPDOCKLY_AGENT_TOKEN`  | Yes      | -       | Token issued when creating an agent in the UI.                   |
| `UPDOCKLY_AGENT_NAME`   | No       | -       | Optional hostname override displayed in the UI.                  |
| `UPDOCKLY_INTERVAL`     | No       | `30s`   | Heartbeat interval.                                              |
| `UPDOCKLY_COMMAND_POLL` | No       | `5s`    | Command polling interval.                                        |
| `UPDOCKLY_DEBUG`        | No       | `false` | Enable debug logging.                                            |
| `UPDOCKLY_CA_CERT`      | No       | -       | Path to a trusted Root CA certificate (for self-signed servers). |
