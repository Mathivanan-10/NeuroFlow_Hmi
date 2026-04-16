<<<<<<< HEAD
# NeuroFlow HMI — Deployment Guide

Visual flow-based operator dashboard for industrial mobile robots built on Node-RED.  
Features: Digital Twin, Live Sensor Gauges, Robot Controls, Automation Templates, AI Agent, MQTT publishing.

---

## Quick Start (Docker — Recommended)

### Prerequisites
- Docker ≥ 20.x
- Docker Compose ≥ 2.x

### 1. Clone / copy files

```
neuroflow-deploy/
├── flows.json
├── package.json
├── settings.js
├── Dockerfile
├── docker-compose.yml
├── .env.example
└── mosquitto/
    └── mosquitto.conf
```

### 2. Set environment variables

```bash
cp .env.example .env
# Edit .env — change CREDENTIAL_SECRET before going to production
```

### 3. Build and run

```bash
docker compose up --build -d
```

### 4. Open the dashboard

| URL | What |
|-----|------|
| `http://localhost:1880/ui` | **Operator Dashboard** (use this) |
| `http://localhost:1880/` | Node-RED flow editor |

---

## Local / Manual Deployment (No Docker)

### Prerequisites
- Node.js ≥ 18.x  (`node --version` to check)
- npm ≥ 8.x

### Steps

```bash
# 1. Install dependencies
npm install

# 2. Copy flows + settings to Node-RED user directory
mkdir -p ~/.node-red
cp flows.json ~/.node-red/flows.json
cp settings.js ~/.node-red/settings.js

# 3. Start
npm start
```

Dashboard available at `http://localhost:1880/ui`

---

## Project Structure

```
flows.json       Node-RED flow — all HMI logic lives here
settings.js      Node-RED runtime config (port, auth, logging)
package.json     Node.js deps: node-red + node-red-dashboard
Dockerfile       Two-stage Docker image (builder + runtime, non-root)
docker-compose   Orchestrates NeuroFlow + Mosquitto MQTT broker
mosquitto/       MQTT broker config (used by the MQTT publish nodes)
```

---

## Architecture

```
Inject (1.5s tick)
    └─► Sensor Simulator  ── global context (robot_state) ──┐
                                                             ↓
                              Robot Command Handler ─────────┘
                              Template Handler ───────────────┘
                              Speed Handler ──────────────────┘

Sensor Simulator
    ├─► Battery / Temp / Vib / Speed / Risk gauges
    ├─► Sensor Trend chart
    ├─► Alert Engine → Notifications + Alert list
    ├─► MQTT Publisher → neuroflow/sensors (localhost:1883)
    └─► Flow Rule Engine (3s tick) → Flow Log

UI Buttons → Robot Command Handler (start/stop/estop/manual/reset/dock/patrol/spin/waypoint)
UI Text Input → AI Response Engine → AI text display
Inject (5s) → Agent Monitor → AI Agent status display
```

---

## Bug Fixed (from original source)

**`sensor_sim` used `context.state` (function-local) while all command handlers read/wrote `context.global`.  
Result: all buttons (start/stop/patrol/dock/etc.) had zero effect.**  
Fix: `sensor_sim` now uses `context.global.get/set('robot_state')` — the same store all other nodes use.

---

## MQTT Topics

| Topic | Direction | Payload |
|-------|-----------|---------|
| `neuroflow/sensors` | Publish (every 1.5s) | JSON: vib, temp, battery, speed, zone, state, riskScore, ts |
| `neuroflow/status` | Publish (birth/will) | `online` / `offline` |

Broker: `localhost:1883` (or the `mosquitto` container in Docker).

---

## Production Checklist

- [ ] Change `CREDENTIAL_SECRET` in `.env`
- [ ] Enable `adminAuth` in `settings.js` (uncomment and generate password hash)
- [ ] Put a reverse proxy (nginx / Caddy) in front on port 80/443 with TLS
- [ ] Set `allow_anonymous false` in `mosquitto.conf` and configure a password file

---

## Ports

| Port | Service |
|------|---------|
| 1880 | Node-RED (editor + /ui dashboard) |
| 1883 | MQTT (Mosquitto) |
| 9001 | MQTT over WebSocket (Mosquitto) |
=======
# NeuroFlow_Hmi
>>>>>>> e6219c54ba176c9f859bbeae24e6183804dc4513
