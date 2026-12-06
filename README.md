# Observability for DevOps

A self-hosted, production-style observability stack running on Docker Compose. It instruments a live Python/Django application (`notes-app`) with **OpenTelemetry** and routes **metrics, logs, and distributed traces** into **Prometheus, Loki, and Grafana Tempo**, with automated **Grafana** dashboards and **Alertmanager / SMTP** alerting.

---

I built this project to practice wiring all three pillars of observability together without changing application code:
- **Zero-code auto-instrumentation** using OpenTelemetry (`opentelemetry-instrument`) over OTLP.
- **Trace-to-Log correlation** so a slow span in Tempo jumps straight to the exact Python log line in Loki via `trace_id`.
- **Dashboards as Code** using Grafana provisioning so the entire UI rebuilds cleanly from Git.
- **Active alerting** with Prometheus rules, Alertmanager, and Grafana SMTP email notifications tested under real CPU and error load.

---

## Tech Stack & Skills Demonstrated

| Category | Tools & Technologies |
| :--- | :--- |
| **Telemetry & Instrumentation** | OpenTelemetry (OTel Collector, OTLP gRPC/HTTP, Auto-Instrumentation) |
| **Metrics & Infrastructure** | Prometheus, PromQL, Node Exporter (Host OS), cAdvisor (Docker Containers) |
| **Logging** | Grafana Loki, LogQL, Structured Metadata (`trace_id` correlation) |
| **Distributed Tracing** | Grafana Tempo, TraceQL, Span Waterfall Analysis |
| **Visualization & Alerting** | Grafana (Provisioned Dashboards as Code), Alertmanager, Gmail SMTP |
| **Containerization & App** | Docker, Docker Compose v2, Python, Django REST Framework, Bash (`traffic.sh`) |

---

## System Architecture

> Save the architecture diagram image in `assets/screenshots/architecture.png` (or update the path below) to display it alongside the native GitHub Mermaid diagram.

![Observability Stack Architecture](assets/screenshots/architecture.png)

```mermaid
flowchart LR
    subgraph Sources["Data Sources"]
        App["Notes App (:8000)<br/>Django + OTel Auto-Instrumentation"]
        Node["Node Exporter (:9100)<br/>Host CPU / RAM / Disk"]
        CAdv["cAdvisor (:8080)<br/>Container Metrics"]
    end

    subgraph Collection["Collection & Routing"]
        OTel["OTel Collector<br/>:4317 (gRPC) / :4318 (HTTP)"]
    end

    subgraph Storage["Storage Backends"]
        Prom[("Prometheus (:9090)<br/>Metrics")]
        Tempo[("Tempo (:3200)<br/>Traces")]
        Loki[("Loki (:3100)<br/>Logs")]
    end

    subgraph Output["Visualization & Alerting"]
        Grafana["Grafana (:3000)<br/>Dashboards & Explore"]
        AM["Alertmanager (:9093)<br/>Alert Routing & SMTP"]
    end

    App -->|OTLP Metrics, Logs, Traces| OTel
    OTel -->|Metrics| Prom
    OTel -->|Traces| Tempo
    OTel -->|Logs| Loki
    Prom -.->|Scrape 15s| Node
    Prom -.->|Scrape 15s| CAdv
    Prom -->|PromQL| Grafana
    Tempo -->|TraceQL| Grafana
    Loki -->|LogQL| Grafana
    Prom -->|Firing Alerts| AM
```

### How Data Flows
1. **Application Telemetry:** `notes-app` emits metrics, traces, and `trace_id`-stamped logs over OTLP to the **OpenTelemetry Collector**.
2. **Infrastructure Telemetry:** **Prometheus** directly scrapes host metrics from **Node Exporter** and container metrics from **cAdvisor** every 15 seconds.
3. **Storage & Querying:** The OTel Collector batches and exports each signal to its dedicated backend (**Prometheus**, **Tempo**, and **Loki**).
4. **Unified UI & Alerts:** **Grafana** queries all three backends from one screen, while **Prometheus** and **Grafana Alerting** evaluate thresholds and route firing alerts to **Alertmanager** and email.

---

## Project Structure

```text
Observability-for-devops/
├── alertmanager/           # Alertmanager routing configuration
├── assets/
│   └── screenshots/        # Verified UI, trace-to-log, and alert screenshots
├── grafana/
│   └── provisioning/
│       ├── datasources/    # Auto-provisioned Prometheus, Loki, Tempo (with Trace-to-Logs)
│       └── dashboards/     # Dashboards-as-Code YAML + JSON definitions
├── loki/                   # Loki storage and retention configuration
├── notes-app/              # Sample Django REST API wrapped with OpenTelemetry
├── otel-collector/         # OTLP receivers, batch processors, and exporters
├── prometheus/             # Alerting rules (HighErrorRate, TargetDown)
├── scripts/
│   └── traffic.sh          # Traffic generator for normal load & error injection
├── tempo/                  # Grafana Tempo trace storage configuration
├── docker-compose.yml      # Full multi-container stack definition
└── prometheus.yml          # Prometheus scrape targets and global intervals
```

---

## Quick Start

### Prerequisites
- Docker & Docker Compose v2
- At least 4 GB of available RAM
- Free local ports: `3000`, `3100`, `4317`, `4318`, `8000`, `8080`, `9090`, `9093`

### 1. Clone and Launch
```bash
git clone https://github.com/Ashish-6-24/Observability-for-devops.git
cd Observability-for-devops
docker compose up -d --build
```

Verify all containers are healthy:
```bash
docker compose ps
```

### 2. Generate Live Traffic
Run the included traffic script to populate dashboards, logs, and traces:
```bash
chmod +x scripts/traffic.sh
./scripts/traffic.sh
```

### 3. Access the Services
| Service | URL | Credentials / Notes |
| :--- | :--- | :--- |
| **Grafana** | `http://localhost:3000` | `admin` / `admin` (lands on *Start Here* dashboard) |
| **Notes App** | `http://localhost:8000` | Sample Django REST API (`/api/notes/`) |
| **Prometheus** | `http://localhost:9090` | Targets (`/targets`) & Alert rules (`/alerts`) |
| **Alertmanager** | `http://localhost:9093` | Active firing alerts |
| **cAdvisor** | `http://localhost:8080` | Real-time Docker container stats |

---

## Screenshots & Live Verification

### 1. Provisioned Start Here Dashboard
All dashboards and data sources load automatically on startup—no manual UI imports needed.
![Grafana Start Here Dashboard](assets/screenshots/01-start-here.png)

### 2. Application RED Metrics (Rate, Errors, Duration)
Tracks live request rate, HTTP error percentage, and p95 latency for `notes-app` using PromQL histograms.
![Notes App RED Dashboard](assets/screenshots/02-notes-app-red.png)

### 3. Trace-to-Logs Correlation (Tempo → Loki)
Clicking **Logs for this trace** on a Tempo span opens Loki in split-screen and filters by `trace_id`, pinpointing the exact Python file, function, and line number.
![Trace to Logs Correlation](assets/screenshots/03-trace-to-logs.png)

### 4. Centralized Application Logs (Loki)
Querying structured application logs with LogQL (`{service_name="notes-app"}`).
![Loki Logs](assets/screenshots/04-logs.png)

### 5. OpenTelemetry Collector Health
Monitors OTLP ingestion, batching, and export throughput across all three telemetry pipelines.
![OTel Collector Dashboard](assets/screenshots/05-otel-collector.png)

### 6. Alerting in Action
Tested end-to-end by injecting error traffic (`./scripts/traffic.sh errors 150`) and host CPU load (`stress-ng`) to verify `Normal → Pending → Firing` transitions and SMTP email delivery.
![Alerting Verification](assets/screenshots/06-alert.png)

---

## Testing Alerts Yourself

Trigger a high error rate alert (`HighErrorRate`):
```bash
./scripts/traffic.sh errors 150
```
Watch the alert transition at `http://localhost:9090/alerts` and `http://localhost:9093`, then restore healthy traffic:
```bash
./scripts/traffic.sh normal 120
```

*(Optional)* Enable Grafana SMTP email alerts by adding a local `.env` file (excluded from Git via `.gitignore`):
```env
GRAFANA_SMTP_USER=your.email@gmail.com
GRAFANA_SMTP_PASSWORD=your_16_char_app_password
```

---

## Clean Up

Stop all containers and remove local volumes:
```bash
docker compose down -v
```

---


