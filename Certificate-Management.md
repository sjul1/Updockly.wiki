# Certificate Management

Updockly can use TLS to secure communication between the server and agents. TLS requires a Certificate Authority (CA) and a server certificate that agents can validate.

## Automatic Certificate Generation

By default, the Updockly Backend automatically generates a self-signed CA and Server Certificate on first startup if they are not found.

*   **Location:** Certificates are stored in `/etc/updockly/certs` inside the container.
*   **Files:**
    *   `ca.crt`: The Root CA certificate (public).
    *   `server.crt`: The Server certificate (public).
    *   `server.key`: The Server private key (secret).

### Customizing Generated Certificates
If you rely on the auto-generated certificates, you can add extra Subject Alternative Names (SANs) to ensure the certificate is valid for your specific IP or domain. Set these environment variables for the **Backend** container:

*   `SERVER_SAN_IPS`: Comma-separated list of IP addresses (e.g., `10.0.0.5,192.168.1.100`).
*   `SERVER_SAN_DOMAINS`: Comma-separated list of domains (e.g., `updockly.local,my-server.com`).

## Using Your Own Certificates

If you prefer to use your own certificates (e.g., from Let's Encrypt or an internal corporate CA), you can mount them into the backend container.

1.  **Prepare your files:** Rename your files to match the expected names:
    *   `server.crt`
    *   `server.key`
    *   `ca.crt` (The CA that signed `server.crt`, or a bundle)

2.  **Mount them:** Update your `docker-compose.yml` to mount the directory containing these files to `/etc/updockly/certs`.

    ```yaml
    services:
      backend:
        image: sjul/updockly-api:latest
        volumes:
          - ./my-certs:/etc/updockly/certs
        # ... other config
    ```

3.  **Restart:** Restart the backend container. Updockly will detect the existing files and use them instead of generating new ones.

## Getting the CA Certificate for Agents

Agents need to trust the CA that signed the Backend's certificate. If you are using the auto-generated self-signed certificates, you must provide the `ca.crt` to the Agent.

### Option 1: Download from Dashboard (Easiest)
1.  Log in to Updockly.
2.  Navigate to **Settings**.
3.  Look for the **Certificate Authority** section or **Agents** page.
4.  Click **Download CA Certificate**.

### Option 2: Copy from Container
You can copy the certificate directly from the running backend container:

```bash
docker cp updockly-backend:/etc/updockly/certs/ca.crt ./ca.crt
```

### Option 3: From Volume
If you mapped a volume for certificates (as recommended in the Setup Guide), the file will be available on your host system in that volume's directory.

## Configuring the Agent

Once you have the `ca.crt`, follow [[Agent-Deployment|Agent Deployment]] to configure the agent to use it.

```yaml
services:
  agent:
    # ...
    environment:
      - UPDOCKLY_CA_CERT=/app/ca.crt
    volumes:
      - ./agent-data/ca.crt:/app/ca.crt:ro
```

## Reverse Proxy Notes (optional)

If you terminate TLS at a reverse proxy (Caddy/Nginx/Traefik) in front of Updockly:

- Agents must connect to the proxy URL and trust the proxy certificate (typically a public CA like Let’s Encrypt).
- If you keep Updockly’s internal TLS enabled as well, make sure certificates and ports are consistent end-to-end.
