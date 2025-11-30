# Agent Deployment Guide

Updockly supports two primary deployment modes: **Standalone** and **Distributed (Agent-based)**.

## Deployment Modes

### 1. Standalone Mode
In this mode, the Updockly Backend is deployed on the same server as the Docker engine you want to manage. The backend connects directly to the local Docker socket (or via a proxy).

*   **Best for:** Single-server setups, home labs, local development.
*   **Setup:** Follow the [Setup Guide](Setup.md). No additional agents are required.

### 2. Distributed Mode (Agent-based)
To manage multiple Docker hosts from a single Updockly dashboard, you deploy the **Updockly Agent** on each remote server. The agent is a lightweight binary that connects back to your central Updockly server via HTTP/HTTPS/WebSocket.

*   **Best for:** Managing multiple servers, remote VPSs, or distinct environments (staging/prod) from one place.

---

## Deploying an Agent

### Prerequisites
1.  A running Updockly Server (see [Setup Guide](SetupGuide.md)).
2.  Docker installed on the remote host.

### Step 1: Generate an Agent Token
1.  Log in to your Updockly Dashboard.
2.  Navigate to the **Agents** section.
3.  Click **Add New Agent**.
4.  Enter a name for the agent (e.g., "production-server-1").
5.  Copy the generated **Agent Token**. You will need this for the configuration.

### Step 2: Deploy the Agent
The recommended way to run the agent is via Docker Compose.

#### Option A: Docker Compose (Recommended)

Create a `docker-compose.yml` file on your remote server:

```yaml
services:
  updockly-agent:
    image: sjul/updockly-agent:latest
    container_name: updockly-agent
    restart: unless-stopped
    environment:
      # URL of your Updockly Server (Backend)
      - UPDOCKLY_SERVER=http://your-server-ip:8080
      # The token you copied from the dashboard
      - UPDOCKLY_AGENT_TOKEN=your-secret-token-here
      # Optional: Override the hostname displayed in the dashboard
      - UPDOCKLY_AGENT_NAME=my-remote-server
      # Optional: Heartbeat interval (default 30s)
      - UPDOCKLY_INTERVAL=30s
    volumes:
      # Required: Mount the Docker socket to allow management
      - /var/run/docker.sock:/var/run/docker.sock
```

Run the agent:
```bash
docker-compose up -d
```

#### Option B: Docker CLI

```bash
docker run -d --name updockly-agent \
  --restart unless-stopped \
  -e UPDOCKLY_SERVER="https://updockly.yourdomain.com" \
  -e UPDOCKLY_AGENT_TOKEN="your-secret-token-here" \
  -v /var/run/docker.sock:/var/run/docker.sock \
  sjul/updockly-agent:latest
```

### Step 3: Verify Connection
1.  Go back to the **Agents** page in your Updockly Dashboard.
2.  The status indicator for your new agent should turn **Online**.
3.  You can now view and manage containers on that remote host.

---

## Advanced Configuration

### TLS / Self-Signed Certificates
If your Updockly Server is running with self-signed certificates (common in internal setups), the agent will refuse to connect by default. You must provide the Root CA certificate to the agent.

1.  **Download the CA Certificate**: In the Updockly Dashboard, on the Agents page, there is often a link to download the `ca.crt` (if configured). Alternatively, copy it from your server.
2.  **Mount the Certificate**: Update your `docker-compose.yml`:

```yaml
services:
  updockly-agent:
    # ... other settings ...
    environment:
      - UPDOCKLY_SERVER=https://your-server-ip:8443
      - UPDOCKLY_AGENT_TOKEN=...
      # Path inside the container
      - UPDOCKLY_CA_CERT=/app/ca.crt
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      # Mount the local ca.crt file to /app/ca.crt in the container
      - ./ca.crt:/app/ca.crt:ro
```

### Environment Variables Reference

| Variable | Description | Default |
| :--- | :--- | :--- |
| `UPDOCKLY_SERVER` | **Required.** URL of the Updockly Backend. | - |
| `UPDOCKLY_AGENT_TOKEN` | **Required.** Authentication token. | - |
| `UPDOCKLY_AGENT_NAME` | Custom name for this agent. | Hostname |
| `UPDOCKLY_INTERVAL` | How often to report status. | `30s` |
| `UPDOCKLY_CA_CERT` | Path to trusted CA certificate. | - |
| `UPDOCKLY_DEBUG` | Enable debug logging (`true`/`false`). | `false` |
