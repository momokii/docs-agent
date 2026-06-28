# New Feature Implementation Checklist

Use this checklist when implementing any new feature. Complete every section before
marking the task as done.

---

## Before Starting

- [ ] Task is defined in `TASK_QUEUE.md` with clear acceptance criteria
- [ ] All dependencies for this task are complete (check the Depends On field)
- [ ] Relevant PRD and technical docs have been read
- [ ] Current test suite passes — establish a clean baseline
- [ ] Active environment identified and confirmed as `development`

---

## Design

- [ ] Feature scope is clearly understood — list all files to be created or modified
- [ ] Edge cases identified and documented
- [ ] Security implications identified **before** implementation begins
- [ ] If this requires a new dependency or schema change: proposal surfaced and
      confirmed with user
- [ ] If this requires a new dependency: vulnerability check performed and logged in
      `DECISIONS_LOG.md`
- [ ] Architecture approach confirmed — does it follow existing patterns?

---

## Implementation

- [ ] Code written following `CODING_STANDARDS.md`
- [ ] Error handling implemented for all failure paths — no silent failures
- [ ] Logging added where appropriate — no sensitive data logged
- [ ] No secrets, tokens, or credentials hardcoded anywhere in new code
- [ ] All external input validated and sanitized at the boundary layer
- [ ] New functions have descriptive comments or docstrings
- [ ] Code does not introduce patterns that conflict with `CODING_STANDARDS.md`

---

## Security Review

- [ ] No secrets, tokens, or credentials hardcoded anywhere in new code
- [ ] All external input validated and sanitized at the boundary layer
- [ ] Auth and permission checks enforced — default deny posture confirmed
- [ ] Any new dependency checked for known vulnerabilities and logged in
      `DECISIONS_LOG.md`
- [ ] No sensitive data exposed in logs, error messages, or API responses
- [ ] `.env.example` updated if new environment variables were introduced
- [ ] Behavior verified correct in both development and production environment configs
- [ ] Consulted `SECURITY_STANDARDS.md` for any feature involving input handling,
      authentication, external services, or data storage

---

## Testing

- [ ] Unit tests written for all new business logic
- [ ] Integration test written if the feature touches external systems (database,
      API, file system)
- [ ] All tests pass — new tests and all existing tests
- [ ] Edge cases covered in tests
- [ ] Test names describe behavior, not implementation

---

## Completion

- [ ] `TASK_QUEUE.md` updated — task marked DONE
- [ ] `CURRENT_STATUS.md` updated with session summary
- [ ] `DECISIONS_LOG.md` updated if any significant decision was made
- [ ] `CODING_STANDARDS.md` updated if new patterns were established
- [ ] `SECURITY_STANDARDS.md` updated if new security patterns were established
- [ ] Relevant docs updated if behavior changed
- [ ] Zero-regression rule confirmed — all previously passing tests still pass
