# Multi-Pi LiveKit WebRTC Streaming

Real-time multi-camera video streaming platform for Raspberry Pi edge devices using **LiveKit SFU**, an **Express (Node.js)** token/static server, and a **plain HTML + LiveKit JS SDK** viewer dashboard—hosted on **AWS EC2** with **PM2**, **systemd**, and **Caddy (HTTPS/WSS)**.

---

## Architecture Overview

**Video streams never pass through the Express backend.**

```text
Raspberry Pi (USB Camera)
   │
   ├── 1. GET /api/edge/token?deviceId=pi-patient-01 ──▶ Express Backend (:5001)
   │                                                           │ (issues JWT + serves frontend/)
   └── 2. WebSocket + SRTP/UDP (:7880 / :7882) ────────▶ LiveKit SFU (:7880 WS, :7882 UDP)
                                                               ▲
Browser Viewer                                                 │
   ├── 1. Loads dashboard (/) or player (/:deviceId) ──────────┘ (via Express :5001)
   ├── 2. GET /api/config & /api/viewer/token ─────────▶ Express Backend (:5001)
   └── 3. WebSocket + SRTP/UDP (:7880 / :7882) ────────▶ LiveKit SFU
```

- **Backend + Frontend (`backend/server.js`)**: Express runs on port `5001`. It issues signed LiveKit JWT tokens (`/api/*`) and serves the `frontend/` HTML files directly—there is no separate frontend web server or build step.
- **Media Server (`livekit-server`)**: LiveKit SFU runs as a `systemd` service on port `7880` (WebSocket signaling) and `7882/udp` (encrypted WebRTC media).
- **Reverse Proxy (`caddy`)**: Terminates TLS (`https://` and `wss://`) on port `443` and proxies web traffic to `localhost:5001` and LiveKit signaling to `localhost:7880`.

---

## Repository Structure

```text
├── backend/
│   ├── server.js            # Express API (JWT tokens, room list) + static frontend server
│   ├── livekit.yaml         # LiveKit SFU configuration
│   ├── package.json         # Node.js dependencies
│   ├── .env.example         # Example environment variables
│   └── scripts/
│       └── test-tokens.js   # Token endpoint smoke test
├── frontend/
│   ├── index.html           # Multi-Pi live dashboard (served at /)
│   └── player.html          # Direct fullscreen stream player (served at /:deviceId)
├── Pi_Setup/
│   ├── lk-publisher.py      # Active Python LiveKit SDK camera publisher for Raspberry Pi
│   ├── check-setup.sh       # Pi camera & OS diagnostic helper
│   └── Pi_End_to_End_Setup.md # Complete Pi CM4 flashing & streaming setup guide
├── scripts/
│   └── setup-domain.sh      # Automated Caddy HTTPS/WSS setup script
└── setup-ec2.sh             # Automated EC2 bootstrap script
```

---

## EC2 Deployment Guide (Backend + Frontend + LiveKit SFU)

Follow this guide to host the full backend, frontend, and LiveKit media server on a fresh **AWS EC2** instance (tested on **Ubuntu 22.04 / 24.04 LTS**, `t3.small` or larger).

### 1. Configure AWS EC2 Security Group

Before running any scripts, open the following **Inbound Rules** in your EC2 instance's Security Group:

| Port | Protocol | Source | Purpose |
| :--- | :--- | :--- | :--- |
| `22` | TCP | Your IP | SSH access |
| `80` | TCP | `0.0.0.0/0` | HTTP & Let's Encrypt SSL challenge (Caddy) |
| `443` | TCP | `0.0.0.0/0` | HTTPS Dashboard/API & WSS LiveKit signaling (Caddy) |
| `7881` | TCP | `0.0.0.0/0` | LiveKit RTC over TCP fallback |
| `7882` | **UDP** | `0.0.0.0/0` | **LiveKit WebRTC media (CRITICAL: must be UDP)** |
| `5001` | TCP | `0.0.0.0/0` | *(Optional)* Direct HTTP access to Express without Caddy |
| `7880` | TCP | `0.0.0.0/0` | *(Optional)* Direct `ws://` access to LiveKit without Caddy |

> [!IMPORTANT]
> If `7882/UDP` is blocked in the AWS Security Group, streams will connect to signaling but display a **black video screen**.

---

### 2. Configure DNS (Recommended for HTTPS/WSS)

Create two DNS **A records** pointing to your EC2 **Public IPv4 address** (Elastic IP recommended so it doesn't change across reboots):

- `vid.<your-domain.com>` → `<EC2_PUBLIC_IP>` (serves the Frontend Dashboard & Express API)
- `livekit.<your-domain.com>` → `<EC2_PUBLIC_IP>` (serves LiveKit `wss://` signaling)

Wait for DNS propagation before setting up Caddy in Step 6.

---

### 3. Clone the Repository on EC2

SSH into your EC2 instance and clone your repository:

```bash
git clone <YOUR_GIT_REPO_URL>
cd <YOUR_REPO_FOLDER>
```

---

### 4. Option A — Quick Automated Setup (Review Config First)

The repo includes [`setup-ec2.sh`](setup-ec2.sh) and [`scripts/setup-domain.sh`](scripts/setup-domain.sh). Because they contain example domain/IP/directory values from the original environment, update those variables before running them:

1. Edit [`setup-ec2.sh`](setup-ec2.sh):
   - Set `DOMAIN` to your web domain (e.g., `vid.example.com`) or EC2 public IP.
   - Set `EC2_IP` to your EC2 public IP.
   - *(Recommended for production)* Change `LIVEKIT_API_KEY` and `LIVEKIT_API_SECRET` to strong random values in both the `.env` block and `livekit.yaml` block.
2. Run the bootstrap script:
   ```bash
   sudo bash setup-ec2.sh
   ```
3. If using HTTPS/WSS domains, edit [`scripts/setup-domain.sh`](scripts/setup-domain.sh):
   - Update `DOMAIN_WEB` and `DOMAIN_RTC` to your two DNS A-record domains.
   - Update `cd /home/ubuntu/Webrtc_pi/backend` to match your actual cloned repository path (e.g., `/home/ubuntu/<YOUR_REPO_FOLDER>/backend`).
4. Run the domain/SSL script:
   ```bash
   sudo bash scripts/setup-domain.sh
   ```

---

### 5. Option B — Manual Step-by-Step Setup (Full Control)

If you prefer setting up each piece cleanly yourself (or troubleshooting an existing server), follow these steps on the EC2 instance:

#### Step 5.1: Install Node.js 20, PM2, and LiveKit Server

```bash
sudo apt-get update
sudo apt-get install -y curl git wget build-essential

# Install Node.js 20
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install PM2 globally
sudo npm install -g pm2

# Install LiveKit SFU binary (/usr/local/bin/livekit-server)
curl -sSL https://get.livekit.io | bash
```

#### Step 5.2: Configure Backend & LiveKit

Navigate to `backend/` and install dependencies:

```bash
cd ~/$(basename "$(pwd)")/backend 2>/dev/null || cd backend
npm install
```

Create `backend/.env`:

```env
LIVEKIT_API_KEY=your_api_key
LIVEKIT_API_SECRET=your_strong_secret_key
PORT=5001
LIVEKIT_URL=http://127.0.0.1:7880
LIVEKIT_WS_URL=wss://livekit.example.com
```

> If testing without a domain/SSL first, set `LIVEKIT_WS_URL=ws://<EC2_PUBLIC_IP>:7880`.

Update `backend/livekit.yaml` (must use the **exact same** API key and secret as `.env`, and **`use_external_ip: true`**):

```yaml
port: 7880
rtc:
  tcp_port: 7881
  udp_port: 7882
  use_external_ip: true
keys:
  your_api_key: "your_strong_secret_key"
```

> [!WARNING]
> `use_external_ip: true` is mandatory on AWS EC2. Without it, LiveKit advertises the private VPC IP (`172.31.x.x`), and external browsers/Pis will fail to stream video.

#### Step 5.3: Start Backend + Frontend with PM2

Run from inside `backend/`:

```bash
pm2 start server.js --name webrtc-backend
pm2 save
pm2 startup
```

Copy and execute the `sudo env PATH=...` command printed by `pm2 startup` so the backend survives EC2 reboots.

> [!NOTE]
> **Avoid mixed `sudo` vs non-`sudo` PM2 lists:** Run PM2 consistently as the same user (either always `ubuntu` without `sudo`, or always `sudo pm2 ...`). Starting `webrtc-backend` as both `ubuntu` and `root` will cause the second process to crash with `EADDRINUSE: address already in use 0.0.0.0:5001`.

#### Step 5.4: Start LiveKit SFU with `systemd`

Create `/etc/systemd/system/livekit.service` (replace `<PATH_TO_REPO>` and `<USER>`—typically `/home/ubuntu/<repo>` and `ubuntu`):

```bash
sudo bash -c 'cat <<EOF > /etc/systemd/system/livekit.service
[Unit]
Description=LiveKit Server
After=network.target

[Service]
ExecStart=/usr/local/bin/livekit-server --config /home/ubuntu/<YOUR_REPO_FOLDER>/backend/livekit.yaml
Restart=always
User=ubuntu
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
EOF'

sudo systemctl daemon-reload
sudo systemctl enable livekit
sudo systemctl restart livekit
```

Verify LiveKit is running:

```bash
sudo systemctl status livekit
```

---

### 6. Enable HTTPS & WSS with Caddy

Install Caddy on Ubuntu/Debian:

```bash
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --yes --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install -y caddy
```

Configure `/etc/caddy/Caddyfile` with your domains:

```caddyfile
vid.example.com {
    reverse_proxy localhost:5001
}

livekit.example.com {
    reverse_proxy localhost:7880
}
```

Restart Caddy and verify SSL certificate provisioning:

```bash
sudo systemctl restart caddy
sudo journalctl -u caddy --no-pager | tail -n 20
```

Make sure `LIVEKIT_WS_URL` in `backend/.env` matches `wss://livekit.example.com`, then restart the backend:

```bash
pm2 restart webrtc-backend --update-env
```

---

### 7. Verify EC2 Deployment

Run these checks on your EC2 instance:

```bash
# 1. Express backend + frontend static server
curl -s http://127.0.0.1:5001/health
curl -s http://127.0.0.1:5001/api/config

# 2. LiveKit SFU signaling server
curl -s http://127.0.0.1:7880/

# 3. Process status
pm2 list
sudo systemctl status livekit caddy
```

Then open in your browser:
- **Multi-Pi Dashboard:** `https://vid.example.com/`
- **Direct Fullscreen Stream Player:** `https://vid.example.com/pi-patient-01` (matches any `DEVICE_ID`)

---

## Connecting Raspberry Pi Publishers

For flashing a new Raspberry Pi CM4 and configuring the auto-start `webrtc-stream` service, see [`Pi_Setup/Pi_End_to_End_Setup.md`](Pi_Setup/Pi_End_to_End_Setup.md).

On each Raspberry Pi, set `BACKEND_URL` and `LIVEKIT_URL` in `/etc/systemd/system/webrtc-stream.service` to point to your EC2 domains (with a unique `DEVICE_ID` per Pi, e.g., `pi-patient-01`, `pi-patient-02`):

```ini
Environment="BACKEND_URL=https://vid.example.com"
Environment="LIVEKIT_URL=wss://livekit.example.com"
Environment="DEVICE_ID=pi-patient-01"
```

---

## Backend API Reference

| Method & Path | Purpose |
| :--- | :--- |
| `GET /` | Serves `frontend/index.html` (multi-Pi dashboard) |
| `GET /:deviceId` | Serves `frontend/player.html` (fullscreen viewer for one device) |
| `GET /api/edge/token?deviceId=<id>` | Issues publish-only JWT for a Raspberry Pi |
| `GET /api/viewer/token?patientId=<id>` | Issues subscribe-only JWT for a browser viewer |
| `GET /api/rooms` | Lists active LiveKit rooms and publisher counts |
| `GET /api/config` | Returns `{ livekitUrl }` (`LIVEKIT_WS_URL`) for browser clients |
| `GET /health` | Health check (`{ status: "ok", ts }`) |

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| `EADDRINUSE: 0.0.0.0:5001` | Backend started twice (e.g., once with `sudo pm2` and once as `ubuntu`) | Check `pm2 list` and `sudo pm2 list`; delete the duplicate instance (`pm2 delete <id> && pm2 save`). |
| Pi logs `signal connection timed out` | LiveKit is stopped, Caddy/SSL isn't ready, or port `443`/`7880` is blocked | Check `sudo systemctl status livekit caddy` and verify AWS Security Group inbound rules. |
| Stream connects but video stays black | `7882/UDP` blocked or `use_external_ip` is `false` | Open `7882/UDP` in AWS Security Group and set `use_external_ip: true` in `backend/livekit.yaml`, then `sudo systemctl restart livekit`. |
| `401 Unauthorized` from LiveKit | Key/secret mismatch between `.env` and `livekit.yaml` | Ensure `LIVEKIT_API_KEY` & `LIVEKIT_API_SECRET` in `backend/.env` match `keys:` in `backend/livekit.yaml`. |
| Dashboard shows `Backend offline` | Express process crashed or wrong proxy port | Run `pm2 logs webrtc-backend` (or `sudo pm2 logs webrtc-backend`) and verify Caddy proxies to `localhost:5001`. |
