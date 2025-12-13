# Troubleshooting

## Agent shows Offline

- Confirm `UPDOCKLY_SERVER` is reachable from the agent host (DNS, routing, firewall).
- Verify you’re using the correct scheme/port (for TLS typically `https://...:8443`).
- Re-check the token in `UPDOCKLY_AGENT_TOKEN` (typos are common).
- If using self-signed TLS, mount `ca.crt` and set `UPDOCKLY_CA_CERT` (see [[Certificate Management|Certificate-Management]]).

## TLS errors (x509 / unknown authority)

- You’re connecting to a server using a certificate the agent does not trust.
- Fix by either:
  - Using a publicly trusted certificate (recommended for internet-facing installs), or
  - Supplying the correct `ca.crt` to the agent and setting `UPDOCKLY_CA_CERT`.

## Server can’t see Docker containers

- If you mounted `/var/run/docker.sock`, ensure the socket exists and is the correct path on the host.
- If you use the Docker Socket Proxy, ensure:
  - `DOCKER_HOST` points to `tcp://docker-proxy:2375`
  - The proxy has the required permissions enabled (e.g. `CONTAINERS=1`, `IMAGES=1`)

## Database container is unhealthy / backend won’t start

- Check Postgres logs: `docker logs updockly-postgres`
- Ensure the `POSTGRES_*` values match what the backend expects in your `.env`.
- Confirm the volume is writable and not corrupted; on local dev you can recreate the volume (data loss).

## UI loads but API requests fail

- Verify the backend container is running and reachable by the frontend container.
- Check reverse proxy rules (if any) for WebSocket support.
- Inspect browser devtools network errors and backend logs.

## Still stuck?

Open an issue with:

- Your `docker-compose.yml` (redact secrets)
- Backend + agent logs
- Whether you use TLS (self-signed vs public CA) and your `UPDOCKLY_SERVER` value
