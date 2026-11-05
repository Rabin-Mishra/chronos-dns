---
title: Chronos DNS
emoji: 🌐
colorFrom: blue
colorTo: purple
sdk: docker
app_port: 8000
pinned: false
---

# Chronos-DNS Probe

The measurement probe of [Chronos-DNS](https://github.com/Rabin-Mishra/chronos-dns), an open-source tool that compares the latency, reliability and TLS certificate health of plaintext DNS, DNS-over-TLS (DoT) and DNS-over-HTTPS (DoH) across six public resolvers.

This directory is deployed on its own as a Hugging Face Docker Space. Every 30 seconds the probe measures each resolver over all three transports and stores the results in PostgreSQL.

| Endpoint | Purpose |
|---|---|
| `GET /` | Service information |
| `GET /health` | Health check |
| `GET /metrics` | Prometheus metrics |
| `POST /ingest` | Accepts measurements from other probes |

Set `DATABASE_URL` as a Space secret (SQLite is used if it is not set).

- 📄 Preprint: [doi.org/10.5281/zenodo.20729609](https://doi.org/10.5281/zenodo.20729609)
- 💻 Full project, architecture and results: [github.com/Rabin-Mishra/chronos-dns](https://github.com/Rabin-Mishra/chronos-dns)
