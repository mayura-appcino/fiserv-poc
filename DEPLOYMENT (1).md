# Fiserv — Azure VM (Linux) Deployment Guide

A step-by-step guide to deploy this FastAPI application on an Ubuntu-based Azure Virtual Machine.

---

## 1. Project Overview (what you are deploying)

| Item | Value |
|---|---|
| Framework | **FastAPI** (ASGI) |
| Server | **Uvicorn** |
| Entry point | [app.py](app.py) — exposes `app` (FastAPI instance) |
| Default port | **8000** |
| Python version | **3.11** (recommended — compatible with `pydantic 2.12`, `numpy 2.3`, `pandas 2.3`) |
| DB drivers | **pyodbc** (Azure SQL via ODBC) |
| Endpoints | `POST /process-document`, `POST /vendor_comparisons`, `POST /monitoring`, `GET /health` |
| External deps | Azure OpenAI, Azure Document Intelligence, Azure Cognitive Search, Azure Blob, Azure SQL, Appian (REST API only) |

**Linux-specific gotcha:** `pyodbc` needs **Microsoft ODBC Driver 18 for SQL Server** + `unixodbc-dev`.

---

## 2. Provision the Azure VM

### 2.1 Create the VM (Azure Portal or CLI)

Recommended baseline:

| Setting | Value |
|---|---|
| Image | **Ubuntu Server 22.04 LTS** (x64) |
| Size | **Standard_D2s_v5** (2 vCPU, 8 GiB) — bump to D4s for heavy PDF load |
| Disk | 30+ GiB Premium SSD |
| Authentication | SSH public key |
| Public IP | Static (so the DNS / firewall rule does not drift) |

**Azure CLI equivalent:**

```bash
az group create -n fiserv-rg -l centralindia

az vm create \
  -g fiserv-rg -n fiserv-api \
  --image Ubuntu2204 \
  --size Standard_D2s_v5 \
  --admin-username azureuser \
  --ssh-key-values ~/.ssh/id_rsa.pub \
  --public-ip-sku Standard
```

### 2.2 Open network ports (NSG rules)

| Port | Source | Purpose |
|---|---|---|
| 22  | Your IP only | SSH |
| 80  | Any | HTTP (Nginx → will redirect to 443) |
| 443 | Any | HTTPS (Nginx → Uvicorn) |

Do **not** expose 8000 publicly — Nginx will reverse-proxy to it on `localhost`.

```bash
az vm open-port -g fiserv-rg -n fiserv-api --port 80  --priority 1010
az vm open-port -g fiserv-rg -n fiserv-api --port 443 --priority 1020
```

### 2.3 SSH in

```bash
ssh azureuser@<vm-public-ip>
```

---

## 3. Install OS-level dependencies

Run everything below as `azureuser` (with `sudo`).

```bash
sudo apt update && sudo apt upgrade -y

# Python 3.11 + venv + build tools
sudo apt install -y software-properties-common
sudo add-apt-repository -y ppa:deadsnakes/ppa
sudo apt update
sudo apt install -y python3.11 python3.11-venv python3.11-dev \
                    build-essential git curl gnupg ca-certificates \
                    unixodbc unixodbc-dev
```

### 3.1 Install Microsoft ODBC Driver 18 (required by `pyodbc`)

```bash
curl https://packages.microsoft.com/keys/microsoft.asc | sudo tee /etc/apt/trusted.gpg.d/microsoft.asc
curl https://packages.microsoft.com/config/ubuntu/22.04/prod.list | \
     sudo tee /etc/apt/sources.list.d/mssql-release.list
sudo apt update
sudo ACCEPT_EULA=Y apt install -y msodbcsql18 mssql-tools18
```

### 3.2 Install Nginx (reverse proxy)

```bash
sudo apt install -y nginx
sudo systemctl enable --now nginx
```

---

## 4. Deploy the application code

### 4.1 Create an app user and directory layout

```bash
sudo useradd -r -m -d /opt/fiserv -s /bin/bash fiserv
sudo mkdir -p /opt/fiserv/app /opt/fiserv/logs
sudo chown -R fiserv:fiserv /opt/fiserv
```

### 4.2 Copy the code to the VM

From your **local machine** (Windows PowerShell or bash):

```bash
# Option A — via scp (zip first on Windows)
scp -r E:/POC/Fiserv azureuser@<vm-ip>:/tmp/Fiserv

# Option B — via git (preferred)
# ssh in first, then:
sudo -u fiserv git clone <your-repo-url> /opt/fiserv/app
```

If you used `scp`:

```bash
sudo mv /tmp/Fiserv/* /opt/fiserv/app/
sudo chown -R fiserv:fiserv /opt/fiserv/app
```

### 4.3 Fix the Windows-encoded `requirements.txt`

The current [requirements.txt](requirements.txt) is **UTF-16 LE** (each byte is interleaved with `\x00`). `pip` on Linux will fail to parse it. Re-save it as UTF-8 before uploading, or convert on the VM:

```bash
cd /opt/fiserv/app
sudo -u fiserv iconv -f UTF-16 -t UTF-8 requirements.txt -o requirements.utf8.txt
sudo -u fiserv mv requirements.utf8.txt requirements.txt
```

---

## 5. Python virtual environment + install

```bash
sudo -iu fiserv
cd /opt/fiserv/app
python3.11 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip wheel setuptools
pip install -r requirements.txt
```

Sanity check the ODBC driver:

```bash
python -c "import pyodbc; print(pyodbc.drivers())"
# should list: ['ODBC Driver 18 for SQL Server']
```

Exit back to your admin user: `exit`.

---

## 6. Configure environment variables

Create `/opt/fiserv/app/.env` — this is read by `config/config.py` via `python-dotenv`.

```bash
sudo -u fiserv tee /opt/fiserv/app/.env > /dev/null <<'EOF'
# --- Azure OpenAI ---
AZURE_OPENAI_ENDPOINT=https://<your-aoai>.openai.azure.com/
AZURE_OPENAI_KEY=<key>
AZURE_OPENAI_VERSION=2024-10-21
GPT_EMBEDDING_MODEL=text-embedding-3-large
GPT_GENERATION_4i_MINI=gpt-4o-mini
GPT_GENERATION_4O_MINI=gpt-4o-mini
GPT_GENERATION_4O=gpt-4o
GPT_GENERATION_4i_=gpt-4

# --- Azure Document Intelligence ---
AZURE_DOCUMENT_INTELLIGENCE_ENDPOINT=https://<your-docint>.cognitiveservices.azure.com/
AZURE_DOCUMENT_INTELLIGENCE_KEY=<key>

# --- Azure Cognitive Search ---
AI_SEARCH_ENDPOINT=https://<your-search>.search.windows.net
AI_SEARCH_KEY=<key>
INDEX=<index-name>

# --- Azure Blob Storage ---
blob_connection_string=DefaultEndpointsProtocol=https;AccountName=...;AccountKey=...;EndpointSuffix=core.windows.net
storage_account_name=<account>
account_key=<key>

# --- Appian API ---
username=<appian-user>
password=<appian-password>

# --- Azure SQL (pyodbc) ---
AZURE_SQL_CONNECTOR=Driver={ODBC Driver 18 for SQL Server};Server=tcp:<srv>.database.windows.net,1433;Database=<db>;Uid=<user>;Pwd=<pwd>;Encrypt=yes;TrustServerCertificate=no;Connection Timeout=30;
EOF

sudo chmod 600 /opt/fiserv/app/.env
```

> **Secrets hygiene:** for production, move these into **Azure Key Vault** and pull at startup with a VM managed identity. `.env` on disk is fine for staging.

---

## 7. Smoke test the app manually

```bash
sudo -iu fiserv
cd /opt/fiserv/app
source .venv/bin/activate
uvicorn app:app --host 127.0.0.1 --port 8000
```

From a second SSH session:

```bash
curl http://127.0.0.1:8000/health
```

Stop with `Ctrl+C` once healthy.

---

## 8. Run as a systemd service

Create `/etc/systemd/system/fiserv.service`:

```bash
sudo tee /etc/systemd/system/fiserv.service > /dev/null <<'EOF'
[Unit]
Description=Fiserv FastAPI service
After=network.target

[Service]
Type=simple
User=fiserv
Group=fiserv
WorkingDirectory=/opt/fiserv/app
EnvironmentFile=/opt/fiserv/app/.env
Environment="PATH=/opt/fiserv/app/.venv/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
ExecStart=/opt/fiserv/app/.venv/bin/uvicorn app:app \
          --host 127.0.0.1 --port 8000 \
          --workers 2 --proxy-headers --forwarded-allow-ips="*"
Restart=on-failure
RestartSec=5
StandardOutput=append:/opt/fiserv/logs/app.log
StandardError=append:/opt/fiserv/logs/app.err

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now fiserv
sudo systemctl status fiserv
```

Live logs: `sudo journalctl -u fiserv -f` or `tail -f /opt/fiserv/logs/app.log`.

---

## 9. Nginx reverse proxy + HTTPS

### 9.1 Reverse proxy config

```bash
sudo tee /etc/nginx/sites-available/fiserv > /dev/null <<'EOF'
server {
    listen 80;
    server_name <your-domain-or-vm-dns>;

    client_max_body_size 50m;   # PDF uploads

    location / {
        proxy_pass         http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_read_timeout 300s;   # LLM calls can be slow
    }
}
EOF

sudo ln -s /etc/nginx/sites-available/fiserv /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```

### 9.2 HTTPS with Let's Encrypt

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d <your-domain> --agree-tos -m you@example.com --redirect
```

Certbot installs a timer for auto-renewal — verify with `systemctl list-timers | grep certbot`.

---

## 10. Post-deployment verification

```bash
# From your laptop:
curl -sS https://<your-domain>/health
curl -sS -X POST https://<your-domain>/process-document \
     -H 'content-type: application/json' \
     -d '{"document_id":"<test-id>","run":false}'
```

Check:
- `sudo systemctl status fiserv` → `active (running)`
- `sudo systemctl status nginx` → `active (running)`
- Azure Application Insights (Central India) → incoming request traces

---

## 11. Operations cheat-sheet

| Task | Command |
|---|---|
| Restart app | `sudo systemctl restart fiserv` |
| Tail logs | `sudo journalctl -u fiserv -f` |
| Pull new code | `sudo -u fiserv git -C /opt/fiserv/app pull && sudo systemctl restart fiserv` |
| Update deps | `sudo -iu fiserv; cd /opt/fiserv/app; source .venv/bin/activate; pip install -r requirements.txt; exit; sudo systemctl restart fiserv` |
| Edit env | `sudo -u fiserv nano /opt/fiserv/app/.env && sudo systemctl restart fiserv` |
| Rotate logs | add `/opt/fiserv/logs/*.log` to `/etc/logrotate.d/fiserv` |

---

## 12. Common failure modes

| Symptom | Cause | Fix |
|---|---|---|
| `pyodbc.Error: ... Can't open lib 'ODBC Driver 18 ...'` | Driver not installed / wrong name | Re-run section 3.1; check `odbcinst -q -d` |
| `pip` fails parsing `requirements.txt` | File is UTF-16 (Windows) | Convert via `iconv` — section 4.3 |
| 502 Bad Gateway from Nginx | Uvicorn not listening on 8000 | `sudo systemctl status fiserv`; check logs |
| LLM calls time out | `proxy_read_timeout` too low | Already set to 300s in section 9.1 — raise further if needed |
| Permission denied on `format/` / `documents/` | `WorkingDirectory` not owned by `fiserv` | `sudo chown -R fiserv:fiserv /opt/fiserv/app` |

---

## 13. Hardening checklist (before production)

- [ ] Move `.env` secrets to **Azure Key Vault** + VM managed identity
- [ ] Restrict SSH NSG rule to office/VPN IPs only
- [ ] Replace `allow_origins=["*"]` in [app.py:18](app.py:18) with an allowlist
- [ ] Remove the hard-coded Application Insights key from `config/config.py` and read from env
- [ ] Enable Azure Defender for Cloud on the VM
- [ ] Configure `logrotate` for `/opt/fiserv/logs/*`
- [ ] Set up Azure Backup for the VM disk
- [ ] Add a `/readyz` endpoint that checks all downstream services, and wire it into an Azure Load Balancer health probe
