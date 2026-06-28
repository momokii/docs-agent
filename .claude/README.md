# Project README — Agent Orientation Guide

## What This Repository Is

This repository is under active development through iterative AI-assisted coding. The
tech stack, architecture, and product goals will be defined as the project evolves.

> **Self-update directive:** After the first working session, the agent must update
> this section with the actual project description, tech stack, and high-level
> architecture.

---

## Agent Orientation Sequence

This file is the entry point for any agent arriving at this project cold. You are
reading it now. After completing this README, you **must** read the following files
in this exact order before taking any action:

| Step | File | Purpose |
|------|------|---------|
| 1 | `.claude/HOW_TO_RESUME.md` | Step-by-step protocol for starting any session |
| 2 | `.claude/state/CURRENT_STATUS.md` | What is done, in progress, and blocked right now |
| 3 | `.claude/state/TASK_QUEUE.md` | Ordered backlog of implementation tasks |
| 4 | `.claude/AGENT_RULES.md` | Non-negotiable behavioral rules for every session |
| 5 | `.claude/CODING_STANDARDS.md` | Coding conventions to follow before writing any code |
| 6 | `.claude/SECURITY_STANDARDS.md` | Security requirements governing all implementation |
| 7 | `.claude/ENVIRONMENT_GUIDE.md` | Environment definitions and agent behavior per env |

---

## Where to Find Things

| Resource | Location |
|----------|----------|
| Current project state | `.claude/state/CURRENT_STATUS.md` |
| Task backlog | `.claude/state/TASK_QUEUE.md` |
| Decision history | `.claude/state/DECISIONS_LOG.md` |
| Security requirements | `.claude/SECURITY_STANDARDS.md` |
| Environment setup | `.claude/ENVIRONMENT_GUIDE.md` |
| Feature checklist | `.claude/templates/new_feature.md` |
| Endpoint checklist | `.claude/templates/new_endpoint.md` |
| Test checklist | `.claude/templates/new_test.md` |
| Bug fix checklist | `.claude/templates/bug_fix.md` |

---

## Self-Update Directive

All `.claude/` files start as general, stack-agnostic content. They are **expected**
to evolve organically as the project takes shape. The agent **must**:

- **After each working session:** Update this README with any new project-specific
  knowledge discovered (stack, architecture, key decisions)
- **When the tech stack is determined:** Update `CODING_STANDARDS.md` and
  `SECURITY_STANDARDS.md` with stack-specific guidance
- **When architecture is decided:** Update this README and log in `DECISIONS_LOG.md`
- **When Docker setup is established:** Update `ENVIRONMENT_GUIDE.md` with real commands

This is not optional — keeping `.claude/` accurate and current is part of every task.

---

## Note to Future Agents

This infrastructure was bootstrapped before any product code existed. Every `.claude/`
file was written to be useful from day one while remaining general enough to work for
any tech stack. As you work on this project, you are expected to replace placeholder
content with accurate, project-specific content. The goal is that the **next** agent
arriving cold gets an even better orientation than you did.
