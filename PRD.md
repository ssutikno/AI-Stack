# Product Requirements Document
## Docker Compose Stack: Ollama + Open WebUI + n8n

**Version:** 1.2  
**Date:** March 2, 2026  
**Status:** Draft

---

## 1. Overview

This document defines the requirements for a self-hosted AI automation stack using Docker Compose. The stack integrates three services:

- **Ollama** — Local LLM inference server
- **Open WebUI** — Browser-based chat interface for Ollama
- **n8n** — Low-code workflow automation platform

The goal is to enable a fully local, private AI environment where users can run LLMs, interact with them via a web interface, and automate AI-powered workflows — all without relying on external cloud APIs.

---

## 2. Goals

- Provide a single `docker-compose.yml` that brings up all three services with one command.
- Ensure services communicate with each other over an internal Docker network.
- Persist model data, chat history, and workflow definitions across container restarts.
- Support GPU acceleration for Ollama with both **NVIDIA** (CUDA) and **AMD** (ROCm) GPUs, plus a CPU fallback.
- Expose each service on a distinct, configurable host port.
- Bind Open WebUI and n8n to `0.0.0.0` so they are reachable from any device on the local network.
- Keep Ollama's API accessible only within the Docker network (not exposed to the LAN by default).
- Be reproducible and easy to configure via a `.env` file.

---

## 3. Non-Goals

- Production-grade TLS/HTTPS termination (out of scope; users should front with a reverse proxy for internet-facing deployments).
- Multi-user authentication beyond what each service provides natively.
- Automatic firewall / Windows Defender rule configuration (manual step documented in README).
- Cloud deployment or Kubernetes orchestration.
- Apple Silicon (Metal) GPU passthrough (not supported by Docker on macOS).

---

## 4. Services & Requirements

### 4.1 Ollama

| Property | Requirement |
|---|---|
| Image | `ollama/ollama:latest` |
| Container name | `ollama` |
| Restart policy | `unless-stopped` |
| Internal port | `11434` |
| Host port | Configurable via `OLLAMA_PORT` (default `11434`) |
| GPU | Selectable via `GPU_TYPE` env var: `nvidia` (CUDA), `amd` (ROCm), or `cpu` (no GPU). See Section 8 for details. |
| Volume | Named volume `ollama_data` → `/root/.ollama` |
| Network | `ai-net` (internal bridge) |
| Health check | HTTP GET `http://localhost:11434/` every 30 s, 3 retries, 10 s start period |

### 4.2 Open WebUI

| Property | Requirement |
|---|---|
| Image | `ghcr.io/open-webui/open-webui:main` |
| Container name | `open-webui` |
| Restart policy | `unless-stopped` |
| Internal port | `8080` |
| Host binding | `0.0.0.0:${OPEN_WEBUI_PORT}` — accepts connections from any network interface |
| Host port | Configurable via `OPEN_WEBUI_PORT` (default `3000`) |
| Dependency | `ollama` service (condition: `service_healthy`) |
| Environment | `OLLAMA_BASE_URL=http://ollama:11434` |
| Volume | Named volume `open_webui_data` → `/app/backend/data` |
| Network | `ai-net` |
| External access | Reachable from LAN at `http://<host-ip>:${OPEN_WEBUI_PORT}` |
| Health check | HTTP GET `http://localhost:8080/` every 30 s, 3 retries, 15 s start period |

### 4.3 n8n

| Property | Requirement |
|---|---|
| Image | `n8nio/n8n:latest` |
| Container name | `n8n` |
| Restart policy | `unless-stopped` |
| Internal port | `5678` |
| Host binding | `0.0.0.0:${N8N_PORT}` — accepts connections from any network interface |
| Host port | Configurable via `N8N_PORT` (default `5678`) |
| Dependency | `ollama` service (condition: `service_healthy`) |
| Environment | `N8N_HOST` (set to LAN IP or hostname), `N8N_PORT`, `N8N_PROTOCOL`, `WEBHOOK_URL` (set to `http://<host-ip>:5678/`), `GENERIC_TIMEZONE` — all configurable via `.env` |
| Volume | Named volume `n8n_data` → `/home/node/.n8n` |
| Network | `ai-net` |
| External access | Reachable from LAN at `http://<host-ip>:${N8N_PORT}` |
| Health check | HTTP GET `http://localhost:5678/healthz` every 30 s, 3 retries, 20 s start period |
| Ollama access | Can call `http://ollama:11434` directly from workflow HTTP nodes |

---

## 5. Networking

- A single custom bridge network named `ai-net` connects all three containers.
- Containers reference each other by service name (e.g., `ollama`, `open-webui`, `n8n`).
- **Open WebUI** and **n8n** publish their ports bound to `0.0.0.0`, making them reachable from any device on the same LAN segment.
- **Ollama** does **not** publish its port to the host by default; it is only reachable from other containers on `ai-net`. To expose it to the LAN, opt-in by uncommenting the port mapping in `docker-compose.yml`.
- The host machine's firewall must allow inbound TCP traffic on `OPEN_WEBUI_PORT` and `N8N_PORT`. See README for OS-specific instructions (Windows Defender / `ufw`).
- For internet-facing deployments, place a TLS-terminating reverse proxy (e.g., Nginx, Traefik) in front of these services.

---

## 6. Volumes

| Volume name | Mounted in | Purpose |
|---|---|---|
| `ollama_data` | Ollama | Model weights and configuration |
| `open_webui_data` | Open WebUI | Chat history, user settings, uploaded files |
| `n8n_data` | n8n | Workflow definitions, credentials, execution logs |

All volumes are Docker-managed named volumes for portability.

---

## 7. Configuration (`.env`)

A `.env` file at the project root must supply the following variables:

```env
# Ports
OLLAMA_PORT=11434
OPEN_WEBUI_PORT=3000
N8N_PORT=5678

# Host machine LAN IP or hostname — used by n8n for webhook URLs
# Replace with the actual IP of the machine running Docker (e.g., 192.168.1.100)
HOST_IP=192.168.1.100

# n8n
N8N_HOST=0.0.0.0
N8N_PROTOCOL=http
WEBHOOK_URL=http://${HOST_IP}:5678/
GENERIC_TIMEZONE=UTC
```

> **Note:** `HOST_IP` must be set to the LAN IP (or hostname) of the Docker host so that n8n webhook URLs are reachable from external machines. `N8N_HOST=0.0.0.0` tells n8n to listen on all interfaces.

All other variables have sensible defaults so the stack works out-of-the-box after setting `HOST_IP`.

---

## 8. GPU Support

Ollama supports NVIDIA (CUDA) and AMD (ROCm) GPUs. The Compose setup must accommodate both without requiring manual YAML edits. GPU type is selected via the `GPU_TYPE` variable in `.env`.

### 8.1 NVIDIA (CUDA)

| Item | Detail |
|---|---|
| Image | `ollama/ollama:latest` |
| Runtime requirement | NVIDIA Container Toolkit installed on the host (`nvidia-ctk`) |
| Compose config | `deploy.resources.reservations.devices` with `driver: nvidia`, `count: all`, `capabilities: [gpu]` |
| Env var | `GPU_TYPE=nvidia` |
| Verification | `docker exec ollama nvidia-smi` returns GPU info; Ollama logs show CUDA device |

### 8.2 AMD (ROCm)

| Item | Detail |
|---|---|
| Image | `ollama/ollama:rocm` |
| Runtime requirement | ROCm drivers installed on the host; user added to `render` and `video` groups |
| Compose config | `devices` passthrough: `/dev/kfd:/dev/kfd` and `/dev/dri:/dev/dri`; `group_add: [render, video]` |
| Env var | `GPU_TYPE=amd` |
| Supported GPUs | AMD RX 6000 / RX 7000 series, Radeon Pro, Instinct (ROCm-compatible list) |
| Verification | Ollama logs show ROCm/HIP device; `rocm-smi` on host lists GPU |

### 8.3 CPU Fallback

| Item | Detail |
|---|---|
| Image | `ollama/ollama:latest` |
| Compose config | No `deploy.resources` or `devices` block |
| Env var | `GPU_TYPE=cpu` |
| Use case | Development, testing, or hosts with no discrete GPU |

### 8.4 Implementation Strategy

The project will ship **two override files** alongside the base `docker-compose.yml`:

| File | Purpose |
|---|---|
| `docker-compose.yml` | Base definition (CPU / no GPU assumptions) |
| `docker-compose.nvidia.yml` | Overlay adding NVIDIA device reservation and CUDA image |
| `docker-compose.amd.yml` | Overlay adding ROCm image, `/dev/kfd`, `/dev/dri`, and group permissions |

The README will document the exact `docker compose -f` commands for each scenario:

```bash
# NVIDIA
docker compose -f docker-compose.yml -f docker-compose.nvidia.yml up -d

# AMD
docker compose -f docker-compose.yml -f docker-compose.amd.yml up -d

# CPU only
docker compose up -d
```

---

## 9. Deliverables

| Artifact | Description |
|---|---|
| `docker-compose.yml` | Main Compose file defining all three services |
| `.env` | Default environment variable file |
| `.env.example` | Committed example env file (no secrets) |
| `README.md` | Setup guide: prerequisites, quick-start, GPU setup (NVIDIA & AMD), port reference, LAN access configuration, firewall setup (Windows / Linux), volume backup |
| `docker-compose.nvidia.yml` | Compose override enabling NVIDIA CUDA GPU passthrough for Ollama |
| `docker-compose.amd.yml` | Compose override enabling AMD ROCm GPU passthrough for Ollama |

---

## 10. Acceptance Criteria

1. Running `docker compose up -d` from a cold state (no images pulled) brings all three services to a healthy state within 5 minutes on a standard broadband connection.
2. Open WebUI is reachable at `http://localhost:${OPEN_WEBUI_PORT}` from the Docker host and can list/pull models served by Ollama.
3. Open WebUI is reachable at `http://<host-ip>:${OPEN_WEBUI_PORT}` from a **separate PC on the same LAN**.
4. n8n is reachable at `http://localhost:${N8N_PORT}` from the Docker host and can successfully execute an HTTP Request node targeting `http://ollama:11434/api/tags`.
5. n8n is reachable at `http://<host-ip>:${N8N_PORT}` from a **separate PC on the same LAN**.
6. n8n webhooks triggered from an external PC resolve correctly using the `WEBHOOK_URL` configured with `HOST_IP`.
7. The Ollama API (`http://localhost:11434`) is **not** reachable from an external PC unless the opt-in port mapping is enabled.
8. Restarting the Docker host and running `docker compose up -d` again preserves all models, chat history, and n8n workflows.
9. Changing a port in `.env` and rerunning `docker compose up -d` re-maps the host port without breaking inter-service communication.
10. On a machine with an NVIDIA GPU, running the NVIDIA override results in Ollama logs confirming CUDA device is active and `nvidia-smi` inside the container lists the GPU.
11. On a machine with a supported AMD GPU, running the AMD override results in Ollama logs confirming ROCm/HIP device is active.
12. Running the base Compose file (no overlay) starts Ollama in CPU mode without errors on a machine with no discrete GPU.

---

## 11. Security Considerations

Because Open WebUI and n8n are exposed on the LAN, the following should be addressed before use:

| Concern | Recommendation |
|---|---|
| Unauthenticated access | Enable Open WebUI's built-in sign-up/login and n8n's basic auth or user management before sharing the URL |
| Firewall | Restrict inbound rules to trusted LAN subnets only; do not open ports to the internet without a reverse proxy and TLS |
| Ollama API | Remains unexposed by default; enable only if LAN access to raw model inference is explicitly needed |
| n8n credentials | Treat the n8n instance as sensitive; it can store API keys and trigger external services |
| Network isolation | For stricter isolation, place the stack on a dedicated VLAN |

---

## 12. Out-of-Scope (Future Versions)

- Traefik / Nginx reverse proxy with HTTPS
- OAuth2 / SSO authentication layer
- Automated model pull on first boot via init container
- Prometheus + Grafana observability stack
- Apple Metal GPU support (macOS Docker limitation)
- mDNS / hostname-based LAN discovery (e.g., `ollama.local`)
- Automatic GPU type detection at container startup
