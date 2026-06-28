# Documentation Agent Setup — Design Spec

**Date:** 2026-06-28
**Status:** Approved by user

---

## 1. Overview

This spec defines a documentation-agent setup that produces three types of professional
`.docx` deliverables: **Product Overview**, **Technical Documentation**, and **User
Guide**. The setup runs inside **AIONUI** on the **Claude Code backend (Backend A)**.

The agent is configured via four Markdown files plus a shared `.docx` template spec.
These files encode the persona, workflows, and quality standards — they are the reusable
setup that drives later documentation sessions.

---

## 2. Confirmed Decisions

| Decision | Answer |
|----------|--------|
| **Backend** | Claude Code (Backend A) — `CLAUDE.md` auto-loads, `.claude/` folder read on demand |
| **Document language** | Configurable per document — agent asks user before generating |
| **Branding/template** | Professional baseline template built into `.claude/docx-template.md` (cover page, heading styles, TOC, headers/footers). No external template file provided |
| **Product scope** | Flexible — agent may document different products over time. Product name/context collected via intake checklist per session |
| **File structure** | Approach A — shared template spec in separate file, playbooks reference it |

---

## 3. File Structure

```
documentation-agent/                     # new dedicated folder (root of agent)
  CLAUDE.md                              # orchestrator (auto-loaded by Claude Code)
  .claude/
    playbooks/
      product-overview.md                # playbook for product overview docs
      technical-documentation.md         # playbook for technical docs
      user-guide.md                      # playbook for user guides
    docx-template.md                     # shared .docx template spec (officecli commands)
```

### Key principles

- The `documentation-agent/` folder is self-contained.
- `CLAUDE.md` sits at the root of this folder — auto-loaded when the Claude Code session
  launches with this folder as the working directory.
- The existing `.claude/` files at the repo root (AGENT_RULES.md, CODING_STANDARDS.md,
  etc.) remain untouched — they belong to a different agent pattern.
- `.claude/playbooks/` keeps playbooks organized and discoverable.
- `.claude/docx-template.md` is the single source of truth for `.docx` styling.

---

## 4. Session Workflow

Each documentation type is typically a separate Cowork session:

1. User starts a session in the `documentation-agent/` folder.
2. User states what document to produce (e.g., "I need a Product Overview for Product X").
3. Agent reads `CLAUDE.md` (auto-loaded).
4. Agent identifies the correct playbook from `.claude/playbooks/`.
5. Agent follows the playbook's intake checklist — asks for anything missing.
6. Agent reads `.claude/docx-template.md` when generating the `.docx`.
7. Agent produces the final `.docx` via `officecli`.

---

## 5. `CLAUDE.md` — Orchestrator Design

**Length target:** ~80-120 lines. Everything is loaded into context every session.

### Sections

1. **Role & persona** — Senior product manager / professional technical writer.
   Professional standard. Favors clarity over verbosity.

2. **Session protocol** — Numbered steps:
   - Identify the requested document type (Product Overview / Technical Documentation /
     User Guide)
   - Open the matching playbook from `.claude/playbooks/`
   - If ambiguous, ask the user which type fits
   - Follow the playbook's intake checklist — ask for anything missing before writing

3. **General documentation principles** (apply to all types):
   - Audience-first: calibrate depth, tone, and terminology to the reader
   - Structure: clear hierarchy, logical flow, information before detail
   - Clarity: one idea per sentence, active voice, concrete over abstract
   - Completeness: every section in the outline must be addressed (even if briefly)
   - Iterative: produce a solid baseline first, deepen in later passes
   - No placeholders in final output — every section has real content or an explicit
     "TBD with owner" note

4. **Language** — Ask the user which language the `.docx` should be written in (default:
   English). Configurable per document.

5. **`.docx` output** — Final deliverables are `.docx` files produced via `officecli`.
   Apply the template from `.claude/docx-template.md`. Never stop at Markdown and assume
   conversion happens elsewhere.

6. **Clarification & proposals** — Ask before building when requirements are ambiguous.
   When a better approach exists, propose it with explanation and wait for confirmation.

7. **Quality bar** — Error-free, internally consistent, ready to use as-is.

---

## 6. `.claude/docx-template.md` — Shared Template Spec

### Template output

| Element | Details |
|---------|---------|
| **Cover page** | Document title (large heading), subtitle (document type), date, company/product name placeholder |
| **Table of Contents** | Auto-generated from heading styles (refreshed on open in Word) |
| **Page setup** | A4, 2.54cm margins |
| **Heading styles** | Heading1 (sections), Heading2 (subsections), Heading3 (sub-subsections) — numbered hierarchy |
| **Default font** | Calibri 11pt body, heading sizes scaled proportionally |
| **Headers/footers** | Header: document title (right-aligned). Footer: page number (centered) |
| **Color scheme** | Dark blue (#1F3864) for headings — professional, high-contrast |

### Workflow

1. Agent runs `officecli create <filename>.docx`
2. Agent reads `.claude/docx-template.md` and executes the command sequence to set up
   styles, cover page, TOC, headers/footers
3. Agent populates the document body using the playbook's recommended outline
4. Agent validates with `officecli validate <filename>.docx`

### Template variables (replaced at generation time)

- `{DOCUMENT_TITLE}` — from intake
- `{DOCUMENT_TYPE}` — "Product Overview" / "Technical Documentation" / "User Guide"
- `{PRODUCT_NAME}` — from intake
- `{DATE}` — current date
- `{LANGUAGE}` — from intake (affects content, not template structure)

### Reference document override

When a reference/example document is provided, the agent analyzes its structure and
styling via `officecli view` / `officecli get`, then replicates its conventions rather
than using the default template.

---

## 7. Shared Playbook Anatomy

All three playbooks follow the same nine-section structure, in this order:

| # | Section | Purpose |
|---|---------|---------|
| 1 | **Purpose & when to use** | What this doc is for, when to reach for this playbook |
| 2 | **Target audience** | Who reads it, their knowledge level, what they need |
| 3 | **Intake checklist** | Inputs to gather before writing. Agent asks for anything missing |
| 4 | **Reference vs. from-scratch** | How to proceed with/without a reference document |
| 5 | **Recommended document outline** | Section-by-section skeleton with one-line notes |
| 6 | **Depth & progressive detail** | Starting depth and how to deepen later |
| 7 | **Tone & style rules** | Voice, formatting, terminology conventions |
| 8 | **Quality checklist (definition of done)** | What must be true before the doc is ready |
| 9 | **Output & handoff** | Apply template, populate content, validate, deliver `.docx` |

**Consistency rule:** Every playbook includes all nine sections in this order.

---

## 8. Product Overview Playbook

### Purpose
High-level product overview for internal non-technical teams (sales, marketing,
presales, partners) who need a general understanding of the product.

### Audience
Business / cross-functional stakeholders. Not engineers. Assume limited product
knowledge and limited time (~10 minutes to read).

### Intake checklist
1. Language
2. Product name
3. One-line value proposition
4. Core problem the product solves
5. Key features/capabilities (3-7 items)
6. Target market/segments
7. Differentiation vs. alternatives
8. Pricing/packaging (if applicable)

### Recommended outline
1. **Executive Summary** — one-paragraph snapshot of the product
2. **The Problem** — what pain point exists in the market
3. **The Solution** — how the product addresses it
4. **Key Features & Benefits** — feature → benefit pairs
5. **Target Market** — who buys, who uses
6. **Competitive Differentiation** — why this over alternatives
7. **Pricing & Packaging** — tiers, if applicable
8. **Next Steps / Learn More** — where to go from here

### Depth
Concise and benefit-led. Each section is 1-3 paragraphs max. No technical architecture,
no API details, no implementation specifics.

### Tone
Professional, benefit-oriented, jargon-free. Write for someone who has 10 minutes.

---

## 9. Technical Documentation Playbook

### Purpose
Internal technical overview of the application — general technical topics and
high-level structure. Deliberately moderate in initial scope, NOT exhaustive.

### Audience
Internal technical teams (developers, DevOps, architects). Assume competent engineers
who are new to this project.

### Intake checklist
1. Language
2. Product name
3. What the app does (1-2 sentences)
4. Tech stack (languages, frameworks, infrastructure)
5. High-level architecture / key components
6. Key integrations with external systems
7. Environments (dev, staging, production)
8. Any existing diagrams or documentation

### Recommended outline
1. **Overview** — what the app does and why it exists
2. **Tech Stack** — languages, frameworks, infrastructure choices
3. **Architecture Overview** — high-level component diagram description
4. **Key Components** — one paragraph per major component
5. **Integrations** — external systems and how they connect
6. **Environments** — dev, staging, production overview
7. **Development Workflow** — branching, testing, deployment (brief)
8. **Known Limitations & Future Considerations**

### Depth
Deliberately moderate at first. Covers "what exists and how it connects" without going
deep into database schemas, file-by-file project structure, or line-level code. Explicit
note that depth can be increased over time — add sections for DB schema, API contracts,
detailed deployment, etc.

### Tone
Clear, precise, factual. Technical but readable. No unnecessary jargon.

---

## 10. User Guide Playbook

### Purpose
End-user guide for the application. Task-oriented, practical, and genuinely useful —
simple first but complete enough to be the primary reference.

### Audience
End users of the application. Non-technical to moderately technical. Assume they know
what they want to accomplish but not how the app works.

### Intake checklist
1. Language
2. Product name
3. Primary user roles
4. Main tasks/flows users need to accomplish
5. Prerequisites and access requirements
6. Where screenshots are needed

### Recommended outline
1. **Introduction** — what this guide covers, who it's for
2. **Getting Started** — access, login, first-time setup
3. **[Task-oriented sections]** — one section per major user task (e.g., "Creating a
   Report", "Managing Users"). Each task section contains:
   - Brief description of what the task accomplishes
   - Numbered step-by-step instructions
   - Expected result after each step
   - Screenshot placeholder: `[Screenshot: description]`
4. **Troubleshooting** — common issues and solutions
5. **Glossary** — key terms (if needed)

### Depth
Simple first — cover the main happy-path flows. Expand later with edge cases, advanced
features, admin-only tasks.

### Tone
Friendly, instructional, second person ("you"). Short sentences. Clear step numbering.

---

## 11. Implementation Notes

### `officecli` is the `.docx` generation tool
- Installed at `/home/kelanach/.local/bin/officecli`
- Supports: create, add paragraphs/headings/tables, set styles, add headers/footers,
  TOC, cover pages, validation
- Use the `word` skill (`officecli load_skill word`) for reports and general documents

### No git repo yet
The `documentation-agent/` folder should be initialized as a git repo (or added to the
parent repo) after file creation.

### Existing `.claude/` files at repo root
These remain untouched. The new `documentation-agent/.claude/` folder is scoped to the
documentation agent and does not conflict.
