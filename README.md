# devops-backup-platform

> Automated PostgreSQL backup, restore and monitoring platform with a REST API, built as a **personal DevOps learning project** with a security approach **inspired by ISO 27001:2022**.

![Status](https://img.shields.io/badge/status-planning-lightgrey)
![License](https://img.shields.io/badge/license-MIT-blue)

> ⚠️ **Disclaimer.** This is a personal technical demonstration. It is **not** an ISO 27001 certification, audit, or real compliance programme for any organisation. The ISO 27001 mapping is educational and only shows which security topics each design decision relates to.

---

## Table of contents

1. [Project status](#project-status)
2. [Project overview](#project-overview)
3. [Objectives](#objectives)
4. [Architecture](#architecture)
5. [Technologies](#technologies)
6. [Features](#features)
7. [Backup workflow](#backup-workflow)
8. [Restore workflow](#restore-workflow)
9. [API endpoints](#api-endpoints)
10. [Security approach](#security-approach)
11. [ISO 27001-inspired security mapping](#iso-27001-inspired-security-mapping)
12. [Risk analysis](#risk-analysis)
13. [Installation](#installation)
14. [Configuration](#configuration)
15. [Execution](#execution)
16. [Testing](#testing)
17. [CI/CD](#cicd)
18. [Monitoring](#monitoring)
19. [Screenshots](#screenshots)
20. [Limitations](#limitations)
21. [Future improvements](#future-improvements)

---

## Project status

Status levels used in this README:

| Level | Meaning |
|---|---|
| 📝 **Planned** | Designed and documented, no code yet |
| 🛠️ **Developed** | Code written, not yet verified |
| ✅ **Tested** | Verified by automated or documented manual tests |
| 🚀 **Operational** | Tested and runnable end-to-end with the documented commands |

**Current phase: Phase 0 — architecture and documentation.** Nothing below is operational yet. This table is updated as each phase is completed.

| Feature | Status |
|---|---|
| PostgreSQL service (Docker Compose) | 📝 Planned |
| Backup script (`pg_dump`, compression, checksum) | 📝 Planned |
| Restore script | 📝 Planned |
| Retention policy and purge script | 📝 Planned |
| Secrets via environment variables / Docker secrets | 📝 Planned |
| Structured logging | 📝 Planned |
| FastAPI service (trigger / list / inspect operations) | 📝 Planned |
| API key authentication | 📝 Planned |
| Backup and restore tests | 📝 Planned |
| CI pipeline (GitHub Actions) | 📝 Planned |
| CI pipeline ported to GitLab CI | 📝 Planned |
| Monitoring (Prometheus, Grafana) and alert | 📝 Planned |
| Backup encryption | 📝 Planned |
| ISO 27001-inspired documentation (`docs/`) | 📝 Planned |
| Cloud storage backend (GCS / S3) | 📝 Planned (optional) |

---

## Project overview

`devops-backup-platform` is a small, realistic platform that protects a PostgreSQL database:

- it creates **scheduled, verified backups**;
- it can **restore** them in a controlled way;
- it applies a **retention policy**;
- it exposes a **REST API** to trigger and follow operations;
- it provides **logs and basic monitoring**;
- it documents **risks, policies and procedures** in the spirit of ISO 27001.

The scope is intentionally limited so that every component can be understood, tested and explained.

## Objectives

- Practise Linux, Docker, Docker Compose, Bash and Python in a coherent project.
- Understand that **a backup only counts once a restore has been tested**.
- Apply secrets management and least-privilege access.
- Learn to document risks, policies and procedures.
- Build a CI pipeline, first on GitHub Actions, then on GitLab CI.
- Keep the design open to a cloud storage backend.

## Architecture

```mermaid
flowchart LR
    U[Client / curl] -->|API key| API[FastAPI backup-api]
    API -->|runs| S[Backup / restore scripts]
    API -->|stores history| M[(Metadata DB)]
    S -->|pg_dump / pg_restore| PG[(PostgreSQL)]
    S -->|writes| V[/Backups volume/]
    V -.future.-> C[(Cloud storage GCS / S3)]
    SCH[Scheduler cron] -->|daily| S
    API -->|/metrics| P[Prometheus]
    P --> G[Grafana]
    P --> A[Alert]
```

Design principles:

- **Few containers:** PostgreSQL, backup-api, scheduler, and (optional) Prometheus + Grafana.
- **Scripts do the work, API orchestrates:** operations stay usable from the command line.
- **Storage behind an interface** (`StorageBackend`), so a cloud backend can be added without rewriting the logic.

## Technologies

| Area | Tools |
|---|---|
| OS / scripting | Linux, Bash, Python 3 |
| Database | PostgreSQL |
| API | FastAPI, Uvicorn, Pydantic |
| Containers | Docker, Docker Compose |
| Tests | pytest, shell-based restore tests |
| CI/CD | GitHub Actions, then GitLab CI |
| Monitoring | Prometheus, Grafana (planned) |
| Security | `.env` / Docker secrets, API key, checksum, encryption (`age` or GPG, planned) |

## Features

Planned features (see the [status table](#project-status) for the current state):

- Manual and scheduled PostgreSQL backups in compressed custom format.
- SHA-256 checksum for each backup and integrity verification.
- Restore into a target database with confirmation safeguards.
- Retention policy (for example 7 daily and 4 weekly backups) with a purge script.
- REST API to trigger, list and inspect backups and restores.
- Structured logs and an operations history.
- Health endpoint and Prometheus metrics.
- Documented security policies and procedures.

## Backup workflow

1. A scheduler or an API call (`POST /backups`) starts a backup.
2. The script connects to PostgreSQL with a dedicated, minimal-privilege role.
3. `pg_dump` produces a compressed dump.
4. A SHA-256 checksum is computed and stored with the metadata.
5. The file is (optionally) encrypted and written to the backups volume with restricted permissions.
6. The operation result (status, size, duration, checksum) is recorded and logged.
7. The retention script removes backups that exceed the policy.

## Restore workflow

1. Select a backup (`GET /backups`).
2. Verify its checksum.
3. Restore into a **test database first**, never directly over production by default.
4. Run validation queries (row counts, key tables).
5. Record the result and the elapsed time (measured recovery time).
6. Production restore requires an explicit confirmation flag.

The full procedure will be written in `docs/restore-procedure.md`.

## API endpoints

*Planned design. Not implemented yet.*

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Service health |
| POST | `/backups` | Trigger a backup |
| GET | `/backups` | List backups |
| GET | `/backups/{id}` | Backup details (status, size, checksum) |
| POST | `/restores` | Trigger a restore (explicit confirmation required) |
| GET | `/restores/{id}` | Restore status |
| GET | `/metrics` | Prometheus metrics |

All endpoints except `/health` require an API key.

## Security approach

- **Secrets:** never committed; `.env.example` only; Docker secrets where possible.
- **Least privilege:** dedicated database role for backups; non-root containers.
- **Access control:** API key for the API; restricted file permissions for backup files.
- **Integrity:** checksums verified before any restore.
- **Confidentiality:** optional encryption of backups at rest.
- **Traceability:** every operation is logged.
- **Safe defaults:** restore into a test database by default.
- **Supply chain:** pinned image versions and dependency scanning in CI (planned).

## ISO 27001-inspired security mapping

*Educational mapping only. It does not claim compliance. Control references follow the ISO/IEC 27001:2022 Annex A themes and should be verified against the standard before being reused elsewhere.*

| Project element | Related Annex A topic (educational) |
|---|---|
| Asset inventory (`docs/asset-inventory.md`) | A.5.9 Inventory of information and other associated assets |
| API key, role-based DB access | A.5.15 Access control; A.8.2 Privileged access rights |
| Secrets handling | A.5.17 Authentication information; A.8.5 Secure authentication |
| Backups and retention | A.8.13 Information backup |
| Restore tests and recovery time | A.5.30 ICT readiness for business continuity |
| Encryption of backups | A.8.24 Use of cryptography |
| Logging of operations | A.8.15 Logging |
| Monitoring and alerting | A.8.16 Monitoring activities |
| Incident procedure | A.5.24 Incident management planning and preparation; A.5.26 Response to information security incidents |
| Documented procedures | A.5.37 Documented operating procedures |
| Infrastructure as code / config in Git | A.8.9 Configuration management |

## Risk analysis

*Simplified and illustrative. Full version planned in `docs/risk-analysis.md`.*

| ID | Risk | Likelihood | Impact | Planned measure |
|---|---|---|---|---|
| R1 | Data loss (corruption, deletion) | Medium | High | Automated backups, retention, restore tests |
| R2 | Backup silently fails | Medium | High | Status tracking, alerting, checksum |
| R3 | Unauthorised access to backups | Low–Medium | High | File permissions, API key, encryption |
| R4 | Secret leaked in the repository | Medium | High | `.env` ignored, secret scanning in CI |
| R5 | Restore overwrites production by mistake | Low | High | Test restore by default, confirmation flag |
| R6 | Backups and database lost together | Medium | High | Future off-host / cloud copy |

## Installation

*Planned. Commands will be validated once the project is implemented.*

Prerequisites: Git, Docker, Docker Compose. On Windows, use Git Bash with Docker Desktop.

```bash
git clone https://github.com/Marwajouili/devops-backup-platform.git
cd devops-backup-platform
cp .env.example .env
```

## Configuration

Edit `.env` (never commit it). Planned variables:

| Variable | Description |
|---|---|
| `POSTGRES_DB` | Database name |
| `POSTGRES_USER` | Application database user |
| `POSTGRES_PASSWORD` | Database password |
| `BACKUP_DB_USER` | Dedicated backup role |
| `BACKUP_DB_PASSWORD` | Backup role password |
| `BACKUP_DIR` | Backup directory in the container |
| `RETENTION_DAILY` | Daily backups to keep |
| `RETENTION_WEEKLY` | Weekly backups to keep |
| `API_KEY` | API authentication key |
| `ENCRYPTION_RECIPIENT` | Public key for backup encryption (optional) |

## Execution

*Planned.*

```bash
docker compose up -d
curl -H "X-API-Key: $API_KEY" -X POST http://localhost:8000/backups
```

## Testing

Planned tests:

- Unit tests for the API (pytest).
- Backup creates a non-empty file with a valid checksum.
- Restore recreates the original data (end-to-end).
- Corrupted backup is rejected.
- Retention keeps exactly the expected number of files.
- Unauthorised API calls are rejected.

## CI/CD

Planned pipeline stages: lint → unit tests → build Docker image → restore test → secret scan. First on GitHub Actions, then ported to GitLab CI.

## Monitoring

Planned: `/metrics` endpoint (last backup status, age, duration, size), Prometheus scraping, a Grafana dashboard, and one alert when no successful backup exists within 24 hours.

## Screenshots

*To be added once the features are operational.*

| Screenshot | File |
|---|---|
| API documentation (Swagger) | `docs/images/swagger.png` *(to add)* |
| Successful backup log | `docs/images/backup-log.png` *(to add)* |
| Restore validation | `docs/images/restore.png` *(to add)* |
| Grafana dashboard | `docs/images/grafana.png` *(to add)* |
| CI pipeline run | `docs/images/ci.png` *(to add)* |

## Limitations

- Single-node, learning-oriented design. No high availability.
- Local backup storage until a cloud backend is added.
- Not a certified or audited ISO 27001 implementation.
- Not intended to protect production data as-is.

## Future improvements

- Cloud storage backend (Google Cloud Storage or S3).
- Infrastructure as code for the cloud storage resources.
- Point-in-time recovery with WAL archiving.
- Backup immutability and off-site copies.
- Role-based API access.

---

## License

MIT (to be confirmed).
