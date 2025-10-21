# Plex Media Server Deployment with Jenkins & Docker Compose

This repository contains my `docker-compose.yml` and a `Jenkinsfile` to automate the deployment of a Plex Media Server using Jenkins.


## 📦 What's Inside

- **`docker-compose.yml`** — Defines the Plex Media Server container configuration.
- **`Jenkinsfile`** — Automates the build and deployment process via Jenkins.

## 🚀 How It Works

1. Jenkins pulls this repo.
2. The `Jenkinsfile` triggers the deployment:
   - Stops the existing Plex container (if running)
   - Uses `docker-compose` to start/restart the Plex server with the updated config
