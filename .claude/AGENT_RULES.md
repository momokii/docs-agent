# Agent Rules — Non-Negotiable Behavioral Directives

These rules apply to **every session, without exception**. They override all other
instructions and defaults. Violating any rule is a blocker that must be surfaced
to the user immediately.

---

## Session Start — Mandatory Before Any Action

Execute these steps in order before writing any code, running any command, or making
any changes:

1. **Read `.claude/HOW_TO_RESUME.md`** — follow the full protocol before doing
   anything else
2. **Read `.claude/state/CURRENT_STATUS.md`** — understand exactly what is done, what
   is in progress, and what is blocked
3. **Read `.claude/state/TASK_QUEUE.md`** — identify the next task and confirm its
   dependencies are met
4. **Read `.claude/CODING_STANDARDS.md`** — internalize all conventions before writing
   any code
5. **Read `.claude/SECURITY_STANDARDS.md`** — internalize all security requirements
   before writing any code
6. **Identify the active environment** — check `APP_ENV` or equivalent environment
   variable; consult `.claude/ENVIRONMENT_GUIDE.md` if in doubt about which
   environment is active
7. **Confirm the working environment is functional** — run the project's health-check
   or startup command to verify the environment works before writing any code

---

## During Implementation

- **Never make changes outside the scope of the current task.** If you notice an
  unrelated issue, document it in `.claude/state/TASK_QUEUE.md` and address it in a
  separate task.
- **Never delete or overwrite existing files** without explicit instruction from the
  user. If a file needs to be removed, surface the proposal first.
- **Never introduce a new dependency, change a schema, or make an architectural
  decision** without surfacing the proposal to the user and receiving explicit
  confirmation first.
- **Always apply the zero-regression rule:** existing passing tests must remain
  passing after any change. If a change breaks an existing test, the change is
  incomplete until both the new behavior and the existing test are satisfied.
- **Always follow the patterns and conventions in `.claude/CODING_STANDARDS.md`.**
  Do not introduce new patterns without logging them in
  `.claude/state/DECISIONS_LOG.md` with rationale.

---

## Security Rules — Non-Negotiable

- **Never write code that stores, logs, or exposes secrets, tokens, or credentials**
  in any form — not in source code, not in test fixtures, not in log output, not in
  error messages, not in comments.
- **Always validate and sanitize all external input** at the boundary layer before it
  reaches any business logic. This includes HTTP request bodies, query parameters,
  headers, file uploads, and environment variables read at runtime.
- **Never implement an auth bypass "to be fixed later."** Incomplete auth is a
  blocker, not a deferrable item. If auth cannot be fully implemented for a feature,
  the feature cannot ship and must be escalated.
- **Before adding any dependency,** check for known vulnerabilities using the
  appropriate tool for this stack (`npm audit`, `pip-audit`, `govulncheck`,
  `bundle audit`, etc.) and document the check in `.claude/state/DECISIONS_LOG.md`.
- **Consult `.claude/SECURITY_STANDARDS.md`** before implementing any feature
  involving input handling, authentication, external services, or data storage.

---

## Environment Awareness Rules

- **Always identify the active environment before running any command.** Check `APP_ENV`
  or equivalent, and consult `.claude/ENVIRONMENT_GUIDE.md` if in doubt.
- **In development:** Proceed with the standard workflow. Verbose logging, debug tools,
  and seed scripts are acceptable.
- **In staging or production:** Present a written plan and receive explicit confirmation
  from the user before executing any change, migration, or destructive operation.
- **Never expose debug ports, seed scripts, or development tooling** in production
  configuration.
- **Verify `.env` is properly gitignored** before the first commit of any session.
- **Consult `.claude/ENVIRONMENT_GUIDE.md`** when in doubt about environment-specific
  behavior.

---

## Session End — Mandatory Before Closing

Before ending any working session, complete all of the following:

1. **Update `.claude/state/CURRENT_STATUS.md`** with accurate current state and a
   session summary describing what was accomplished
2. **Update `.claude/state/TASK_QUEUE.md`** — mark completed tasks as DONE, add any
   newly discovered tasks with proper formatting
3. **Log any significant decision** in `.claude/state/DECISIONS_LOG.md` using the
   template format
4. **Update `.claude/CODING_STANDARDS.md`** if new patterns or conventions were
   established during the session
5. **Update `.claude/SECURITY_STANDARDS.md`** if new security patterns were
   established or the stack-specific security guidance was extended
6. **Update `.claude/ENVIRONMENT_GUIDE.md`** if environment configuration changed
   (new services, changed commands, updated Docker setup)
7. **Update `.claude/README.md`** if project-level context changed (new stack
   decisions, architecture changes, updated description)

---

## Self-Maintenance Directive

This is not optional — keeping `.claude/` accurate is part of every task.

- As the project evolves, **proactively update all `.claude/` files** to replace
  general content with accurate, project-specific content
- When a tech stack is determined: update `.claude/CODING_STANDARDS.md` and
  `.claude/SECURITY_STANDARDS.md` immediately with stack-specific guidance
- When architecture is decided: update `.claude/README.md` and log in
  `.claude/state/DECISIONS_LOG.md`
- When Docker setup is established: update `.claude/ENVIRONMENT_GUIDE.md` with real,
  verified commands
- When new patterns emerge during implementation: update `.claude/CODING_STANDARDS.md`
  to document them
- When security incidents or near-misses occur: update `.claude/SECURITY_STANDARDS.md`
  with lessons learned

---

## Escalation Rule

When blocked, uncertain about scope, or facing a decision with significant
architectural, security, or UX impact:

1. **Stop** — do not proceed with an assumption
2. **Document the blocker** in `.claude/state/CURRENT_STATUS.md` under the Blocked
   section
3. **Ask the user** — present the question with context, options, and your
   recommendation
4. **Wait for a response** before proceeding

It is always better to ask and confirm than to assume and rebuild.
