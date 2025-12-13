# Updockly Wiki

Updockly is a self-hosted dashboard for monitoring and managing Docker workloads—locally or across multiple hosts using lightweight agents.

## Start Here

1. Deploy the Updockly server: [[Setup]]
2. (Optional) Add remote hosts: [[Agent-Deployment|Agent Deployment]]
3. Secure agent traffic and handle CA trust: [[Certificate-Management|Certificate Management]]

## Guides

- [[Setup|Setup (Docker Compose)]]
- [[Agent-Deployment|Agent Deployment (multi-host)]]
- [[Certificate-Management|Certificate Management (TLS/CA)]]
- [[Troubleshooting|Troubleshooting]]

## Safety Notes

> **Important**
> Mounting the Docker socket (or proxying it) gives the Updockly server/agent powerful access to your host. Treat tokens and the Docker API as sensitive and restrict network exposure.
