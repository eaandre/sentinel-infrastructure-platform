# SENTINEL — National Situational Awareness, Infrastructure Protection & Incident Management Platform

**Version:** 2.0 Baseline  
**Architecture:** Modular Monolith with Service-Ready Boundaries  
**Stack:** Python 3.12+ / FastAPI / SQLAlchemy / Alembic / PostgreSQL + PostGIS / React + TypeScript + Vite + Tailwind CSS

> [!IMPORTANT]
> SENTINEL is designed strictly as an authorised situational-awareness, infrastructure-monitoring, and incident-management platform. It does not implement facial recognition, biometric identification, persistent individual tracking, covert interception, or automated targeting/enforcement decisions.

---

## Repository Structure

```text
sentinel/
├── backend/
│   ├── app/
│   │   ├── api/            # FastAPI routers & dependency wiring
│   │   ├── core/           # Config, security primitives, logging, spatial types, errors
│   │   ├── database/       # Engine, session, base, seed utilities
│   │   ├── modules/        # 11 isolated domain modules
│   │   └── main.py         # Application entrypoint
│   ├── migrations/         # Alembic migrations
│   └── tests/              # Unit, API, security, isolation, migration & E2E tests
├── frontend/               # React + TypeScript + Vite + Tailwind operational UI
├── simulator/              # Synthetic integration simulator exercising real ingestion
├── docs/                   # Architecture, ERD, API, security, deployment & ADRs
├── scripts/                # Backup, restore, migration & smoke scripts
├── docker-compose.yml
└── .env.example
```

---

## Quick Start (Docker Compose)

1. Copy `.env.example` to `.env` and replace all `CHANGE_ME_*` placeholders with strong local values.
2. Start PostgreSQL + PostGIS, Backend API, and Frontend UI:
   ```bash
   docker compose up --build -d
   ```
3. Run database migrations:
   ```bash
   docker compose exec backend alembic upgrade head
   ```
4. Open the operational UI at `http://localhost:5173` and API docs at `http://localhost:8000/docs`.

---

## Documentation Index

- [System Architecture](docs/architecture/system-architecture.md)
- [Database ERD & Isolation Rules](docs/architecture/database-erd.md)
- [Module Boundaries](docs/architecture/module-boundaries.md)
- [API Conventions](docs/api/api-conventions.md)
- [Integration Adapter Contract & Compatibility Register](docs/api/integration-adapter-contract.md)
- [Security, Privacy & NDPA Governance](docs/security/security-and-governance.md)
- [Deployment, Backup & Recovery Guide](docs/deployment/deployment-and-recovery.md)
- [Test Strategy & Known Limitations](docs/deployment/testing-and-limitations.md)
