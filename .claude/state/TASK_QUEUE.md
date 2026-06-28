# Task Queue

This is the ordered, prioritized implementation backlog for this project. The agent
must consult this file at the start of every session to identify the next task.

> This backlog is empty pending the first user instruction. The agent must populate
> this file once the project goals, PRD, and initial scope are established.

---

## Active Tasks

None — awaiting first project task from user.

---

## Backlog

None — tasks will be added as the project scope is defined.

---

## Completed Tasks

None yet.

---

## Template Format

Use this exact format for every task added to the queue:

| Field               | Value                                               |
|---------------------|-----------------------------------------------------|
| **Task ID**         | TASK-001                                            |
| **Name**            | [Task name]                                         |
| **Priority**        | High / Medium / Low                                 |
| **Status**          | TODO / IN PROGRESS / DONE / BLOCKED                 |
| **Complexity**      | S / M / L                                           |
| **Depends On**      | [Task IDs this task requires to be done first]      |
| **Scope**           | [Exact description of what must be built]           |
| **Acceptance Criteria** | [What "done" looks like, measurable]            |
| **Security Concerns** | [Any security considerations specific to this task] |

### Task Entry Example

---

**TASK-001: Set up project scaffolding**

| Field | Value |
|-------|-------|
| Task ID | TASK-001 |
| Name | Set up project scaffolding |
| Priority | High |
| Status | TODO |
| Complexity | M |
| Depends On | None |
| Scope | Initialize the project with the chosen tech stack, configure linting, testing, Docker, and CI |
| Acceptance Criteria | Project builds, tests run, lint passes, Docker Compose starts the app |
| Security Concerns | `.env` must be gitignored, `.env.example` must exist, Docker must run as non-root |

---

## Agent Instructions

- When adding a task: copy the template above, fill in all fields, and place it in
  the Backlog section in priority order
- When starting a task: move it to Active Tasks and set status to IN PROGRESS
- When completing a task: move it to Completed Tasks, set status to DONE, and update
  `CURRENT_STATUS.md`
- When discovering a new task during work: add it to the Backlog with proper
  formatting — do not implement it in the current session unless it is a blocker
- When a task is blocked: set status to BLOCKED and document the blocker in the
  Security Concerns or a new "Blockers" field
