# Chronos-DNS 🌐

> An open-source, security-hardened measurement system that compares the latency, reliability and TLS certificate health of plaintext DNS, DNS-over-TLS (DoT) and DNS-over-HTTPS (DoH) across six public resolvers.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20729609.svg)](https://doi.org/10.5281/zenodo.20729609)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-asyncio-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-4169E1?logo=postgresql&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Cloud-F46800?logo=grafana&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-AWS-7B42BC?logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-hardening-EE0000?logo=ansible&logoColor=white)
![CI](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

📄 **Preprint:** Rabin Mishra, *Chronos-DNS: An Open-Source, Distributed Telemetry Fabric for Auditing Encrypted DNS Performance and Security*, Zenodo, June 2026. [doi.org/10.5281/zenodo.20729609](https://doi.org/10.5281/zenodo.20729609)

![Chronos-DNS Telemetry Dashboard](https://raw.githubusercontent.com/Rabin-Mishra/chronos-dns/main/assets/grafana_dashboard.png)

---

## Contents

1. [Research context](#research-context)
2. [What Chronos-DNS measures](#what-chronos-dns-measures)
3. [Architecture](#architecture)
4. [Deployment history](#deployment-history)
5. [Measurement methodology](#measurement-methodology)
6. [Dashboard and observations](#dashboard-and-observations)
7. [Security design](#security-design)
8. [Technical stack](#technical-stack)
9. [CI/CD pipeline](#cicd-pipeline)
10. [Repository structure](#repository-structure)
11. [Getting started](#getting-started)
12. [Deployment](#deployment)
13. [Known limitations](#known-limitations)
14. [Project status and roadmap](#project-status-and-roadmap)
15. [Related work](#related-work)
16. [Citation](#citation)

---

## Research context

Plaintext DNS (UDP port 53) exposes every lookup to eavesdropping, spoofing and manipulation. DNS-over-TLS ([RFC 7858](https://www.rfc-editor.org/rfc/rfc7858)) and DNS-over-HTTPS ([RFC 8484](https://www.rfc-editor.org/rfc/rfc8484)) encrypt DNS, but add TCP and TLS handshakes, certificate validation and, for DoH, an HTTP layer.

**Research question:** what does encrypting DNS cost in latency and reliability, and how healthy are the TLS certificates of popular encrypted resolvers, when measured continuously over weeks rather than in one-off tests?

Chronos-DNS answers this with a small, reproducible pipeline: a probe that measures all three transports side by side, a relational store for long-term analysis, alerting on certificate expiry, and infrastructure-as-code so anyone can run it from their own vantage point.

---

## What Chronos-DNS measures

Every 30 seconds the probe queries each resolver over all three transports and records:

| Field | Plain DNS | DoT | DoH |
|---|:---:|:---:|:---:|
| Query round-trip time | ✅ | ✅ | ✅ |
| TLS handshake time | — | ✅ measured | ⚠️ inferred |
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
        Probe["chronos-dns-probe<br/>FastAPI + asyncio background loop<br/>non-root container, cycle every 30 s"]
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
| `tls_handshake_seconds` | float | DoT measured, DoH inferred |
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

The probe was run on two hosts during June–July 2026:

```mermaid
timeline
    title Chronos-DNS deployment, June to July 2026
    16 June : AWS EC2 t2.micro in ap-south-1 (Mumbai) : Terraform + Ansible + GitHub Actions deploy
    20 June : Probe also deployed as a Hugging Face Docker Space : zero hosting cost, /probe pushed with git subtree
    2 July : Last successful measurement recorded : hosts since stopped
```

| Host | Provisioning | Deployment | Why |
|---|---|---|---|
| AWS EC2 `t2.micro`, `ap-south-1` | Terraform (VPC, subnet, routing, security group, instance) and Ansible (hardening) | GitHub Actions over SSH, `docker compose pull && up` | Full infrastructure-as-code reference deployment |
| Hugging Face Docker Space | Space metadata in `probe/README.md` (`sdk: docker`, `app_port: 8000`) | `git subtree split --prefix probe` pushed to the Space | Continuous collection at no cost |

Both hosts wrote to the same Neon database. The current schema does not record which host produced each row (see [Known limitations](#known-limitations)).

---

## Measurement methodology

| Parameter | Value |
|---|---|
| Query | `google.com`, record type `A` |
| Interval | One cycle every 30 seconds |
| Checks per cycle | 18 (6 resolvers × 3 transports), run concurrently |
| Timeout | 5 seconds per query |
| Connections | New connection for every query (cold start, no reuse) |
| DoH transport | HTTP/1.1 POST (httpx default) |
| Maximum rate per probe | 2,160 rows per hour, 51,840 per day |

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
    P->>R: TCP + TLS + HTTP POST
    R-->>P: DNS response, rtt_seconds includes connection setup
    Note over P,R: Plain DNS, UDP 53
    P->>R: DNS query
    R-->>P: DNS response, rtt_seconds includes thread-pool wait
```

Because the three timers cover different intervals, **v1 numbers describe each transport on its own terms and are not a like-for-like comparison.** v2 times TCP connect, TLS handshake and query separately and identically for every transport.

---

## Dashboard and observations

The public dashboard runs on Grafana Cloud and queries Neon directly (all eight panel queries are in [`docs/system_specification.md`](docs/system_specification.md)). Collection has stopped, so the live dashboard now shows no data; the screenshots below were captured during the run.

![Chronos-DNS Telemetry Dashboard, 20 June 2026](https://raw.githubusercontent.com/Rabin-Mishra/chronos-dns/main/assets/grafana_dashboard.png)

*Grafana Cloud dashboard, 24-hour window ending 20 June 2026, 15:31 NPT.*

![Grafana dashboards list](https://raw.githubusercontent.com/Rabin-Mishra/chronos-dns/main/assets/grafana_dashboards_list.png)

*The "Chronos-DNS — Global Resolver Measurements" dashboard in the local Grafana instance used during development.*

### Dashboard panels

| # | Panel | Type | What it shows |
|---|---|---|---|
| 1 | Average Latency Over Time | Time series | Successful query time per transport, in ms |
| 2 | Success Rate by Resolver | Bar gauge | Share of successful queries per resolver and transport |
| 3 | Current Latency | Stat | The **single most recent** successful query per transport |
| 4 | TLS Handshake Latency | Time series | DoT (measured) and DoH (inferred) handshake time |
| 5 | SSL Certificate Expiry Tracking | Table | Lowest days-to-expiry seen per resolver, and last check time |
| 6 | Total Ingested Samples | Stat | Rows stored within the selected time range |
| 7 | Error Domains | Pie chart | Failures grouped by reason |
| 8 | Recent Failure Diagnostics | Table | The 15 most recent failures |

### Snapshot values, 20 June 2026 (24-hour window)

| Measure | Value |
|---|---|
| Rows stored in the window | **54,504** |
| Most recent query time: plain DNS / DoH / DoT | 9.47 ms / 44.2 ms / 122 ms (single samples) |
| Success rate, plain DNS and DoH (visible resolvers) | 100% |
| Success rate, DoT (AdGuard, CleanBrowsing, Cloudflare) | 92.3% |

### TLS certificate tracking (DoT)

| Resolver | Days to expiry, 20 June 2026 | Days to expiry, 2 July 2026 |
|---|---:|---:|
| CleanBrowsing | 24 | **13** ⚠️ |
| Quad9 | 37 | 25 |
| Google | 57 | 52 |
| Mullvad | 60 | 48 |
| AdGuard | 132 | 120 |

### Observations

1. **More data than one probe can produce.** 54,504 rows in 24 hours exceeds the 51,840-row maximum for a single probe, so at least two probes wrote to the database at once during that window. Separating hosts is the first task for v2.
2. **DoH showed the highest and most variable latency** across the 24 hours, mostly around 200–300 ms with spikes above 500 ms, while plain DNS and DoT stayed lower and steadier. Part of the DoH figure is connection setup, which v1 includes for DoH but not for DoT.
3. **DoT handshakes were stable** at roughly 60–70 ms through the day: a predictable, fixed cost rather than a source of jitter.
4. **DoT was the least reliable transport**, at 92.3% success for several resolvers against 100% for plain DNS and DoH. Some DoT queries failed after the handshake succeeded, which points to query handling rather than network loss.
5. **Certificate alerting worked.** CleanBrowsing's DoT certificate fell to 13 days by 2 July, crossing the 14-day `CertificateExpiringSoon` threshold. Four resolvers' countdowns fell by 11–12 days over the 12 days between snapshots, as expected. Google's fell by only 5, suggesting its anycast DoT endpoints present more than one certificate; v2 will record certificate serial numbers to confirm.
6. **The pipeline ran unattended for about two weeks** across two hosts, with the database, dashboard and alerting working throughout.

> The averaged table in the v1 preprint (Table 1) came from an early subset of about 2,000 requests and does not match the full run shown here. v2 will replace it with medians, 95th percentiles and success rates computed per host from the complete dataset, published with the paper.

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
| Analysis (v2) | Pandas, NumPy | 3.0.3 / 2.4.6 | Dataset statistics |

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

Add `DATABASE_URL` as a Space secret. Hugging Face builds `probe/Dockerfile` and serves it on port 8000.

---

## Known limitations

These are documented openly and are being addressed in v2:

1. **Timers differ by transport** (see [Measurement methodology](#measurement-methodology)), so v1 is not a like-for-like DNS vs DoT vs DoH comparison.
2. **No host identifier in the data.** Rows from EC2 and the Hugging Face Space share one table, so results cannot yet be split by vantage point.
3. **DoH handshake time is inferred** rather than measured, and DoH certificate expiry is not yet extracted.
4. **No connection reuse**: results reflect cold-start cost only.
5. **One query name** (`google.com A`) and HTTP/1.1 only for DoH.
6. **Some DoT queries fail after a successful handshake** (92.3% success for several resolvers); the cause is under investigation.
7. **`/ingest` is unauthenticated**, which matters when the API is publicly reachable.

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
| Two-week continuous run, June–July 2026 | ✅ Complete |
| Per-host labelling and consistent timing | 🔄 In progress (v2) |
| Public dataset (CSV) and analysis notebook | 🔄 In progress (v2) |
| Additional vantage points, starting with Nepal | 📋 Planned |

**Roadmap**

- [ ] Add a `probe_id` (host and region) column to every measurement
- [ ] Time TCP connect, TLS handshake and query identically for all transports
- [ ] Measure warm (reused) connections and HTTP/2 for DoH
- [ ] Extract DoH certificates; record TLS version, cipher suite and certificate serial
- [ ] Publish the full dataset with medians, 95th percentiles and success rates per host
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

```bibtex
@misc{mishra2026chronosdns,
  author    = {Mishra, Rabin},
  title     = {Chronos-DNS: An Open-Source, Distributed Telemetry Fabric for
               Auditing Encrypted DNS Performance and Security},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.20729609},
  url       = {https://doi.org/10.5281/zenodo.20729609}
}
```

---

## Author

**Rabin Mishra**, IT Engineer (B.E. Information Technology, Pokhara University), AWS Certified Solutions Architect – Associate
[rabinmishra.com.np](https://rabinmishra.com.np) · [GitHub](https://github.com/Rabin-Mishra) · [LinkedIn](https://www.linkedin.com/in/er-rabin-mishra-3782ba214/)

Issues, suggestions and pull requests are welcome.

*Research proof-of-concept. Review the security roadmap before running it in a production environment.*
