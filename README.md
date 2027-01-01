# SENTINEL — Situational Awareness & Infrastructure Protection Platform

**Status:** Functional local demonstration prototype  
**Category:** Full-stack software engineering · Cybersecurity · Infrastructure monitoring

SENTINEL is a modular institutional monitoring and incident-management platform prototype. It brings together infrastructure visibility, device and integration monitoring, event management, incident workflows, role-based access controls, and audit records in one operational interface.

The project is designed for authorised institutional users and includes controls for institutional separation and accountable operations. It is a demonstration prototype, not a production-certified security or emergency-response system.

## Technology

- **Backend:** Python, FastAPI, SQLAlchemy, Alembic
- **Frontend:** React, TypeScript, Vite, Tailwind CSS
- **Data:** PostgreSQL with PostGIS
- **Operations:** Docker Compose, automated tests, synthetic integration simulator

## Main capabilities

- Institutional, facility, and user administration
- Device and integration visibility
- Event intake and incident-management workflows
- Situational maps and operational dashboards
- Reporting and analytics
- Access control and audit logging
- Synthetic integration simulator for local demonstrations

## Repository layout

- `backend/` — API, domain modules, database migrations, and tests
- `frontend/` — React operational interface
- `simulator/` — synthetic integration simulator
- `docs/` — architecture, API, security, audit, deployment, and demo documentation
- `scripts/` — backup and restore utilities

## Run locally

1. Copy `.env.example` to `.env` and replace every `CHANGE_ME_*` placeholder with locally generated values.
2. Start the services:

   ```bash
   docker compose up --build -d
   ```

3. Apply database migrations:

   ```bash
   docker compose exec backend alembic upgrade head
   ```

4. Open the frontend at `http://localhost:5173` and the API documentation at `http://localhost:8000/docs`.

See [deployment and recovery](docs/deployment/deployment-and-recovery.md) and [testing and limitations](docs/deployment/testing-and-limitations.md) before attempting any deployment beyond a local demonstration.

## Safety and scope

SENTINEL is intended for authorised situational awareness, infrastructure monitoring, and incident management. It does not implement facial recognition, biometric identification, persistent individual tracking, covert interception, or automated targeting or enforcement decisions.

This repository is provided as a software portfolio project. It has not been independently security-certified, and its presence here should not be interpreted as a claim of production readiness.
