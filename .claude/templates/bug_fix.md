# Bug Fix Checklist

Use this checklist when investigating and resolving any bug. Complete every section
before marking the task as done.

---

## Reproduce First

**Do not touch any code until the bug is reproducible.**

- [ ] Bug is reproducible — repro steps documented before touching any code
- [ ] Expected behavior clearly stated: "When X happens, Y should occur"
- [ ] Actual broken behavior clearly stated: "When X happens, Z occurs instead"
- [ ] Active environment confirmed — reproduction performed in `development` only
- [ ] If the bug is not reproducible: document what was attempted and escalate to user

---

## Root Cause Analysis

**Do not apply a fix until the root cause is understood.**

- [ ] Root cause identified and documented before any fix is applied
- [ ] Checked whether the same bug pattern exists in related areas of the codebase
  (if it broke here, it might be broken elsewhere too)
- [ ] Assessed whether the bug has security implications:
  - Data exposure (is sensitive data leaking?)
  - Auth bypass (can someone access something they should not?)
  - Injection risk (can malformed input cause harm?)
  - **If yes to any: escalate to user immediately before proceeding**
- [ ] Root cause explanation is clear enough that another agent could understand it
  without re-investigating

---

## Fix

- [ ] Minimal, targeted fix applied — no opportunistic refactoring in the same change
- [ ] Fix resolves **only** the stated bug — no scope creep
- [ ] Fix does not introduce new behavior beyond resolving the specific bug
- [ ] If the fix touches auth, security, or data handling: consulted
      `SECURITY_STANDARDS.md` before applying
- [ ] If the same root cause exists elsewhere: documented the additional locations in
      `TASK_QUEUE.md` as a new task (do not fix them in this change)
- [ ] Code follows `CODING_STANDARDS.md` conventions

---

## Verification

- [ ] Bug is no longer reproducible with the fix applied
- [ ] Regression test written and passing — the test must:
  - Fail without the fix (proving it catches the bug)
  - Pass with the fix (proving the fix works)
- [ ] Full test suite passes — zero-regression rule confirmed
- [ ] Edge cases around the bug are tested (similar inputs, boundary conditions)
- [ ] Fix verified in development environment

---

## Completion

- [ ] `DECISIONS_LOG.md` updated if root cause revealed an important insight about
      the system (e.g., "Discovered that X component does not handle Y condition")
- [ ] `CURRENT_STATUS.md` updated with session summary
- [ ] `TASK_QUEUE.md` updated — task marked DONE
- [ ] If additional instances of the same bug pattern were found: new tasks added to
      `TASK_QUEUE.md` for each
- [ ] If the fix required a pattern change: `CODING_STANDARDS.md` updated to document
      the correct pattern

---

## When You Cannot Fix It

If the bug cannot be resolved in the current session:

1. Document everything learned so far in `CURRENT_STATUS.md`
2. Add the bug as a task in `TASK_QUEUE.md` with all repro steps and partial
   root cause analysis
3. Update `CURRENT_STATUS.md` to show the bug as BLOCKED with the reason
4. Escalate to the user with a clear summary of:
   - What is known
   - What is not known
   - What was attempted
   - What the recommended next step is
