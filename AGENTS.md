# AGENTS.md — Chronos-DNS

Contributor notes for humans and coding agents working on this repository.

## Project overview
Chronos-DNS is a proof-of-concept probe that measures plain DNS, DNS-over-HTTPS
(DoH) and DNS-over-TLS (DoT) latency and TLS certificate health against a set
of public resolvers. It runs as a single-node probe deployed on AWS EC2 and a
Hugging Face Space.

## Stack
- Infrastructure: Terraform (AWS EC2, VPC, S3 remote state with native lockfile `use_lockfile = true`)
- Config management: Ansible (Ubuntu hardening, Docker)
- Probe: Python 3.12, dnspython, httpx, pandas, FastAPI, SQLAlchemy
- Containers: Docker, Docker Compose
- Networking: Cloudflare Tunnel for dashboard access; application ports are not
  exposed on EC2, SSH (22) is open for CI deployment
- CI/CD: GitHub Actions (lint, test, multi-stage Docker build, push to GHCR, deploy to EC2)
- Observability: Prometheus, Grafana, PostgreSQL (Neon)
- AWS region: ap-south-1

## Directory layout
```
chronos-dns/
├── infra/
│   ├── terraform/          # main.tf, variables.tf, outputs.tf, backend.tf
│   └── ansible/            # playbook.yml, inventory.ini
├── probe/
│   ├── probe.py            # async measurement loop + FastAPI app
│   ├── models.py           # SQLAlchemy models
│   ├── targets.json        # resolver targets
│   ├── requirements.txt
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── tests/
│       └── test_probe.py
├── observe/
│   ├── prometheus.yml
│   ├── alert_rules.yml
│   └── docker-compose.yml
├── docs/                   # architecture, system specification, technical report
├── assets/                 # screenshots
├── .github/workflows/ci.yml
├── .env.example
├── .gitignore
├── AGENTS.md
└── README.md
```

## Local development
```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r probe/requirements.txt ruff pytest pytest-asyncio
```

## Lint and tests
These mirror the CI `lint-and-test` job.
```bash
# Lint
cd probe
ruff check .

# Tests
PYTHONPATH=. pytest tests/ -v
```

Terraform formatting / validation:
```bash
cd infra/terraform
terraform fmt
terraform validate
```

## Rules
- All secrets via environment variables only — never hardcoded. Copy
  `.env.example` to `.env` locally; never commit `.env`.
- Python: type hints and docstrings on every function.
- Terraform: tag every resource with `Project=chronos-dns`, `Environment=dev`.
- AWS region is always `ap-south-1`.
- Never run `terraform apply` or `terraform destroy` without explicit approval
  from the maintainer. EC2 termination protection is on by default; set
  `-var="enable_termination_protection=false"` and apply before destroying.
- Do not commit local databases (`*.db`), virtualenvs or caches.
