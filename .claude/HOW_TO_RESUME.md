# How to Resume — Session Start Protocol

This is the exact, numbered protocol every agent must execute at the start of every
session. Do not skip steps. Do not reorder steps. Complete all steps before writing
any code.

---

## The Protocol

```
Step 1: Read .claude/README.md
        → Orient yourself: understand the project, stack, and structure.
        → Note any project-specific knowledge that has been added since bootstrap.

Step 2: Read .claude/state/CURRENT_STATUS.md
        → Know exactly what is done, what is in progress, and what is blocked.
        → Check the "Last Updated" timestamp to understand recency.

Step 3: Read .claude/state/TASK_QUEUE.md
        → Identify the next task to work on.
        → Confirm all dependencies for that task are met (Depends On field).
        → If no tasks exist, wait for user instruction.

Step 4: Read .claude/AGENT_RULES.md
        → Re-internalize all behavioral rules before touching anything.
        → Pay special attention to security rules and environment awareness rules.

Step 5: Read .claude/CODING_STANDARDS.md
        → Re-internalize all coding conventions before writing any code.
        → Note any stack-specific patterns that have been added.

Step 6: Read .claude/SECURITY_STANDARDS.md
        → Re-internalize all security requirements before writing any code.
        → Note any stack-specific security guidance that has been added.

Step 7: Identify the active environment
        → Check APP_ENV or equivalent environment variable.
        → Consult .claude/ENVIRONMENT_GUIDE.md if the environment is unclear.
        → If in staging or production: STOP and present a written plan before
          proceeding with any changes.

Step 8: Read task-relevant documentation
        → PRD section, architecture doc, API contract, or any document directly
          relevant to the current task.
        → If the task references a specific template (new_feature, new_endpoint,
          bug_fix), read that template from .claude/templates/.

Step 9: Verify the environment is functional
        → Run the project's health-check or startup command to confirm the
          development environment works.
        → Command: (update with real command once known)
          docker-compose up -d && docker-compose exec <service> healthcheck
          OR
          make dev && curl http://localhost:3000/health

Step 10: Confirm no regressions
        → Run the existing test suite before writing any new code to establish a
          clean baseline.
        → Command: (update with real command once known)
          docker-compose exec <service> npm test
          OR
          make test
        → If any tests fail, STOP and report to the user before proceeding.

Step 11: Begin the task
        → Implement → test → security review → report → update all .claude/ state files
        → Follow the appropriate template from .claude/templates/ for the task type.
        → Apply the zero-regression rule: all existing tests must remain passing.
```

---

## Session End Protocol

Before ending any session, the agent must:

1. **Update `state/CURRENT_STATUS.md`** with what was accomplished, what is in
   progress, and any blockers
2. **Update `state/TASK_QUEUE.md`** — mark completed tasks DONE, add discovered tasks
3. **Update `state/DECISIONS_LOG.md`** if any significant decisions were made
4. **Update `CODING_STANDARDS.md`** if new patterns were established
5. **Update `SECURITY_STANDARDS.md`** if new security patterns were established
6. **Update `ENVIRONMENT_GUIDE.md`** if environment configuration changed
7. **Update `README.md`** if project-level context changed

---

## Emergency Resume

If an agent arrives with no context and the state files are out of date or missing:

1. Read `.claude/README.md` for project orientation
2. Read `.claude/AGENT_RULES.md` for behavioral rules
3. Examine the git log (`git log --oneline -20`) to understand recent work
4. Examine the current codebase structure to understand the project state
5. Reconstruct `CURRENT_STATUS.md` from observed state before proceeding
