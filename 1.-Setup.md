# Setup Guide

This guide details the installation of Updockly.

## Prerequisites
- Docker
- Docker Compose

## 1. Simple Setup
**Components:** PostgreSQL, Backend, Frontend.
**Use case:** Quick start, local development with minimal configuration (No TLS, direct socket access).

Create a `docker-compose.yml` file with the following content:

```yaml
services:
  backend:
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

  frontend:
    image: sjul/updockly:latest
    restart: unless-stopped
    container_name: updockly-frontend
    depends_on:
      - backend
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

## 2. Advanced Setup (with Docker Proxy)
**Components:** PostgreSQL, Backend, Frontend, **Docker Socket Proxy**.
**Use case:** Production, enhanced security.

This setup uses `tecnativa/docker-socket-proxy` to mediate access to the Docker socket and includes TLS configuration.

Use the following `docker-compose.yml`:

```yaml
services:
  backend:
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

  frontend:
    image: sjul/updockly:latest
    restart: unless-stopped
    container_name: updockly-frontend
    depends_on:
      - backend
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

## Configuration
1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
2. Run the stack:
   ```bash
   docker-compose up -d
   ```