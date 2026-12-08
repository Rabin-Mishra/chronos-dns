# Chronos-DNS 🌐

> An open-source, security-hardened measurement system that compares the latency, reliability and TLS certificate health of plaintext DNS, DNS-over-TLS (DoT) and DNS-over-HTTPS (DoH) across six public resolvers.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20729608.svg)](https://doi.org/10.5281/zenodo.20729608)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-asyncio-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-4169E1?logo=postgresql&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Cloud-F46800?logo=grafana&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-AWS-7B42BC?logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-hardening-EE0000?logo=ansible&logoColor=white)
![CI](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

📄 **Preprint (version 2, December 2026):** Rabin Mishra, *Chronos-DNS: An Open-Source, Distributed Telemetry Fabric for Auditing Encrypted DNS Performance and Security*, Zenodo. [doi.org/10.5281/zenodo.24971520](https://doi.org/10.5281/zenodo.24971520) · all versions: [doi.org/10.5281/zenodo.20729608](https://doi.org/10.5281/zenodo.20729608)

![Chronos-DNS Telemetry Dashboard](https://raw.githubusercontent.com/Rabin-Mishra/chronos-dns/main/assets/grafana_dashboard.png)

---

## Key results (16 June – 17 July 2026)

| | |
|---|---|
| Measurements collected | **1,841,868** over about a month, from two hosts (AWS EC2 and a Hugging Face Docker Space) |
| Reliability where reachable | **98.7–100 %** success on EC2 for every resolver and transport, except two DoH endpoints that reject HTTP/1.1 |
| DoT blocked on a cloud platform | **All 177,930** DoT checks from the Hugging Face Space failed (TCP port 853 unreachable), while DoH on port 443 and plain DNS succeeded |
| DoT handshake (median) | **8–12 ms** for Google, Cloudflare and Quad9; **61–128 ms** for Mullvad, CleanBrowsing and AdGuard |
| Certificate monitoring | Captured **two certificate renewals**, one after the certificate fell below the 14-day alert threshold |

Full analysis, figures and limitations are in the [preprint](https://doi.org/10.5281/zenodo.24971520). Details are summarised in [Results](#results-full-dataset) below.

---

## Contents

1. [Research context](#research-context)
2. [What Chronos-DNS measures](#what-chronos-dns-measures)
3. [Architecture](#architecture)
4. [Deployment history](#deployment-history)
5. [Measurement methodology](#measurement-methodology)
6. [Results (full dataset)](#results-full-dataset)
7. [Dashboard](#dashboard)
8. [Security design](#security-design)
9. [Technical stack](#technical-stack)
10. [CI/CD pipeline](#cicd-pipeline)
11. [Repository structure](#repository-structure)
12. [Getting started](#getting-started)
13. [Deployment](#deployment)
14. [Reproducing the analysis](#reproducing-the-analysis)
15. [Known limitations](#known-limitations)
16. [Project status and roadmap](#project-status-and-roadmap)
17. [Related work](#related-work)
18. [Citation](#citation)

---

## Research context

Plaintext DNS (UDP port 53) exposes every lookup to eavesdropping, spoofing and manipulation. DNS-over-TLS ([RFC 7858](https://www.rfc-editor.org/rfc/rfc7858)) and DNS-over-HTTPS ([RFC 8484](https://www.rfc-editor.org/rfc/rfc8484)) encrypt DNS, but add TCP and TLS handshakes, certificate validation and, for DoH, an HTTP layer.

**Research question:** what does encrypting DNS cost in latency and reliability, and how healthy are the TLS certificates of popular encrypted resolvers, when measured continuously over weeks rather than in one-off tests?

Chronos-DNS answers this with a small, reproducible pipeline: a probe that measures all three transports side by side, a relational store for long-term analysis, alerting on certificate expiry, and infrastructure-as-code so anyone can run it from their own vantage point.

---

## What Chronos-DNS measures

Each cycle the probe queries every resolver over all three transports and records:

| Field | Plain DNS | DoT | DoH |
|---|:---:|:---:|:---:|
| Query time | ✅ (includes thread-pool wait) | ✅ query only | ✅ includes connection setup |
| TLS handshake time | — | ✅ measured | ⚠️ stored, but not a TLS measurement (see methodology) |
| TLS certificate days to expiry | — | ✅ | planned |
| Success or failure, with failure reason | ✅ | ✅ | ✅ |

### Resolvers under measurement (`probe/targets.json`)

| Resolver IP | Operator | DoH endpoint | DoT host |
|---|---|---|---|
| 1.1.1.1 | Cloudflare | `https://cloudflare-dns.com/dns-query` | `one.one.one.one:853` |
| 8.8.8.8 | Google | `https://dns.google/dns-query` | `dns.google:853` |
| 9.9.9.9 | Quad9 | `https://dns.quad9.net/dns-query` | `dns.quad9.net:853` |
| 94.140.14.14 | AdGuard | `https://dns.adguard.com/dns-query` | `dns.adguard.com:853` |
| 194.242.2.2 | Mullvad | `https://doh.mullvad.net/dns-query` | `doh.mullvad.net:853` |
| 185.228.168.9 | CleanBrowsing | `https://doh.cleanbrowsing.org/doh/family-filter` | `family-filter-dns.cleanbrowsing.org:853` |

---

## Architecture

```mermaid
flowchart TD
    Targets["targets.json<br/>6 resolvers"] --> Probe

    subgraph Host["Probe host: AWS EC2 or Hugging Face Docker Space"]
        Probe["chronos-dns-probe<br/>FastAPI + asyncio background loop<br/>non-root container, 30 s pause between cycles"]
    end

    Probe -->|"UDP 53 · plain DNS"| Resolvers[("Public resolvers")]
    Probe -->|"TCP 853 · DoT"| Resolvers
    Probe -->|"HTTPS 443 · DoH"| Resolvers
    Probe -->|"SQLAlchemy over TLS"| DB[("Neon PostgreSQL<br/>table dns_measurements")]
    Extra["Additional probes (optional)"] -.->|"POST /ingest"| Probe

    DB -->|"SQL queries"| Cloud["Grafana Cloud<br/>public dashboard, 8 panels"]

    subgraph Observe["Local observability stack · observe/docker-compose.yml"]
        Prom["Prometheus :9090<br/>scrape every 10 s + alert rules"]
        Graf["Grafana :3000"]
        Node["node-exporter :9100"]
        Graf --> Prom
        Prom --> Node
    end
    Prom -->|"GET /metrics"| Probe
```

| Component | Location in repo | Role |
|---|---|---|
| Probe | `probe/probe.py` | FastAPI app; a background loop runs all 18 checks concurrently with `asyncio.gather`, stores results and updates Prometheus metrics |
| Data model | `probe/models.py` | SQLAlchemy model `dns_measurements`; PostgreSQL via `DATABASE_URL`, SQLite fallback for development |
| Public dashboard | Grafana Cloud (SQL in `docs/system_specification.md`) | Reads Neon directly; no dashboard runs on the probe host |
| Local monitoring | `observe/` | Prometheus, Grafana and node-exporter for development, with alert rules |
| Infrastructure | `infra/terraform`, `infra/ansible` | AWS network and EC2 provisioning; host hardening |
| CI/CD | `.github/workflows/ci.yml` | Lint, test, build, push to GHCR, deploy to EC2 |

### API endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | Service information (also the Hugging Face Space landing response) |
| GET | `/health` | Health check, used by the Docker `HEALTHCHECK` |
| GET | `/metrics` | Prometheus metrics |
| POST | `/ingest` | Accepts a measurement from another probe |

### Data model (`dns_measurements`)

| Column | Type | Notes |
|---|---|---|
| `id` | integer | Primary key |
| `resolver` | string | Operator name, indexed |
| `protocol` | string | `DNS`, `DoH` or `DoT`, indexed |
| `rtt_seconds` | float | Query time (see methodology) |
| `tls_handshake_seconds` | float | DoT measured; for DoH, residual client overhead (not a TLS measurement) |
| `success` | boolean | |
| `failure_reason` | string | Exception text or HTTP status |
| `cert_expiry_days` | integer | DoT only |
| `timestamp` | datetime | UTC |

### Prometheus metrics and alerts

| Metric | Type | Labels |
|---|---|---|
| `probe_rtt_seconds` | Histogram | resolver, protocol |
| `probe_tls_handshake_seconds` | Histogram | resolver |
| `probe_success_total` | Counter | resolver, protocol |
| `probe_failures_total` | Counter | resolver, protocol, reason |
| `probe_cert_expiry_days` | Gauge | resolver |

| Alert (`observe/alert_rules.yml`) | Fires when | Severity |
|---|---|---|
| `ProbeSuccessRateLow` | Success rate below 90% for 5 minutes | warning |
| `CertificateExpiringSoon` | Certificate expires in under 14 days, for 1 hour | critical |

---

## Deployment history

The probe ran on two hosts between 16 June and 17 July 2026 (all times UTC):

```mermaid
timeline
    title Chronos-DNS deployment, June to July 2026
    16 June : AWS EC2 t2.micro in ap-south-1 (Mumbai) : Terraform + Ansible + GitHub Actions deploy
    20 June : Probe also deployed as a Hugging Face Docker Space : zero hosting cost, /probe pushed with git subtree
    2 July : EC2 instance stopped to limit hosting costs : Hugging Face Space continues alone
    17 July : Last measurement recorded (06:05 UTC) : 1,841,868 measurements in total
```

| Host | Provisioning | Deployment | Period (2026) | Why |
|---|---|---|---|---|
| AWS EC2 `t2.micro`, `ap-south-1` | Terraform (VPC, subnet, routing, security group, instance) and Ansible (hardening) | GitHub Actions over SSH, `docker compose pull && up` | 16 June – 2 July | Full infrastructure-as-code reference deployment |
| Hugging Face Docker Space | Space metadata in `probe/README.md` (`sdk: docker`, `app_port: 8000`) | `git subtree split --prefix probe` pushed to the Space | 20 June – 17 July | Continuous collection at no cost |

Both hosts wrote to the same Neon database. The v1 schema does not record which host produced each row, but the daily volume separates the run into three phases (see [Separating the two hosts](#separating-the-two-hosts)).

---

## Measurement methodology

| Parameter | Value |
|---|---|
| Query | `google.com`, record type `A` |
| Cycle | 18 checks (6 resolvers × 3 transports) run concurrently, then a 30-second pause |
| Observed cycle period | about 31 s on EC2, about 41 s on Hugging Face |
| Timeout | 5 seconds per query |
| Connections | New connection for every query (cold start, no reuse) |
| DoH transport | HTTP/1.1 POST (httpx default) |
| Observed rate | about 50,000 rows per day (EC2), about 38,100 (Hugging Face) |

### What each timer covers in v1

```mermaid
sequenceDiagram
    participant P as Probe
    participant R as Resolver
    Note over P,R: DoT, port 853
    P->>R: TCP connect (not timed)
    P->>R: TLS handshake, timed as tls_handshake_seconds
    P->>R: DNS query
    R-->>P: DNS response, rtt_seconds covers the query only
    Note over P,R: DoH, port 443
    P->>R: TCP + TLS + HTTP POST (new client per query)
    R-->>P: DNS response, rtt_seconds includes connection setup
    Note over P,R: Plain DNS, UDP 53
    P->>R: DNS query
    R-->>P: DNS response, rtt_seconds includes thread-pool wait
```

- **DoT:** TCP connect is not timed; the TLS handshake and the query are timed separately inside a worker thread.
- **DoH:** a new HTTP client is created for every query, so the reported time includes TCP and TLS setup and the HTTP exchange. The value stored as the DoH "handshake" is residual client overhead, not a TLS measurement.
- **Plain DNS:** the timer starts before the query is handed to Python's default thread pool, so it includes waiting for a free worker. The pool has `min(32, CPUs + 4)` workers, which is **five** on a single-vCPU `t2.micro`, shared by the 12 blocking DNS and DoT checks of each cycle.

Because the three timers cover different intervals, **v1 numbers describe each transport on its own terms and are not a like-for-like comparison.**

### Separating the two hosts

| Phase | Rows per day | Daily success | Hosts running |
|---|---:|---:|---|
| 16–19 June | about 50,000 | about 88.8% | EC2 only |
| 20 June – 2 July | about 88,400 | 74.5% | EC2 and Hugging Face |
| 3–17 July | about 38,100 | 55.5% | Hugging Face only |

The two single-host rates add up to the dual-host rate (about 50,300 + 38,100 ≈ 88,400). Per-host statistics therefore use two single-host windows: **EC2, 16–19 June** (10,021 checks per resolver and transport) and **Hugging Face, 3–16 July** (29,655 checks per resolver and transport). Rows from the overlap period are excluded from per-host statistics.

---

## Results (full dataset)

All statistics were computed with SQL over the complete dataset (1,841,868 rows). Latencies are medians and 95th percentiles (p95) of successful checks. Of all checks, 1,293,021 (70.2%) succeeded; the drops in daily success rate come almost entirely from the two systematic failure modes below.

### Reliability by host and transport

| Transport (resolvers) | EC2 | Hugging Face |
|---|---|---|
| Plain DNS (all six) | 98.7–100% | 97.9–100% |
| DoT (all six) | 99.7–99.9% | **0%** (port 853 unreachable) |
| DoH (AdGuard, CleanBrowsing, Cloudflare, Google) | 99.8% | 100.0% |
| DoH (Mullvad, Quad9) | **0%** | **0%** (HTTP/1.1 rejected) |

1. **DoT was blocked on the Hugging Face host.** All 177,930 DoT checks from the Space failed: 148,275 (exactly 5 resolvers × 29,655) with `Network is unreachable` and 29,655 (one resolver) with a timeout. Plain DNS on UDP 53 and DoH on TCP 443 succeeded from the same host, which is consistent with the platform restricting outbound TCP port 853. It shows in practice why DoT, on a dedicated port, is easier for a network to block than DoH, which shares port 443 with web traffic.
2. **Two resolvers rejected the probe's DoH requests.** Mullvad's and Quad9's DoH endpoints failed in every check from both hosts. 97.4% (EC2) and 90.0% (Hugging Face) of DoH failures were `HTTP status code 505` (HTTP Version Not Supported) or `illegal request line`, both signs of an HTTP version mismatch. The probe sends HTTP/1.1; RFC 8484 recommends HTTP/2 as the minimum. This is a limitation of the v1 client, not a resolver outage.
3. **Other failures were rare.** Excluding these two modes, 99.8% of the remaining 160,336 EC2 checks succeeded. The largest residual counts were 148 plain DNS timeouts and 87 DoT hostname-resolution failures.

### Latency on EC2, 16–19 June 2026 (median, p95 in brackets, ms)

| Resolver | DoT TLS handshake | DoT query | DoH request (cold start) | Plain DNS (incl. queueing) |
|---|---:|---:|---:|---:|
| Quad9 | 11.7 | 4.3 (8.1) | — (HTTP/1.1 rejected) | 118.0 (125.6) |
| Google | 8.4 | 12.6 (19.5) | 188.5 (205.1) | 140.8 (148.7) |
| Cloudflare | 10.4 | 44.4 (48.8) | 202.9 (220.2) | 153.5 (161.7) |
| Mullvad | 60.9 | 114.3 (137.8) | — (HTTP/1.1 rejected) | 66.5 (81.1) |
| CleanBrowsing | 64.0 | 123.6 (129.1) | 313.7 (451.4) | 65.8 (92.8) |
| AdGuard | 128.4 | 293.4 (304.4) | 497.9 (521.5) | 129.2 (148.4) |

- **DoT was fast and stable for nearby resolvers.** Handshakes fell into two groups, 8–12 ms and 61–128 ms, suggesting the second group was served from more distant locations. For every resolver, p95 query time was within 24 ms of the median.
- **Cold-start DoH was the slowest transport measured** (189–498 ms on EC2), because v1 opens a new client and connection per query; this is a worst case, not typical DoH use with connection reuse. On Hugging Face, DoH medians were 54–75 ms with heavier tails (p95 up to 321 ms).
- **Plain DNS figures mostly measure queueing.** On EC2, plain DNS medians (66–154 ms) were far above DoT query times to the same resolvers (Quad9: 118.0 ms vs 4.3 ms), because the plain DNS timer includes waiting for one of five worker threads. On Hugging Face they were 12–63 ms.

### Certificate monitoring (DoT, EC2, 16 June – 2 July 2026)

| Resolver | 16 June | 30 June | 2 July | Event |
|---|---:|---:|---:|---|
| Cloudflare | 187 | 173 | 172 | — |
| AdGuard | 136 | 122 | 120 | — |
| Mullvad | 64 | 50 | 48 | — |
| Google | 61 | 61 | 59 | Certificate changed on 26 June (52 → 65 days) |
| Quad9 | 41 | 27 | 25 | — |
| CleanBrowsing | 27 | **13** ⚠️ | 86 | Fell below the 14-day threshold on 30 June; new certificate from 1 July |

Every other day-to-day change was exactly −1 day, as expected. Certificate data stops on 2 July because DoT was unreachable from the Hugging Face host. No resolver presented an expired certificate during the run.

> **Correction to earlier versions of this README and the v1 preprint.** Earlier text said the run lasted "about two weeks", that DoT was "the least reliable transport" (92.3%), that "some DoT queries failed after a successful handshake", and that Google's certificate countdown suggested several certificates. The full dataset shows the run lasted about a month; the 92.3% figure mixed in Hugging Face rows where DoT was blocked; DoT succeeded 99.7–99.9% on EC2; and Google's value jumped because its certificate changed on 26 June. The v1 results table was based on an early subset of about 2,000 requests. All figures above come from the complete dataset and match preprint version 2.

---

## Dashboard

The public dashboard runs on Grafana Cloud and queries Neon directly (all eight panel queries are in [`docs/system_specification.md`](docs/system_specification.md)). Collection has stopped, so the live dashboard now shows no data; the screenshots below were captured during the run.

![Chronos-DNS Telemetry Dashboard, 20 June 2026](https://raw.githubusercontent.com/Rabin-Mishra/chronos-dns/main/assets/grafana_dashboard.png)

*Grafana Cloud dashboard, 24-hour window ending 20 June 2026, 15:31 NPT (54,504 rows stored in that window, when both hosts had just started writing).*

![Grafana dashboards list](https://raw.githubusercontent.com/Rabin-Mishra/chronos-dns/main/assets/grafana_dashboards_list.png)

*The "Chronos-DNS — Global Resolver Measurements" dashboard in the local Grafana instance used during development.*

### Dashboard panels

| # | Panel | Type | What it shows |
|---|---|---|---|
| 1 | Average Latency Over Time | Time series | Successful query time per transport, in ms |
| 2 | Success Rate by Resolver | Bar gauge | Share of successful queries per resolver and transport |
| 3 | Current Latency | Stat | The **single most recent** successful query per transport |
| 4 | TLS Handshake Latency | Time series | DoT (measured) and DoH (stored value, not a TLS measurement) |
| 5 | SSL Certificate Expiry Tracking | Table | Lowest days-to-expiry seen per resolver, and last check time |
| 6 | Total Ingested Samples | Stat | Rows stored within the selected time range |
| 7 | Error Domains | Pie chart | Failures grouped by reason |
| 8 | Recent Failure Diagnostics | Table | The 15 most recent failures |

---

## Security design

| Control | EC2 deployment | Hugging Face Space |
|---|---|---|
| Network exposure | Security group allows inbound **SSH (22) only**, needed for CI deployment; application ports are not reachable | The Space serves the API publicly on port 8000 |
| Host firewall | UFW default-deny incoming (Ansible) | Managed by Hugging Face |
| SSH hardening | Key-only login, root login disabled, fail2ban `sshd` jail | Not applicable |
| Container | Multi-stage build, non-root user `chronos` (UID 1000), health check | Same image |
| Data in transit | TLS to Neon (`sslmode=require`) | Same |
| Secrets | `.env` (git-ignored), GitHub Actions secrets, encrypted Terraform state in S3 | Space secrets |
| Dashboard access | Grafana Cloud, not hosted on the instance; `cloudflared` installed for outbound-only access to local tools | Same |

**Known gap:** `POST /ingest` has no authentication. On the EC2 deployment it is not reachable from the internet; on a public Hugging Face Space it is. Token authentication is the first item on the security roadmap.

---

## Technical stack

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| Probe | Python | 3.12 | DNS / DoT / DoH measurement engine |
| DNS | dnspython | 2.8.0 | Plain DNS queries and wire-format parsing |
| HTTP | httpx | 0.28.1 | DoH queries (RFC 8484, POST) |
| API | FastAPI + Uvicorn | 0.137.1 / 0.49.0 | Background loop, `/metrics`, `/ingest`, `/health` |
| ORM | SQLAlchemy + psycopg2 | 2.0.51 / 2.9.12 | Persistence to PostgreSQL or SQLite |
| Metrics | prometheus-client | 0.25.0 | Histograms, counters, gauges |
| Database | Neon PostgreSQL | serverless | Measurement storage |
| Dashboard | Grafana Cloud | — | Public dashboard over SQL |
| Local monitoring | Prometheus, Grafana, node-exporter | latest | Development monitoring and alert rules |
| Containers | Docker, Docker Compose | — | Multi-stage, non-root image |
| Infrastructure as code | Terraform | ≥ 1.10 | VPC, subnet, routing, security group, EC2; S3 state with native locking |
| Configuration | Ansible | core 2.x | Hardening, Docker, UFW, fail2ban, cloudflared |
| Hosting | AWS EC2, Hugging Face Spaces | — | Probe hosts |
| CI/CD | GitHub Actions, GHCR | — | Lint, test, build, push, deploy |
| Analysis | PostgreSQL (SQL), Pandas, Matplotlib | — | Dataset statistics and paper figures |

---

## CI/CD pipeline

```mermaid
flowchart LR
    Push["Push or pull request to main"] --> Lint["Lint<br/>ruff check"]
    Lint --> Test["Test<br/>pytest, 7 tests"]
    Test --> Build["Build multi-stage image<br/>push to GHCR"]
    Build --> Deploy["Deploy to EC2<br/>SSH + docker compose pull/up"]
    Deploy --> Verify["Verify<br/>docker compose ps"]
    Build -.->|"manual"| HF["Hugging Face Space<br/>git subtree push of probe/"]
```

Each stage runs only if the previous one succeeds, so a failing lint or test blocks deployment, and concurrent runs on the same branch are cancelled. The Hugging Face deployment is a manual step.

**Tests** (`probe/tests/test_probe.py`): health check, target loading, `/metrics`, `/ingest`, and one live measurement each for plain DNS, DoH and DoT.

---

## Repository structure

```mermaid
graph TD
    root["chronos-dns/"]
    root --> probe["probe/ · measurement engine and HF Space"]
    root --> observe["observe/ · local monitoring stack"]
    root --> infra["infra/ · infrastructure as code"]
    root --> docs["docs/ · architecture, specification, report"]
    root --> assets["assets/ · dashboard screenshots"]
    root --> gh[".github/workflows/ · CI/CD"]
    root --> meta["README.md · .env.example · .gitignore"]

    probe --> pfiles["probe.py · models.py · targets.json<br/>requirements.txt · Dockerfile<br/>docker-compose.yml · README.md (Space metadata)"]
    probe --> tests["tests/test_probe.py"]
    observe --> ofiles["prometheus.yml · alert_rules.yml<br/>docker-compose.yml"]
    infra --> tf["terraform/<br/>main.tf · variables.tf · outputs.tf · backend.tf"]
    infra --> ans["ansible/<br/>playbook.yml · inventory.ini"]
    docs --> dfiles["architecture.md · system_specification.md<br/>technical report (.md, .tex)"]
    gh --> ci["ci.yml"]
```

The preprint's LaTeX source, figures, aggregated CSV data and chart script are published with [preprint version 2 on Zenodo](https://doi.org/10.5281/zenodo.24971520) (`chronos_dns_v2_source.zip`).

---

## Getting started

```bash
git clone https://github.com/Rabin-Mishra/chronos-dns.git
cd chronos-dns/probe

python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Optional: use PostgreSQL. SQLite is used if DATABASE_URL is unset.
export DATABASE_URL="postgresql://user:password@host/dbname?sslmode=require"

# Start the probe; measurements begin immediately
uvicorn probe:app --host 127.0.0.1 --port 8000
#   http://127.0.0.1:8000/health    http://127.0.0.1:8000/metrics

# Lint and test
pip install pytest pytest-asyncio ruff
ruff check . && PYTHONPATH=. pytest tests/ -v --tb=short
```

### With Docker

```bash
cd probe && docker compose up -d --build     # probe
cd ../observe && docker compose up -d        # Prometheus, Grafana, node-exporter
```

Set `GRAFANA_ADMIN_PASSWORD` before starting the monitoring stack.

---

## Deployment

### Option A: AWS EC2 (infrastructure as code)

```bash
cd infra/terraform
terraform init && terraform plan && terraform apply     # VPC, subnet, security group, EC2

cd ../ansible
ansible-playbook -i inventory.ini playbook.yml          # hardening, Docker, fail2ban, UFW

# Later deployments run automatically from GitHub Actions on every push to main.
# Repository secrets required: EC2_HOST, EC2_USER, EC2_SSH_KEY
```

The instance has termination protection enabled. Stop it when you are not collecting data, and disable protection before `terraform destroy`.

### Option B: Hugging Face Docker Space (no cost)

```bash
git remote add hf https://huggingface.co/spaces/<your-username>/chronos-dns
git push hf $(git subtree split --prefix probe main):refs/heads/main --force
```

Add `DATABASE_URL` as a Space secret. Hugging Face builds `probe/Dockerfile` and serves it on port 8000. **Note:** outbound TCP port 853 was unreachable from the Space during our run, so DoT measurements will fail there; use EC2 or another host for DoT.

---

## Reproducing the analysis

The statistics in [Results](#results-full-dataset) come from these queries, run against the `dns_measurements` table.

<details>
<summary><b>Daily volume and success rate</b></summary>

```sql
SELECT timestamp::date AS day,
       count(*) AS total_rows,
       count(*) FILTER (WHERE success) AS successful,
       round(100.0 * count(*) FILTER (WHERE success) / count(*), 1) AS success_pct
FROM dns_measurements
GROUP BY 1 ORDER BY 1;
```
</details>

<details>
<summary><b>Statistics per host window, transport and resolver</b></summary>

```sql
WITH w AS (
  SELECT *, CASE
      WHEN timestamp >= '2026-06-16' AND timestamp < '2026-06-20' THEN 'EC2 only'
      WHEN timestamp >= '2026-07-03' AND timestamp < '2026-07-17' THEN 'HF only'
    END AS host
  FROM dns_measurements
)
SELECT host, protocol, resolver, count(*) AS n,
       round(100.0 * avg(success::int), 1) AS success_pct,
       round((1000 * percentile_cont(0.5)  WITHIN GROUP (ORDER BY rtt_seconds) FILTER (WHERE success))::numeric, 1) AS median_ms,
       round((1000 * percentile_cont(0.95) WITHIN GROUP (ORDER BY rtt_seconds) FILTER (WHERE success))::numeric, 1) AS p95_ms,
       round((1000 * percentile_cont(0.5)  WITHIN GROUP (ORDER BY tls_handshake_seconds)
              FILTER (WHERE success AND tls_handshake_seconds IS NOT NULL))::numeric, 1) AS median_tls_ms
FROM w WHERE host IS NOT NULL
GROUP BY 1, 2, 3 ORDER BY 1, 2, 3;
```
</details>

<details>
<summary><b>Failure reasons</b></summary>

```sql
WITH w AS (
  SELECT *, CASE
      WHEN timestamp >= '2026-06-16' AND timestamp < '2026-06-20' THEN 'EC2 only'
      WHEN timestamp >= '2026-07-03' AND timestamp < '2026-07-17' THEN 'HF only'
    END AS host
  FROM dns_measurements
)
SELECT host, protocol, left(failure_reason, 90) AS reason, count(*) AS failures
FROM w WHERE host IS NOT NULL AND NOT success
GROUP BY 1, 2, 3 ORDER BY failures DESC LIMIT 25;
```
</details>

<details>
<summary><b>Certificate validity per resolver and day</b></summary>

```sql
SELECT resolver, timestamp::date AS day, min(cert_expiry_days) AS days_to_expiry
FROM dns_measurements
WHERE cert_expiry_days IS NOT NULL
GROUP BY 1, 2 ORDER BY 1, 2;
```
</details>

The exported results of these queries and the script that draws the paper's figures are in `chronos_dns_v2_source.zip` on [Zenodo](https://doi.org/10.5281/zenodo.24971520).

---

## Known limitations

These are documented openly and are being addressed in the next version of the probe:

1. **Timers differ by transport** (see [Measurement methodology](#measurement-methodology)): plain DNS includes thread-pool queueing, DoH includes connection and client setup, and DoT excludes the TCP connection. v1 is not a like-for-like DNS vs DoT vs DoH comparison.
2. **No host identifier in the data.** Host phases were inferred from daily volume, and the overlap period is excluded from per-host statistics.
3. **HTTP/1.1 only for DoH**, so the DoH endpoints of Mullvad and Quad9 could not be measured.
4. **DoT and certificate data come from one host** (about 16 days on EC2), because DoT was unreachable from the Hugging Face Space.
5. **DoH handshake time is not measured**, and DoH certificate expiry is not yet extracted.
6. **No connection reuse:** results reflect cold-start cost only.
7. **One query name** (`google.com A`) and one location per host.
8. **`/ingest` is unauthenticated**, which matters when the API is publicly reachable.

---

## Project status and roadmap

| Component | Status |
|---|---|
| Asynchronous probe (DNS, DoT, DoH) | ✅ Complete |
| Database persistence and `/ingest` API | ✅ Complete |
| Prometheus metrics and alert rules | ✅ Complete |
| Grafana Cloud public dashboard (8 panels) | ✅ Complete |
| Terraform provisioning and Ansible hardening | ✅ Complete |
| CI/CD: lint, test, build, deploy to EC2 | ✅ Complete |
| Hugging Face Space deployment | ✅ Complete |
| One-month continuous run, 16 June – 17 July 2026 (1,841,868 measurements) | ✅ Complete |
| Full-dataset analysis and preprint version 2 | ✅ Complete (December 2026) |
| Aggregated results (CSV) and figure script | ✅ Published on Zenodo |
| Per-host labelling and consistent timing | 🔄 Next version |
| Full raw dataset release | 🔄 Next version |
| Additional vantage points, starting with Nepal | 📋 Planned |

**Roadmap**

- [ ] Add a `probe_id` (host and region) column to every measurement
- [ ] Time TCP connect, TLS handshake and query identically for all transports, outside the thread-pool queue
- [ ] Support HTTP/2 for DoH and measure warm (reused) connections
- [ ] Extract DoH certificates; record TLS version, cipher suite and certificate serial
- [ ] Publish the full raw dataset with per-host statistics
- [ ] Add token authentication to `/ingest`
- [ ] Restrict SSH to known addresses or move deployment behind the tunnel
- [ ] Bind container ports to `127.0.0.1` in the compose files
- [ ] Add container vulnerability scanning (Trivy) to CI

---

## Related work

- Hounsel et al., *Comparing the Effects of DNS, DoT, and DoH on Web Performance*, The Web Conference (WWW) 2020. [arXiv:1907.08089](https://arxiv.org/abs/1907.08089)
- Böttger et al., *An Empirical Study of the Cost of DNS-over-HTTPS*, ACM IMC 2019. [arXiv:1909.06192](https://arxiv.org/abs/1909.06192)
- *Large Scale Measurement on the Adoption of Encrypted DNS*, 2021. [arXiv:2107.04436](https://arxiv.org/abs/2107.04436)

Chronos-DNS does not attempt the scale of these studies. Its contribution is a small, reproducible, security-hardened tool that anyone can deploy at low or no cost to run long-term measurements from their own vantage point.

---

## Citation

Cite all versions (always resolves to the latest):

```bibtex
@misc{mishra2026chronosdns,
  author    = {Mishra, Rabin},
  title     = {Chronos-DNS: An Open-Source, Distributed Telemetry Fabric for
               Auditing Encrypted DNS Performance and Security},
  year      = {2026},
  publisher = {Zenodo},
  note      = {Preprint, version 2},
  doi       = {10.5281/zenodo.20729608},
  url       = {https://doi.org/10.5281/zenodo.20729608}
}
```

| Version | Date | DOI |
|---|---|---|
| v2 (current) | 8 December 2026 | [10.5281/zenodo.24971520](https://doi.org/10.5281/zenodo.24971520) |
| v1 (superseded) | 17 June 2026 | [10.5281/zenodo.20729609](https://doi.org/10.5281/zenodo.20729609) |

---

## Author

**Rabin Mishra**, IT Engineer (B.E. Information Technology, Pokhara University), AWS Certified Solutions Architect – Associate
[rabinmishra.com.np](https://rabinmishra.com.np) · [GitHub](https://github.com/Rabin-Mishra) · [LinkedIn](https://www.linkedin.com/in/er-rabin-mishra-3782ba214/)

Issues, suggestions and pull requests are welcome.

*Research proof-of-concept. Review the security roadmap before running it in a production environment.*
