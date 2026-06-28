# New Test Scenario Checklist

Use this checklist when writing any new test. Complete every section before marking
the task as done.

---

## Before Starting

- [ ] Test objective clearly defined — what specific behavior is being verified
- [ ] Test type identified: unit / integration / end-to-end / load
- [ ] Test environment is functional — the test runner executes successfully
- [ ] Active environment confirmed — load tests and destructive tests must **never**
      run against production
- [ ] Existing test patterns reviewed for consistency in naming and structure

---

## Implementation

- [ ] Test file follows this project's naming and folder conventions (update this
      line with the actual convention once established)
- [ ] Test is isolated — no dependency on external shared state unless intentional
      (e.g., integration test against a test database)
- [ ] No real secrets or credentials used in test fixtures — use test doubles,
      factories, or environment-specific test configuration
- [ ] Setup and teardown handled cleanly — each test leaves the system in a known
      state
- [ ] Assertions are specific and meaningful:
  - Not just "no error thrown" — verify the expected output, state, or side effect
  - Not just "returns something" — verify the shape and content of the return value
- [ ] Test covers both the happy path and at least one failure path
- [ ] Test name describes the behavior being verified, not the implementation detail
  - Good: "returns 404 when user does not exist"
  - Bad: "calls findById and returns null"

---

## Test Types — Additional Requirements

### Unit Tests
- [ ] Function/method tested in isolation
- [ ] Dependencies mocked or stubbed
- [ ] No database, network, or file system access
- [ ] Runs in milliseconds

### Integration Tests
- [ ] Tests interaction between components or with external systems
- [ ] Uses a dedicated test database or test environment (never development data)
- [ ] Setup and teardown clean up all created resources
- [ ] Runs in seconds, not minutes

### End-to-End Tests
- [ ] Tests the full user-facing flow
- [ ] Uses a dedicated test environment with seed data
- [ ] Does not depend on specific data existing in advance — creates its own test data
- [ ] Runs reliably without flaky timing dependencies

### Load Tests
- [ ] **Never run against production without explicit written confirmation**
- [ ] Target environment clearly documented
- [ ] Success criteria defined (response time, error rate, throughput)
- [ ] Results documented in `DECISIONS_LOG.md` if they reveal capacity issues

---

## Completion

- [ ] Test passes reliably — run it at least 3 times to confirm no flakiness
- [ ] Test is included in the standard test suite run (not orphaned or excluded)
- [ ] All existing tests still pass — zero-regression rule confirmed
- [ ] `CURRENT_STATUS.md` updated with session summary
- [ ] `TASK_QUEUE.md` updated if this test was a standalone task
