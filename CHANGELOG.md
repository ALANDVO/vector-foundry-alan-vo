# Changelog

## 1.11.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint

### Added
- **Background Sync Job**: Periodic GitHub issue synchronization using APScheduler
  - Configurable sync interval via `GITHUB_SYNC_INTERVAL_MINUTES` (default 60 minutes)
  - Automatic startup/shutdown integration with FastAPI lifespan
  - Graceful handling when GitHub token is not configured
  - New dependency: `apscheduler==3.11.0`
- **Database Session for Background Tasks**: Added `get_async_session()` function for standalone sessions

### Changed
- Updated `rust-issue-tracker` feature status to **done** (all acceptance criteria met)
- Updated `.env.example` with `GITHUB_SYNC_INTERVAL_MINUTES` configuration

## 1.1.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

### Added
- **Sync Endpoints**: Manual sync trigger (`POST /api/v1/issues/sync`) and sync history (`GET /api/v1/issues/sync/history`) for Rust issue tracking
- **Sync Authentication**: Both endpoints require valid OIDC authentication (401 if unauthenticated)
- **Sync Response**: Returns issues_fetched, issues_created, issues_updated, status, timestamps
- **Tests**: Added unauthenticated rejection tests for both new endpoints

## 1.0.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

All notable changes to Vector Foundry will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-10-15

### Added
- **Project skeleton**: FastAPI backend with React + TypeScript + Vite frontend
- **Docker Compose stack**: Backend, frontend, Keycloak, PostgreSQL with healthchecks
- **CI/CD pipeline**: GitHub Actions workflow for backend tests, frontend typecheck/build/test, Docker builds
- **OIDC Authentication**: Keycloak integration with PKCE flow, role-based access (viewer/operator/admin)
- **Rust Issue Tracker**: GitHub API ingestion for rust-lang/rust tracking issues with SQLite storage
- **Stabilization Analysis Engine**: Deterministic 0-100 readiness scoring with checklist parsing, blocker detection, unresolved question extraction
- **Three Workflows**:
  - Browse/Search: Filterable, sortable issue list with pagination
  - Detail View: Full issue with checklist, analysis, readiness score, blockers, questions
  - Comparison: Side-by-side metrics for up to 6 issues
- **LLM Insights (Optional)**: Multi-provider support (OpenAI-compatible, Anthropic, Gemini, Ollama) for advisory summaries
- **Documentation**: README with architecture diagram, API reference, deployment guide, AI/ML evaluation section
- **Portfolio metadata**: portfolio.json with schema_version, workflows, auth, llm_providers

### Security
- No hardcoded secrets; all credentials via environment variables
- HttpOnly SameSite cookies for session management
- CSRF protection on state-changing operations
- Token redaction in error responses
- Demo mode explicitly enabled, refused in production
- Audit logging for all mutations

### Testing
- 12+ backend tests covering health, issues API, analysis engine, GitHub sync, auth, LLM
- 3+ frontend tests covering app rendering, authentication context, navigation
- Integration tests for cross-service workflows

### Infrastructure
- Non-root Docker users for all services
- .dockerignore files for minimal build contexts
- SQLite for development, PostgreSQL-ready for production
- Keycloak realm import ready for SAML broker setup

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
