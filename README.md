# Kodnest Careers

Production-ready monorepo for Kodnest Careers platform.

## Tech Stack

- **Frontend:** Next.js (TypeScript)
- **Backend:** Python FastAPI
- **Architecture:** Microservices, Event-driven
- **Data:** PostgreSQL, Redis
- **Deployment:** Docker, Kubernetes, GitHub CI/CD

## Repository Structure

- `frontend/` - Next.js application
- `backend/` - FastAPI core API
- `services/` - Microservices (auth, profile, job, resume, readiness, notification, analytics)
- `gateway/` - API Gateway
- `shared/` - Shared constants, schemas, DTOs
- `infrastructure/` - Terraform, Kubernetes, monitoring
- `docker/` - Docker Compose and service Dockerfiles
- `scripts/` - Seed data, migrations, maintenance
- `docs/` - Architecture, API contracts, PRD

## Getting Started

See individual module README files and `docs/` for setup and deployment.
