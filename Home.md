# Updockly Wiki

Updockly is a self-hosted dashboard for monitoring and managing Docker workloads—locally or across multiple hosts using lightweight agents.

## Start Here

1. Deploy the Updockly server: [[1.-Setup|Setup]]
2. (Optional) Add remote hosts: [[2.-Agent-Deployment|Agent Deployment]]
3. Secure agent traffic and handle CA trust: [[3.-Certificate-Management|Certificate Management]]

## Guides

- [[1.-Setup|Setup (Docker Compose)]]
- [[2.-Agent-Deployment|Agent Deployment (multi-host)]]
- [[3.-Certificate-Management|Certificate Management (TLS/CA)]]
- [[4.-Troubleshooting|Troubleshooting]]

## Safety Notes

> **Important**
> Mounting the Docker socket (or proxying it) gives the Updockly server/agent powerful access to your host. Treat tokens and the Docker API as sensitive and restrict network exposure.
