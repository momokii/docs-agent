# Coding Standards — General Best Practices

This document defines the coding conventions and standards for this project. It starts
as stack-agnostic guidance and must be updated with language and framework-specific
rules as the tech stack becomes known.

---

## General Principles

- **Clarity over cleverness.** Code is read far more than it is written. Optimize for
  readability. If a clever solution requires explanation, prefer the straightforward
  one.
- **One responsibility per function, file, and module.** A function does one thing.
  A file contains one logical unit. A module owns one domain.
- **Explicit is better than implicit.** Do not rely on magic, hidden state, or
  undocumented side effects. Callers should understand what a function does from its
  signature and name alone.
- **Fail fast and loudly.** Surface errors at the earliest possible point. Do not let
  invalid state propagate through the system. A crash at the boundary is better than
  silent corruption in the database.

---

## Naming Conventions

> These are general guidelines. Once the tech stack is determined, follow the
> established convention for that ecosystem.

| Element | Convention | Examples |
|---------|-----------|----------|
| Files | `kebab-case` for most ecosystems; follow the established pattern once determined | `user-service.ts`, `auth_handler.py` |
| Functions/methods | Descriptive verb-noun pairs | `getUserById`, `validateInput`, `calculateTotal` |
| Constants | `UPPER_SNAKE_CASE` | `MAX_RETRY_COUNT`, `DEFAULT_TIMEOUT` |
| Boolean variables | Prefix with `is`, `has`, `should`, `can` | `isActive`, `hasPermission`, `shouldRetry` |
| Classes/types | `PascalCase` | `UserService`, `AuthToken` |
| Variables | Descriptive, no abbreviations | `userCount`, `requestPayload` |

### Naming Anti-Patterns

- Single-letter variables outside of loop indices (`i`, `j`, `k`)
- Abbreviations that are not universally understood (`usr`, `mgr`, `svc` in new code)
- Names that describe implementation rather than purpose (`dataList` vs `activeUsers`)
- Prefixing every variable with its type (`strName`, `intCount`)

---

## Code Organization

- **Group by feature or domain**, not by file type. Prefer `users/controller.ts`,
  `users/service.ts` over `controllers/userController.ts`, `services/userService.ts`
  once the project has more than a handful of files.
- **Co-locate related code.** Tests live near the code they test. Types live near the
  code that uses them.
- **Barrel exports sparingly.** Do not create index files that re-export everything —
  they defeat tree-shaking and obscure dependency graphs.

---

## Error Handling

- **Never silently swallow errors.** Every caught exception must either be handled,
  transformed, or re-thrown with additional context.
- **All errors must be logged** with sufficient context to reproduce the issue:
  what operation was attempted, what input was provided, and what the error was.
- **User-facing errors must never expose internal details.** Stack traces, file paths,
  database queries, and system architecture must never appear in API responses or
  client-visible error messages.
- **Use typed errors** when the language supports it. Distinguish between validation
  errors, authorization errors, not-found errors, and system errors.
- **Return meaningful status codes** in HTTP responses. Do not return `200 OK` with an
  error body.

---

## Testing

- **Every new feature must include at least one test** that verifies the core behavior.
- **Every bug fix must include a regression test** that fails without the fix and
  passes with it.
- **Tests must be runnable with a single command.** The test command must be documented
  in `ENVIRONMENT_GUIDE.md` or the project README.
- **Tests must be deterministic.** No tests that pass sometimes and fail sometimes. If
  a test depends on timing, randomness, or external state, it must use proper mocking
  or be marked as an integration test that runs separately.
- **Test names must describe the behavior being verified**, not the implementation
  detail. "Returns 404 when user does not exist" not "calls findById and returns null."

---

## Documentation

- **Every public function must have a descriptive comment or docstring** explaining
  what it does, what parameters it expects, and what it returns.
- **Every non-obvious decision in code must have an inline comment** explaining *why*,
  not *what*. The code shows what; the comment explains why this approach was chosen
  over alternatives.
- **Keep comments accurate.** Stale comments are worse than no comments. If you change
  behavior, update the comment in the same change.
- **Do not comment out code and leave it in the file.** Version control preserves
  history. Dead code in the file is noise.

---

## Dependency Management

- **Prefer well-maintained, widely adopted packages** over obscure alternatives.
  Check stars, last publish date, and download count before adding a dependency.
- **Pin dependency versions.** Avoid open-ended ranges that auto-upgrade to potentially
  breaking or vulnerable versions.
- **Before adding any dependency,** check for known vulnerabilities and document the
  decision in `state/DECISIONS_LOG.md` with rationale and confirmation that a
  vulnerability check was performed.
- **Do not add a dependency for functionality that is trivial to implement** in a few
  lines of code. The maintenance cost of a dependency outweighs the convenience of
  not writing a 10-line utility function.

---

## Git Conventions

- **Commit messages must be descriptive.** Use imperative mood: "Add user validation"
  not "added validation" or "fix."
- **One logical change per commit.** Do not mix unrelated changes in a single commit.
- **Do not commit generated files, build artifacts, `.env` files, or secrets.**
- **Verify `.gitignore` is correct** before the first commit of any session.

---

> **Self-update instruction:** When the tech stack is confirmed, replace this file's
> general rules with language/framework-specific conventions, linting config references,
> formatter settings, and actual patterns observed in the codebase. Add sections for:
> - Linter and formatter configuration (ESLint/Prettier, Ruff/Black, etc.)
> - Framework-specific patterns (React hooks, Django views, Express middleware, etc.)
> - Project-specific abstractions and their proper usage
> - File and folder structure conventions observed in the actual codebase
