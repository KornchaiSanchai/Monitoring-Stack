# Automated Multi-Tier Infrastructure Monitoring & Alerting Stack

A containerized, multi-tier observability and alerting stack built with **Docker Compose**, **Prometheus**, **Alertmanager**, **Grafana**, **Node Exporter**, **cAdvisor**, and **Blackbox Exporter**. Designed to monitor host resources, container metrics, and HTTP service availability in real time, with automated alert routing to **Discord**.

## Architecture

```mermaid
flowchart LR
    subgraph Targets["Monitored Targets & Exporters"]
        NE["Node Exporter (:9100)<br/>Host CPU / RAM / Disk"]
        CA["cAdvisor (:8081)<br/>Container Metrics"]
        NG["Nginx Target (:8080)<br/>Web Service"]
        BB["Blackbox Exporter (:9115)<br/>HTTP 2xx Probe"]
        NG --> BB
    end

    subgraph Core["Monitoring & Alerting Core"]
        PM["Prometheus (:9090)<br/>Time-Series DB & Rule Engine"]
        AM["Alertmanager (:9093)<br/>Grouping & Routing"]
    end

    subgraph Output["Visualization & Notification"]
        GF["Grafana (:3000)<br/>Provisioned Dashboards"]
        DC["Discord Webhook<br/>FIRING / RESOLVED Alerts"]
    end

    NE -->|Scrape 15s| PM
    CA -->|Scrape 15s| PM
    BB -->|Probe 15s| PM
    PM -->|PromQL| GF
    PM -->|Alert v2 API| AM
    AM -->|Webhook| DC
```

## Tech Stack & Service Ports

| Service | Image | Host Port | Purpose |
| :--- | :--- | :---: | :--- |
| **Prometheus** | `prom/prometheus:latest` | `9090` | Metric scraping, TSDB storage (15d retention), and alert evaluation |
| **Alertmanager** | `prom/alertmanager:latest` | `9093` | Alert deduplication, grouping, and Discord webhook dispatch |
| **Grafana** | `grafana/grafana:latest` | `3000` | Real-time dashboards with IaC datasource & dashboard provisioning |
| **Node Exporter** | `prom/node-exporter:latest` | `9100` | Linux host-level hardware and OS metrics |
| **cAdvisor** | `ghcr.io/google/cadvisor:0.56.1` | `8081` | Per-container CPU, memory, and network resource usage |
| **Blackbox Exporter** | `prom/blackbox-exporter:latest` | `9115` | External HTTP 2xx availability probing |
| **Nginx Target** | `nginx:alpine` | `8080` | Sample web application target for availability & failover testing |

## Project Structure

```text
monitoring-stack/
├── .gitignore
├── docker-compose.yml
├── prometheus/
│   ├── prometheus.yml                 # Scrape configs & Alertmanager v2 integration
│   └── alert_rules.yml                # PromQL alerting rules
├── blackbox/
│   └── blackbox.yml                   # HTTP 2xx probe module
├── alertmanager/
│   ├── alertmanager.yml               # Alert routing & Discord template
│   └── discord_webhook.txt.example    # Secret template (real webhook gitignored)
├── grafana/
│   └── provisioning/
│       ├── datasources/prometheus.yml # Auto-configured Prometheus datasource
│       └── dashboards/                # Dashboard provider & JSON exports
└── docs/
    └── images/                        # Screenshots for documentation
```

## Quick Start

### Prerequisites
* Linux Host or WSL2 (Ubuntu) with Docker Engine & Docker Compose v2
* A Discord channel Webhook URL

### 1. Clone the Repository
```bash
git clone [https://github.com/KornchaiSanchai/monitoring-stack.git](https://github.com/KornchaiSanchai/monitoring-stack.git)
cd monitoring-stack
```

### 2. Configure the Discord Webhook Secret
Create `alertmanager/discord_webhook.txt` from the template and paste your webhook URL (single line, no trailing spaces):
```bash
cp alertmanager/discord_webhook.txt.example alertmanager/discord_webhook.txt
printf '%s' '[https://discord.com/api/webhooks/YOUR_ID/YOUR_TOKEN](https://discord.com/api/webhooks/YOUR_ID/YOUR_TOKEN)' > alertmanager/discord_webhook.txt
chmod 644 alertmanager/discord_webhook.txt
```

### 3. Validate Configurations & Deploy
```bash
# Lint Prometheus & Alertmanager configs before startup
docker compose run --rm --entrypoint promtool prometheus check config /etc/prometheus/prometheus.yml
docker compose run --rm --entrypoint promtool prometheus check rules /etc/prometheus/alert_rules.yml
docker compose run --rm --entrypoint amtool alertmanager check-config /etc/alertmanager/alertmanager.yml

# Start the entire stack
docker compose up -d
docker compose ps
```

### 4. Access Dashboards
* **Prometheus Targets:** `http://localhost:9090/targets` (verify all targets are `UP`)
* **Alertmanager UI:** `http://localhost:9093`
* **Grafana UI:** `http://localhost:3000` (default credentials: `admin` / `admin`)
  * Import **Node Exporter Full** (`ID: 1860`) and **cAdvisor Exporter** (`ID: 14282` or `19792`).

> **Hot-Reloading Configs:** Prometheus is started with `--web.enable-lifecycle`. After editing `prometheus.yml` or `alert_rules.yml`, apply changes without downtime using:
> ```bash
> curl -X POST http://localhost:9090/-/reload
> ```

## Configured Alert Rules

| Alert Name | Condition (PromQL) | Duration | Severity |
| :--- | :--- | :---: | :---: |
| `InstanceDown` | `up == 0` | `1m` | `critical` |
| `WebsiteDown` | `probe_success{job="blackbox-http"} == 0` | `30s` | `critical` |
| `HighCpuUsage` | Host CPU utilization `> 80%` | `2m` | `warning` |
| `LowMemoryAvailable` | Available RAM `< 15%` | `2m` | `warning` |
| `LowDiskSpace` | Non-tmpfs/overlay disk free `< 15%` | `5m` | `warning` |

## Chaos Testing & Verification

1. **Simulate Web Outage (`WebsiteDown`):**
   ```bash
   docker stop nginx-target
   # Verify FIRING alert in Discord after ~40s, then recover:
   docker start nginx-target
   ```
2. **Simulate Exporter Failure (`InstanceDown`):**
   ```bash
   docker stop node-exporter
   # Verify FIRING alert after ~70s, then recover:
   docker start node-exporter
   ```
3. **Simulate High CPU Load (`HighCpuUsage`):**
   ```bash
   docker run --rm --name cpu-stress alpine sh -c \
     "apk add --no-cache stress-ng && stress-ng --cpu \$(nproc) --timeout 180s"
   ```

## Troubleshooting Log (Real Issues Resolved)

Documenting real infrastructure problems encountered and resolved during deployment:

1. **Alertmanager Secret File `permission denied`**
   * **Symptom:** `InstanceDown` fired in Prometheus, but Alertmanager logged `open /etc/alertmanager/discord_webhook.txt: permission denied`.
   * **Root Cause:** The host file was restricted to `chmod 600` owned by the host user, while the `prom/alertmanager` container runs as non-root user `nobody` (UID `65534`).
   * **Fix:** Adjusted file permissions to `chmod 644` (read-only mount `:ro` inside container) and restarted Alertmanager.

2. **Node Exporter Crash Loop on WSL2 (`readlink /host/proc/self: no such file or directory`)**
   * **Symptom:** `node-exporter` repeatedly panicked on startup, triggering `InstanceDown`.
   * **Root Cause:** Mounting `/proc` to `/host/proc` across mismatched PID namespaces prevented `node_exporter` from resolving its own process symlink.
   * **Fix:** Enabled `pid: host` in `docker-compose.yml` and removed the redundant `/proc` bind mount so the exporter reads host process metrics natively.

3. **cAdvisor Missing Per-Container Metrics (`No data` in Grafana)**
   * **Symptom:** `/metrics` exposed only the root cgroup (`id="/"`), leaving Grafana container panels empty.
   * **Root Cause:** Combination of Docker Desktop's `overlayfs` (containerd image store) incompatibility with cAdvisor container discovery and private Cgroup v2 namespace isolation (`cgroupns`).
   * **Fix:** Added `cgroup: host` and mounted `/sys/fs/cgroup` + `/var/run/docker.sock` in `docker-compose.yml`, and switched Docker's storage driver to `overlay2`.
