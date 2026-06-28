# Environment Guide

This document defines how environments are structured and how the agent must behave
differently depending on the active environment.

> **Self-update instruction:** Once the actual project stack and Docker setup are
> established, replace placeholder commands in this file with real, verified commands.

---

## Environment Definitions

| Environment | Purpose | Characteristics |
|---|---|---|
| `development` | Local development and feature work | Debug mode on, verbose logging, hot reload, relaxed auth optional, no real external services required |
| `staging` | Pre-production validation | Mirrors production config, uses real (sandboxed) services, no debug mode |
| `production` | Live system | No debug, minimal logging, hardened config, real services and secrets |

---

## Agent Behavior by Environment

### In `development`

- Verbose logging is acceptable and encouraged for debugging
- Debug ports and tools may be exposed (e.g., database GUIs, profilers, hot reload)
- Seed data scripts and fixtures may be run freely
- Hot reload and volume mounts are expected in Docker Compose
- The agent may run migrations, reset databases, and perform destructive operations
  freely (on local data only)

### In `staging` or `production`

The agent **must**:

- **Never run destructive commands** (`DROP`, `DELETE`, `TRUNCATE`, irreversible
  migrations) without explicit written confirmation from the user
- **Never directly modify production config files or secrets**
- **Present any proposed change as a written plan first** — do not execute immediately
- **Flag explicitly** if it detects it is operating in a non-development context
  (e.g., "WARNING: This appears to be a production environment. The following plan
  requires your explicit confirmation before execution:")
- **Never run seed scripts or fixtures** that could overwrite real data
- **Never expose debug ports** or development-only tooling

---

## Identifying the Active Environment

At the start of every session, before running any command:

```bash
# Check the environment variable (exact name depends on stack)
echo $APP_ENV

# Or check Docker Compose profile
docker-compose config --services
```

If the environment variable is not set or ambiguous, **assume development** but
**ask the user to confirm** before proceeding.

---

## Docker Compose Environment Pattern

All Docker-based projects must follow this override pattern:

| File | Purpose | Loaded When |
|------|---------|-------------|
| `docker-compose.yml` | Base service definitions, environment-agnostic | Always |
| `docker-compose.override.yml` | Development overrides: hot reload, debug ports, volume mounts | Automatically by Docker Compose |
| `docker-compose.prod.yml` | Production overrides: no volume mounts, resource limits, restart policies, no debug ports | Explicitly with `-f` flag |

### Commands

```bash
# Development (automatic — docker-compose.override.yml is loaded by default)
docker-compose up
docker-compose up -d
docker-compose down

# Production (explicit — only base + prod override)
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
docker-compose -f docker-compose.yml -f docker-compose.prod.yml down

# Running commands inside a service
docker-compose exec <service-name> <command>

# Viewing logs
docker-compose logs -f <service-name>
```

> The agent must always know which command applies to the current context and must
> **always ask** before running any Compose command that is not clearly development.

---

## `.env` File Pattern

| File | Committed? | Purpose |
|------|-----------|---------|
| `.env.example` | **Yes** | All required keys with placeholder values and description comments |
| `.env` | **No** | Actual development secrets and local configuration |
| `.env.staging` | **No** | Staging environment secrets |
| `.env.production` | **No** | Production environment secrets |

### Rules

- `.env.example` must be kept in sync with the codebase — when a new environment
  variable is introduced, add it to `.env.example` with a placeholder and comment
- Never commit any `.env` file except `.env.example`
- Verify all `.env*` files (except `.env.example`) are listed in `.gitignore` before
  the first commit of any session
- In Docker, pass environment variables at runtime using `--env-file` or Docker secrets,
  never by baking them into the image

---

## Database Environments

Each environment must use a separate database instance:

- **Development:** Local database (or Docker container), freely resettable
- **Staging:** Separate database instance with sandboxed/test data
- **Production:** Separate database instance with real data — never touch directly

### Migration Rules

- Migrations must be **idempotent and reversible** whenever possible
- In development: run migrations freely
- In staging: present migration plan before running
- In production: present migration plan, get explicit confirmation, and have a rollback
  plan ready before executing

---

## External Service Configuration

| Service Type | Development | Staging | Production |
|---|---|---|---|
| Email | Local mail catcher (e.g., Mailhog) | Sandbox provider | Real provider |
| Payment | Test/sandbox mode | Sandbox mode | Live mode |
| Third-party APIs | Mock or sandbox | Sandbox | Real credentials |
| File storage | Local filesystem or mock | S3-compatible (test bucket) | S3-compatible (production bucket) |

---

## Health Check Commands

> **Self-update instruction:** Replace these placeholders with the actual health
> check and test commands once the stack is established.

```bash
# Health check (update with real command)
curl http://localhost:3000/health
# or
docker-compose exec <app-service> healthcheck

# Test suite (update with real command)
docker-compose exec <app-service> npm test
# or
docker-compose exec <app-service> pytest
# or
make test
```

---

## Quick Reference — Environment Safety Matrix

| Action | Development | Staging | Production |
|--------|:-----------:|:-------:|:----------:|
| Run migrations | Free | Ask first | Written plan + confirm |
| Reset database | Free | Ask first | **Never** |
| Run seed scripts | Free | Ask first | **Never** |
| Change config | Free | Ask first | Written plan + confirm |
| Expose debug ports | Free | **Never** | **Never** |
| Install new dependency | Free | Ask first | Written plan + confirm |
| Run destructive queries | Free | **Never** | **Never** |
