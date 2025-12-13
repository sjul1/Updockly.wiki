# Setup

This guide installs the Updockly server (PostgreSQL + backend API + frontend UI).

> **Tip**
> For local development, mounting `/var/run/docker.sock` is the fastest path. For production, consider a Docker Socket Proxy to reduce blast radius.

## Prerequisites

- Docker Engine
- Docker Compose v2 (`docker compose`)

## Option A: Simple Setup (quick start)

**Best for:** local development, single-host, no TLS.

Create a `docker-compose.yml`:

```yaml
services:
  updockly-backend:
    image: sjul/updockly-api:latest
    restart: unless-stopped
    container_name: updockly-backend
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    env_file:
      - .env
    depends_on:
      postgres:
        condition: service_healthy

  updockly-frontend:
    image: sjul/updockly:latest
    restart: unless-stopped
    container_name: updockly-frontend
    depends_on:
      - updockly-backend
    env_file:
      - .env
    ports:
      - "5174:8080"

  postgres:
    image: postgres:16
    restart: unless-stopped
    container_name: updockly-postgres
    environment:
      POSTGRES_DB: updocklydb
      POSTGRES_USER: updockly
      POSTGRES_PASSWORD: updockly
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U updockly -d updocklydb"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres-data:
```

## Option B: Advanced Setup (Docker Socket Proxy + TLS-ready)

**Best for:** production and safer Docker API access.

This setup uses `tecnativa/docker-socket-proxy` to mediate access to the Docker socket. The backend talks to the proxy over the internal Docker network instead of mounting the raw socket.

Use the following `docker-compose.yml`:

```yaml
services:
  updockly-backend:
    image: sjul/updockly-api:latest
    restart: unless-stopped
    container_name: updockly-backend
    environment:
      DOCKER_HOST: tcp://docker-proxy:2375
    depends_on:
      postgres:
        condition: service_healthy
    volumes:
      - certs:/etc/updockly/certs
    env_file:
      - .env

  updockly-frontend:
    image: sjul/updockly:latest
    restart: unless-stopped
    container_name: updockly-frontend
    depends_on:
      - updockly-backend
    volumes:
      - certs:/etc/updockly/certs
    env_file:
      - .env
    ports:
      - "5174:8080"
      - "5175:8443"

  postgres:
    image: postgres:16
    restart: unless-stopped
    container_name: updockly-postgres
    environment:
      POSTGRES_DB: updocklydb
      POSTGRES_USER: updockly
      POSTGRES_PASSWORD: updockly
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U updockly -d updocklydb"]
      interval: 10s
      timeout: 5s
      retries: 5

  docker-proxy:
    image: tecnativa/docker-socket-proxy:latest
    restart: unless-stopped
    container_name: updockly-docker-proxy
    environment:
      CONTAINERS: 1
      INFO: 1
      PING: 1
      IMAGES: 1
      DISTRIBUTION: 1
      POST: 1
      DELETE: 1
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro

volumes:
  postgres-data:
  certs:
```

## Configuration & Start

1. Copy `.env.example` to `.env` and adjust values as needed:
   ```bash
   cp .env.example .env
   ```
2. Start:
   ```bash
   docker compose up -d
   ```

## Ports

| Component       | Default        | Notes                                    |
| --------------- | -------------- | ---------------------------------------- |
| Frontend (HTTP) | `5174 -> 8080` | UI                                       |
| Frontend (TLS)  | `5175 -> 8443` | Used for TLS setups / agent connectivity |

## Next Steps

- Add remote hosts: [[Agent Deployment|Agent-Deployment]]
- Configure TLS/CA trust: [[Certificate Management|Certificate-Management]]
