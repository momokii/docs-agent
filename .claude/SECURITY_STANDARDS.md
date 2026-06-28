# Security Standards — Mandatory Requirements

This document governs all security decisions made during development. The agent
**must** consult this file before implementing any feature that involves data input,
authentication, external communication, or storage.

> **Self-update instruction:** When the tech stack is confirmed, extend this file
> with language and framework-specific security guidance (e.g., ORM injection
> prevention, CORS configuration, CSRF protection, rate limiting middleware,
> security headers).

---

## Secrets & Environment Variable Management

- **Never hardcode secrets, API keys, tokens, passwords, or any sensitive value** in
  source code — not even in test files, fixtures, comments, or documentation.
- **All secrets must be managed via environment variables** loaded from `.env` files
  that are excluded from version control via `.gitignore`.
- **A `.env.example` file must always exist** at the project root, containing all
  required variable names with placeholder values and a description comment for each.
  This file is committed to the repository.
- **The agent must never log, print, or expose environment variable values** in output,
  error messages, debug statements, or test assertions.
- **Verify `.env` is listed in `.gitignore`** before writing any code that reads from
  it. If `.env` is not gitignored, add it before proceeding.

### `.env` File Structure

```
# .env.example — committed to repository
# Copy this file to .env and fill in real values

# Application environment (development | staging | production)
APP_ENV=development

# Example: database connection (use a real URL in .env)
DATABASE_URL=postgresql://user:password@localhost:5432/dbname

# Example: API key for external service
EXTERNAL_API_KEY=your-api-key-here
```

---

## Environment Configuration

- **Three environments must be distinguished:** `development`, `staging`, `production`.
- **An `APP_ENV` or equivalent variable** must control environment-specific behavior.
- **Configuration that differs per environment** (log level, debug mode, external
  service URLs, rate limits) must be driven by environment variables — never by
  hardcoded conditionals.
- **Never commit environment-specific secrets** or configuration files to the
  repository. Use `.env.*` files (all gitignored) for local overrides.

---

## Input Validation & Sanitization

- **All external input must be validated and sanitized** before use in any business
  logic. This includes:
  - HTTP request bodies and query parameters
  - Headers that influence behavior
  - File uploads (name, type, size, content)
  - Environment variables read at runtime from untrusted sources
- **Validation must happen at the boundary layer** (handler/controller) before input
  reaches the service or data layer. Do not defer validation to deeper layers.
- **Never trust client-supplied data** for authorization decisions. A user ID from a
  request body must never be used to determine access — use the authenticated session
  or token instead.
- **Reject and return a clear error** for any input that does not conform to the
  expected schema. Do not attempt to silently coerce, guess, or auto-correct invalid
  input.
- **Use parameterized queries** for all database operations. Never construct SQL,
  NoSQL, or any query language using string concatenation with user input.

---

## Authentication & Authorization

- **Authentication and authorization logic must never be implemented ad-hoc.** Use the
  established framework/library pattern for this stack once determined. If no pattern
  exists yet, propose one and confirm with the user before implementing.
- **All protected routes must enforce auth checks.** Default to deny — a route without
  an explicit auth middleware is a security bug, not an oversight.
- **Never implement a "skip auth for now, add later" pattern.** Incomplete auth is a
  blocker and must be raised immediately. There is no "temporary" auth bypass that is
  acceptable.
- **Session tokens and JWTs must be validated on every request**, not just at login.
  Check expiration, signature, and issuer on every authenticated call.
- **Password storage must use a strong hashing algorithm** (bcrypt, scrypt, Argon2).
  Never use MD5, SHA1, or plain SHA for password hashing.

---

## Dependency Security

- **Before adding any new dependency,** check for known vulnerabilities using the
  appropriate tool for the stack:
  - Node.js: `npm audit` or `yarn audit`
  - Python: `pip-audit` or `safety check`
  - Go: `govulncheck`
  - Ruby: `bundle audit`
  - Rust: `cargo audit`
- **Prefer well-maintained, widely adopted packages** over obscure alternatives. Check
  last publish date, star count, and maintenance activity.
- **Pin dependency versions.** Avoid open-ended ranges (`^`, `~`, `*`) that
  auto-upgrade to potentially breaking or vulnerable versions.
- **Log any new dependency added** in `state/DECISIONS_LOG.md` with:
  - Package name and version
  - Rationale for adding it
  - Confirmation that a vulnerability check was performed and the result

---

## Docker & Container Security

- **Never run application containers as root.** Use a non-root user in the Dockerfile:
  ```dockerfile
  RUN addgroup --system appgroup && adduser --system --ingroup appgroup appuser
  USER appuser
  ```
- **Do not expose unnecessary ports** in production Compose configuration. Only expose
  the ports that external traffic needs to reach.
- **Never commit `.env` files.** Use Docker secrets or environment variable injection
  at runtime for production deployments.
- **Use specific image tags.** Never use `latest` in production configurations. Pin to
  a specific version or digest (e.g., `node:20.11-alpine`, not `node:latest`).
- **Minimize the attack surface** in Dockerfiles: use multi-stage builds, remove build
  tools from the final image, and do not install unnecessary packages.

---

## Data Protection

- **Classify all data** by sensitivity level: public, internal, confidential,
  restricted. Apply appropriate protections based on classification.
- **Encrypt sensitive data at rest** using the stack's standard encryption mechanism
  (database-level encryption, field-level encryption for PII).
- **Encrypt all data in transit** using TLS. Never transmit credentials or sensitive
  data over unencrypted connections.
- **Log access to sensitive data** for audit purposes. Do not log the sensitive data
  itself.

---

## Logging & Monitoring Security

- **Never log sensitive data** — passwords, tokens, credit card numbers, PII, session
  IDs, or any data classified as confidential or restricted.
- **Log security-relevant events:** failed authentication attempts, permission denials,
  rate limit hits, input validation failures, and unexpected access patterns.
- **Ensure log integrity.** Logs should be written to a destination that cannot be
  tampered with by the application itself (centralized logging, append-only files).

---

## Incident Response

- **If a security vulnerability is discovered** during development (in your own code or
  in a dependency), document it in `CURRENT_STATUS.md` as blocked and escalate to the
  user immediately. Do not attempt to quietly fix and move on.
- **If credentials or secrets are accidentally committed,** treat it as a breach:
  rotate the exposed credentials immediately, even if the commit was quickly reverted.
  Git history preserves everything.
