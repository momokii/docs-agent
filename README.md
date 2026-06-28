# Documentation Agent for AIONUI

A ready-to-use documentation agent that produces professional **Microsoft Word (`.docx`)**
deliverables — Product Overviews, Technical Documentation, and User Guides — using
Claude Code inside an [AIONUI](https://github.com/aionui) workspace.

You bring the product knowledge. The agent asks the right questions, follows structured
playbooks, and generates polished `.docx` files with cover pages, table of contents,
consistent heading styles, and headers/footers.

---

## Table of Contents

- [What This Is](#what-this-is)
- [Repository Layout](#repository-layout)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [How to Use](#how-to-use)
- [The Three Playbooks](#the-three-playbooks)
- [The `.docx` Template](#the-docx-template)
- [Using Reference Documents](#using-reference-documents)
- [Customization](#customization)
- [AIONUI Compatibility](#aionui-compatibility)
- [Design Documentation](#design-documentation)

---

## What This Is

This repository contains a **documentation agent** — a set of Markdown configuration
files that instruct Claude Code (running inside AIONUI) to act as a senior technical
writer and produce three types of professional document:

| Document Type | Audience | Purpose |
|--------------|----------|---------|
| **Product Overview** | Sales, marketing, presales, partners | Business-oriented summary for people who talk about the product |
| **Technical Documentation** | Developers, DevOps, architects | Technical orientation for engineers new to the project |
| **User Guide** | End users | Task-oriented how-to reference for people using the application |

The agent does not write code. It gathers requirements through structured intake
checklists, follows document-type-specific playbooks, and generates `.docx` files via
`officecli`.

---

## Repository Layout

```
claude-md-docs/
├── documentation-agent/              ← THE AGENT SETUP (upload this to your workspace)
│   ├── CLAUDE.md                     ← Orchestrator (auto-loaded by Claude Code)
│   └── .claude/
│       ├── docx-template.md          ← Shared .docx template (officecli commands)
│       └── playbooks/
│           ├── product-overview.md   ← Playbook for product overview docs
│           ├── technical-documentation.md  ← Playbook for technical docs
│           └── user-guide.md         ← Playbook for user guides
│
├── aionui-base-claude-data/          ← Reference: AIONUI default .claude/ structure
│   └── skills/                       ← Built-in skills (cron, officecli, skill-creator)
│
├── .claude/                          ← Coding-agent setup (separate concern)
│   ├── AGENT_RULES.md, CODING_STANDARDS.md, etc.
│   └── ...
│
├── docs/superpowers/                 ← Design spec & implementation plan
│   ├── specs/2026-06-28-documentation-agent-design.md
│   └── plans/2026-06-28-documentation-agent.md
│
└── README.md                         ← This file
```

**What you need:** only the `documentation-agent/` folder. Everything else is reference
material or a separate agent setup.

---

## Prerequisites

| Requirement | Why | How to install |
|------------|-----|----------------|
| **AIONUI** (with Claude Code backend) | The agent runs inside AIONUI's Cowork environment | [AIONUI](https://github.com/aionui) |
| **officecli** | Generates the `.docx` files | `curl -fsSL https://d.officecli.ai/install.sh \| bash` |

Verify officecli is installed:

```bash
officecli --version
```

> **Note:** AIONUI ships with an `officecli` built-in skill pre-installed in
> `.claude/skills/officecli/`. This skill teaches the agent how to use officecli.
> You still need the `officecli` binary itself installed on your system.

---

## Installation

### Option 1: New AIONUI workspace (recommended)

1. **Create a new AIONUI workspace** (or use an existing one)
2. **Copy the `documentation-agent/` folder** into the workspace root:

```
your-workspace/
├── CLAUDE.md                      ← from documentation-agent/CLAUDE.md
├── .claude/
│   ├── docx-template.md           ← from documentation-agent/.claude/docx-template.md
│   ├── playbooks/                 ← from documentation-agent/.claude/playbooks/
│   │   ├── product-overview.md
│   │   ├── technical-documentation.md
│   │   └── user-guide.md
│   └── skills/                    ← AIONUI built-in skills (already present)
│       ├── cron/
│       ├── officecli/
│       └── skill-creator/
```

3. **Open the workspace in AIONUI** using the Claude Code backend
4. Start a session — `CLAUDE.md` will auto-load

### Option 2: Add to an existing AIONUI workspace

If your workspace already has a `CLAUDE.md` or `.claude/` folder with other content:

1. **Copy the playbooks** into your existing `.claude/playbooks/` folder:

```bash
cp -r documentation-agent/.claude/playbooks/ your-workspace/.claude/playbooks/
cp documentation-agent/.claude/docx-template.md your-workspace/.claude/
```

2. **Merge the orchestrator** — add the content of `documentation-agent/CLAUDE.md` to
   your existing `CLAUDE.md`, or replace it if you want a documentation-only workspace

---

## How to Use

### Starting a session

1. Open your AIONUI workspace (with the documentation agent installed)
2. Tell the agent what document you need:

```
I need a Product Overview for MyApp
```

```
Create Technical Documentation for our payment processing service
```

```
I need a User Guide for the customer portal
```

### What happens next

The agent follows this workflow automatically:

1. **Identifies the document type** from your request (Product Overview / Technical
   Documentation / User Guide)
2. **Opens the matching playbook** from `.claude/playbooks/`
3. **Runs the intake checklist** — asks you for any missing information:
   - Language for the document
   - Product name
   - Document-specific inputs (features, tech stack, user roles, etc.)
4. **Writes the content** following the playbook's outline, depth, and tone rules
5. **Generates the `.docx`** using the shared template (cover page, TOC, styled
   headings, headers/footers)
6. **Validates** the file with `officecli validate`
7. **Delivers** the `.docx` file

### Example session

```
You: I need a Product Overview for TaskFlow — our project management app

Agent: I'll create a Product Overview for TaskFlow. Before I start, I need
       a few details:

       1. What language should this document be in? (default: English)
       2. One-line value proposition — what does TaskFlow do in one sentence?
       3. What core problem does it solve?
       4. Key features (3-7 items)?
       5. Target market/segments?
       6. What makes it different from alternatives?
       7. Pricing/packaging info (if applicable)?

You: English. TaskFlow helps remote teams manage projects without meetings.
     Problem: remote teams waste 3+ hours/day in status meetings.
     Features: async standups, visual timelines, automated progress reports,
     team workload view. Target: remote-first companies 20-200 people.
     Differentiator: built for async-first, unlike Monday/Asana which assume
     real-time. Pricing: Free tier, Pro $12/user/month, Enterprise custom.

Agent: [generates TaskFlow-Product-Overview.docx with cover page, TOC,
       8 sections, professional styling]
```

---

## The Three Playbooks

### Product Overview

**File:** `.claude/playbooks/product-overview.md`

Produces a concise, benefit-oriented document for internal business teams.

- **Sections:** Executive Summary, The Problem, The Solution, Key Features & Benefits,
  Target Market, Competitive Differentiation, Pricing & Packaging, Next Steps
- **Depth:** 1-3 paragraphs per section. ~10 minute read
- **Tone:** Professional, jargon-free, benefit-oriented

### Technical Documentation

**File:** `.claude/playbooks/technical-documentation.md`

Produces a moderate-depth technical orientation for engineering teams.

- **Sections:** Overview, Tech Stack, Architecture Overview, Key Components,
  Integrations, Environments, Development Workflow, Known Limitations
- **Depth:** Component-level. Covers "what exists and how it connects" without going
  into schemas or code. Explicitly designed to deepen over time
- **Tone:** Clear, precise, factual

### User Guide

**File:** `.claude/playbooks/user-guide.md`

Produces a task-oriented how-to reference for end users.

- **Sections:** Introduction, Getting Started, Task Sections (one per major task),
  Troubleshooting, Glossary
- **Depth:** Happy-path flows first. Each task: description → numbered steps →
  expected result → screenshot placeholder
- **Tone:** Friendly, instructional, second person ("you")

---

## The `.docx` Template

**File:** `.claude/docx-template.md`

All generated documents use a consistent professional template:

| Element | Details |
|---------|---------|
| Cover page | Product name, document title, document type, date |
| Table of Contents | Auto-generated from heading styles |
| Page setup | A4, 2.54cm margins |
| Heading styles | Heading1 (24pt), Heading2 (18pt), Heading3 (14pt) |
| Default font | Calibri 11pt body |
| Color scheme | Dark blue (#1F3864) headings |
| Header | Document title (right-aligned, 9pt grey) |
| Footer | Page number (centered) |

The template is implemented as a sequence of `officecli` commands. The agent reads
the template file and executes the commands to build the `.docx` before populating
it with content.

---

## Using Reference Documents

If you have an existing document whose style you want to match, provide it when
starting the session:

```
I need a Product Overview for MyApp.
Here's a reference document to match the style: [attach example.docx]
```

The agent will:
1. Analyze the reference document's structure and styling using `officecli view` and
   `officecli get`
2. Match its section structure, tone, and formatting conventions
3. Use the reference's patterns instead of the default template

---

## Customization

### Modify the template styling

Edit `.claude/docx-template.md` to change:
- Colors (search for `1F3864` and replace with your brand color)
- Fonts (search for `Calibri` and replace)
- Page margins (search for `2.54cm`)
- Cover page layout (Steps 5-6)

### Add a new playbook

1. Create a new file in `.claude/playbooks/` (e.g., `api-reference.md`)
2. Follow the 9-section structure used by the existing playbooks:
   - Purpose & When to Use
   - Target Audience
   - Intake Checklist
   - Reference vs. From-Scratch
   - Recommended Document Outline
   - Depth & Progressive Detail
   - Tone & Style Rules
   - Quality Checklist
   - Output & Handoff
3. Add the new document type to the routing table in `CLAUDE.md` (Session Protocol,
   step 1)

### Change document language

The agent asks which language to use at the start of each session. To set a default,
edit the `## Language` section in `CLAUDE.md` and replace "Default to **English**"
with your preferred language.

---

## AIONUI Compatibility

### Built-in skills

AIONUI workspaces come with built-in skills pre-installed in `.claude/skills/`:

| Skill | Purpose | Used by this agent? |
|-------|---------|-------------------|
| `officecli` | Create and modify Office documents | **Yes** — core `.docx` generation |
| `cron` | Schedule recurring tasks | No |
| `skill-creator` | Create new skills | No (but can be used to extend the agent) |

The documentation agent does not add any new skills. It uses the built-in `officecli`
skill for document generation and adds its own playbooks and template in
`.claude/playbooks/` and `.claude/docx-template.md`.

### Coexistence with other agents

The `documentation-agent/` folder is self-contained. If your workspace also has a
coding agent (with files like `AGENT_RULES.md`, `CODING_STANDARDS.md`, etc.), the two
agents can coexist:

- The documentation agent's playbooks live in `.claude/playbooks/`
- The coding agent's templates live in `.claude/templates/`
- Both can share `.claude/settings.json` for permissions

### Backend: Claude Code (Backend A)

This setup is designed for the **Claude Code backend** in AIONUI. In this mode:
- `CLAUDE.md` at the workspace root is auto-loaded at session start
- `.claude/` folder contents (playbooks, template) are read on demand
- The agent identifies the correct playbook based on your request

---

## Design Documentation

For the design decisions, rationale, and implementation details behind this setup:

| Document | Location |
|----------|----------|
| Design spec | `docs/superpowers/specs/2026-06-28-documentation-agent-design.md` |
| Implementation plan | `docs/superpowers/plans/2026-06-28-documentation-agent.md` |

These documents cover the brainstorming, approach selection, and task-by-task
implementation that produced this agent.
