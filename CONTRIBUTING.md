# Contributing to SENTINEL

## Engineering Standards
1. Preserve strict module boundaries under `backend/app/modules/`. Do not create circular imports or bypass service interfaces.
2. Every protected endpoint must enforce backend RBAC (`require_permission(...)`) and `InstitutionContext` isolation.
3. Never commit secrets, real credentials, personal surveillance data, or institution-specific hardcoded logic.
4. Every schema change requires an Alembic migration with tested `upgrade()` and `downgrade()` paths.
5. Every state-changing operational action must record an entry in the append-only `audit_records` log.
6. Tests (`pytest` for backend, `vitest` for frontend) must pass before merging.
