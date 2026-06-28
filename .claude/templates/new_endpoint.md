# New API Endpoint Checklist

Use this checklist when adding any new API endpoint. Complete every section before
marking the task as done.

---

## Before Starting

- [ ] Endpoint is defined in the API contract doc (if it exists)
- [ ] HTTP method, route, and expected behavior are clear
- [ ] Auth requirements are understood — is this endpoint public or protected?
- [ ] Active environment identified and confirmed as `development`
- [ ] Existing endpoint patterns reviewed for consistency

---

## Implementation

- [ ] Route registered in the router/controller layer
- [ ] Handler function created following existing patterns and conventions
- [ ] Input validation implemented at the handler layer — reject malformed requests
      before any business logic runs
- [ ] Business logic separated from handler layer (service/repository pattern)
- [ ] Correct HTTP status codes returned for all success and error cases:
  - `200` for successful reads/updates
  - `201` for successful creation
  - `204` for successful deletion with no response body
  - `400` for invalid input
  - `401` for missing or invalid authentication
  - `403` for insufficient permissions
  - `404` for resource not found
  - `409` for conflicts (duplicate, version mismatch)
  - `422` for valid syntax but semantically invalid input
  - `500` for unexpected server errors (never expose details)
- [ ] Error responses follow the project's standard error envelope
- [ ] No internal error details or stack traces exposed in error responses
- [ ] Caching layer integrated if applicable and consistent with existing patterns
- [ ] Response includes appropriate headers (Content-Type, Cache-Control, etc.)

---

## Security Review

- [ ] No secrets, tokens, or credentials hardcoded anywhere in new code
- [ ] All external input validated and sanitized at the boundary layer
- [ ] Auth and permission checks enforced on all protected routes
- [ ] Rate limiting applied if the endpoint is resource-intensive or publicly
      accessible
- [ ] Any new dependency checked for known vulnerabilities and logged in
      `DECISIONS_LOG.md`
- [ ] No sensitive data exposed in logs, error messages, or API responses
- [ ] `.env.example` updated if new environment variables were introduced
- [ ] Behavior verified correct in both development and production environment configs
- [ ] CORS configuration reviewed if the endpoint serves cross-origin requests
- [ ] Response does not leak information about internal architecture (database type,
      file paths, library versions)

---

## Testing

- [ ] Happy path test written — valid input returns expected response
- [ ] Input validation failure cases tested — invalid/missing fields return 400/422
- [ ] Auth/permission edge cases tested:
  - [ ] Unauthenticated request to protected endpoint returns 401
  - [ ] Insufficient permissions returns 403
  - [ ] Valid auth returns expected response
- [ ] All tests pass — new tests and all existing tests
- [ ] Edge cases covered (empty input, oversized payload, concurrent requests)

---

## Completion

- [ ] API contract documentation updated with the new endpoint
- [ ] `CURRENT_STATUS.md` updated with session summary
- [ ] `TASK_QUEUE.md` updated — task marked DONE
- [ ] `DECISIONS_LOG.md` updated if any significant decision was made
- [ ] Zero-regression rule confirmed — all previously passing tests still pass
