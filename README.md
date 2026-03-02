# Ollama + Open WebUI + n8n — Self-Hosted AI Stack

A fully local, private AI automation stack powered by Docker Compose.

| Service | Purpose | Default Port |
|---|---|---|
| [Ollama](https://ollama.com) | Local LLM inference server | internal only |
| [Open WebUI](https://github.com/open-webui/open-webui) | Browser-based chat UI | `3000` |
| [n8n](https://n8n.io) | Workflow automation | `5678` |

Both Open WebUI and n8n are accessible from **any device on your local network** — not just the machine running Docker.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Quick Start](#quick-start)
3. [Accessing the Services](#accessing-the-services)
4. [Configuration](#configuration)
5. [GPU Setup](#gpu-setup)
   - [NVIDIA (CUDA)](#nvidia-cuda)
   - [AMD (ROCm)](#amd-rocm)
   - [CPU Fallback](#cpu-fallback)
6. [LAN Access & Firewall](#lan-access--firewall)
7. [Pulling Your First Model](#pulling-your-first-model)
8. [Connecting n8n to Ollama](#connecting-n8n-to-ollama)
9. [Volume Backup & Restore](#volume-backup--restore)
10. [Stopping & Removing the Stack](#stopping--removing-the-stack)
11. [Troubleshooting](#troubleshooting)

---

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows / macOS) or Docker Engine + Docker Compose plugin (Linux)
- Docker Compose v2.20+ (`docker compose version`)
- For NVIDIA GPU: [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html)
- For AMD GPU: ROCm drivers 5.6+ installed on the host

---

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/ssutikno/AI-Stack.git
cd AI-Stack
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

Open `.env` and set `HOST_IP` to your machine's LAN IP address:

```bash
# Windows — find your LAN IP
ipconfig | findstr "IPv4"

# Linux / macOS
ip -4 addr show | grep inet
```

Example `.env`:
```env
HOST_IP=192.168.1.100
OPEN_WEBUI_PORT=3000
N8N_PORT=5678
OLLAMA_PORT=11434
N8N_HOST=0.0.0.0
N8N_PROTOCOL=http
WEBHOOK_URL=http://192.168.1.100:5678/
GENERIC_TIMEZONE=UTC
```

### 3. Start the stack

```bash
# CPU only (no GPU)
docker compose up -d

# NVIDIA GPU
docker compose -f docker-compose.yml -f docker-compose.nvidia.yml up -d

# AMD GPU
docker compose -f docker-compose.yml -f docker-compose.amd.yml up -d
```

### 4. Verify all services are healthy

```bash
docker compose ps
```

All three containers should show `healthy` within about 60 seconds.

---

## Accessing the Services

| Service | Local (same machine) | LAN (other devices) |
|---|---|---|
| Open WebUI | http://localhost:3000 | http://\<HOST_IP\>:3000 |
| n8n | http://localhost:5678 | http://\<HOST_IP\>:5678 |
| Ollama API | internal only (containers) | disabled by default — see [LAN Access](#lan-access--firewall) |

Replace `3000` / `5678` with your custom ports if you changed them in `.env`.

---

## Configuration

All tuneable values live in `.env`. The table below describes every variable:

| Variable | Default | Description |
|---|---|---|
| `HOST_IP` | `192.168.1.100` | LAN IP of the Docker host. Used in n8n webhook URLs. |
| `OLLAMA_PORT` | `11434` | Host port for Ollama (only active if you uncomment the port mapping in `docker-compose.yml`) |
| `OPEN_WEBUI_PORT` | `3000` | Host port for Open WebUI |
| `N8N_PORT` | `5678` | Host port for n8n |
| `N8N_HOST` | `0.0.0.0` | Interface n8n listens on. Keep as `0.0.0.0` for LAN access. |
| `N8N_PROTOCOL` | `http` | Protocol used in n8n's generated URLs |
| `WEBHOOK_URL` | `http://192.168.1.100:5678/` | Base URL for n8n webhooks. Must be reachable by external services. |
| `GENERIC_TIMEZONE` | `UTC` | Timezone for n8n workflow scheduling (e.g. `Asia/Bangkok`, `Europe/London`) |

After editing `.env`, apply changes with:

```bash
docker compose up -d
```

---

## GPU Setup

### NVIDIA (CUDA)

**Requirements:**
- NVIDIA driver 525+ on the host
- [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html) installed

**Install NVIDIA Container Toolkit (Linux):**
```bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo apt update && sudo apt install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

**Start the stack with NVIDIA GPU:**
```bash
docker compose -f docker-compose.yml -f docker-compose.nvidia.yml up -d
```

**Verify GPU is in use:**
```bash
docker exec ollama nvidia-smi
```

---

### AMD (ROCm)

**Requirements:**
- ROCm 5.6+ drivers installed on the host
- Supported GPU: RX 6000 / RX 7000 series, Radeon Pro, Instinct ([full compatibility list](https://rocm.docs.amd.com/en/latest/compatibility/matrix/matrix-support-in-docker-and-virtual-machines.html))
- Current user in the `render` and `video` groups

**Add user to required groups (Linux):**
```bash
sudo usermod -aG render,video $USER
# Log out and back in for the group change to take effect
```

**Install ROCm (Ubuntu example):**
```bash
sudo apt update && sudo apt install -y rocm-hip-sdk
```

**Start the stack with AMD GPU:**
```bash
docker compose -f docker-compose.yml -f docker-compose.amd.yml up -d
```

**Verify GPU is in use:**
```bash
# Check Ollama logs for ROCm/HIP device
docker logs ollama 2>&1 | grep -i "rocm\|hip\|gpu"

# Check from host
rocm-smi
```

---

### CPU Fallback

No GPU configuration needed. Just run the base Compose file:

```bash
docker compose up -d
```

Inference will be slower but fully functional.

---

## LAN Access & Firewall

Open WebUI and n8n bind to `0.0.0.0`, so Docker will publish them on all host interfaces. However, your OS firewall may block inbound connections from other machines.

### Windows — Allow ports through Windows Defender Firewall

Open PowerShell as Administrator and run:

```powershell
# Open WebUI
New-NetFirewallRule -DisplayName "Open WebUI" -Direction Inbound -Protocol TCP -LocalPort 3000 -Action Allow

# n8n
New-NetFirewallRule -DisplayName "n8n" -Direction Inbound -Protocol TCP -LocalPort 5678 -Action Allow
```

Replace `3000` / `5678` with your custom ports if changed.

### Linux — Allow ports with ufw

```bash
sudo ufw allow 3000/tcp comment "Open WebUI"
sudo ufw allow 5678/tcp comment "n8n"
sudo ufw reload
```

### Exposing the Ollama API to the LAN (optional)

The Ollama API is internal-only by default. To expose it, uncomment the `ports` block in `docker-compose.yml`:

```yaml
ollama:
  ports:
    - "0.0.0.0:${OLLAMA_PORT:-11434}:11434"
```

Then also open the firewall port:
```powershell
# Windows
New-NetFirewallRule -DisplayName "Ollama API" -Direction Inbound -Protocol TCP -LocalPort 11434 -Action Allow
```
```bash
# Linux
sudo ufw allow 11434/tcp comment "Ollama API"
```

> **Security note:** Only expose the Ollama API on trusted networks. It has no built-in authentication.

---

## Pulling Your First Model

Once the stack is running, open Open WebUI in your browser and use the model manager to pull a model, **or** pull one directly via CLI:

```bash
# Pull Llama 3.2 3B (lightweight, good for testing)
docker exec ollama ollama pull llama3.2

# Pull Llama 3.1 8B
docker exec ollama ollama pull llama3.1

# List downloaded models
docker exec ollama ollama list
```

Models are stored in the `ollama_data` volume and persist across restarts.

---

## Connecting n8n to Ollama

Inside n8n workflows, you can call the Ollama API directly using the **HTTP Request** node. Ollama is reachable at `http://ollama:11434` from within the Docker network.

**Example — list available models:**

| Field | Value |
|---|---|
| Method | `GET` |
| URL | `http://ollama:11434/api/tags` |

**Example — generate a completion:**

| Field | Value |
|---|---|
| Method | `POST` |
| URL | `http://ollama:11434/api/generate` |
| Body (JSON) | `{ "model": "llama3.2", "prompt": "Hello!", "stream": false }` |

Alternatively, install the [n8n community node for Ollama](https://www.npmjs.com/package/n8n-nodes-ollama) for a purpose-built integration.

---

## Volume Backup & Restore

All persistent data is stored in Docker named volumes.

### Backup

```bash
# Ollama models
docker run --rm -v ollama_data:/data -v $(pwd)/backups:/backup alpine \
  tar czf /backup/ollama_data.tar.gz -C /data .

# Open WebUI data
docker run --rm -v open_webui_data:/data -v $(pwd)/backups:/backup alpine \
  tar czf /backup/open_webui_data.tar.gz -C /data .

# n8n workflows & credentials
docker run --rm -v n8n_data:/data -v $(pwd)/backups:/backup alpine \
  tar czf /backup/n8n_data.tar.gz -C /data .
```

### Restore

```bash
# Stop the stack first
docker compose down

# Restore a volume (example: n8n)
docker run --rm -v n8n_data:/data -v $(pwd)/backups:/backup alpine \
  sh -c "rm -rf /data/* && tar xzf /backup/n8n_data.tar.gz -C /data"

# Start the stack again
docker compose up -d
```

---

## Stopping & Removing the Stack

```bash
# Stop containers (data is preserved)
docker compose down

# Stop and remove all volumes (WARNING: deletes all models, chats, and workflows)
docker compose down -v
```

---

## Troubleshooting

### Containers are not healthy

```bash
# Check container status
docker compose ps

# View logs for a specific service
docker logs ollama
docker logs open-webui
docker logs n8n
```

### Open WebUI cannot connect to Ollama

- Ensure Ollama is healthy: `docker compose ps`
- Verify `OLLAMA_BASE_URL=http://ollama:11434` is set correctly in the Open WebUI container: `docker exec open-webui env | grep OLLAMA`

### n8n webhooks not reachable from external machines

- Confirm `HOST_IP` in `.env` matches your machine's actual LAN IP
- Confirm `WEBHOOK_URL` uses that IP
- Check the firewall rules (see [LAN Access & Firewall](#lan-access--firewall))

### GPU not detected by Ollama

**NVIDIA:**
```bash
# Verify toolkit is configured
nvidia-ctk --version
docker run --rm --gpus all nvidia/cuda:12.0-base-ubuntu22.04 nvidia-smi
```

**AMD:**
```bash
# Verify devices exist
ls /dev/kfd /dev/dri

# Verify group membership
groups $USER   # should include render and video
```

### Port already in use

Change the conflicting port in `.env` (e.g. `OPEN_WEBUI_PORT=3001`) then restart:

```bash
docker compose up -d
```

---

## Project Structure

```
AI-Stack/
├── docker-compose.yml          # Base stack (CPU mode)
├── docker-compose.nvidia.yml   # NVIDIA GPU overlay
├── docker-compose.amd.yml      # AMD ROCm GPU overlay
├── .env                        # Local config (not committed)
├── .env.example                # Template — commit this
├── .gitignore
├── README.md
└── PRD.md                      # Product Requirements Document
```

---

## License

MIT
