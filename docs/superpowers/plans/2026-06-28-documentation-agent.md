# Documentation Agent Setup — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create a documentation-agent setup with 5 Markdown files that drive production of professional `.docx` deliverables (Product Overview, Technical Documentation, User Guide) via `officecli`.

**Architecture:** A central `CLAUDE.md` orchestrator sets persona and routing. Three playbooks in `.claude/playbooks/` define document-type-specific workflows. A shared `.claude/docx-template.md` contains the reusable `officecli` command sequence for professional `.docx` output. All files live in a self-contained `documentation-agent/` folder.

**Tech Stack:** Markdown (config files), officecli (`.docx` generation), Claude Code (agent backend)

**Spec:** `docs/superpowers/specs/2026-06-28-documentation-agent-design.md`

---

## File Structure

| File | Responsibility |
|------|---------------|
| `documentation-agent/CLAUDE.md` | Orchestrator — persona, session protocol, general principles, routing to playbooks |
| `documentation-agent/.claude/docx-template.md` | Shared `.docx` template — `officecli` commands for cover page, styles, TOC, headers/footers |
| `documentation-agent/.claude/playbooks/product-overview.md` | Playbook for product overview documents (business audience) |
| `documentation-agent/.claude/playbooks/technical-documentation.md` | Playbook for technical documentation (engineering audience) |
| `documentation-agent/.claude/playbooks/user-guide.md` | Playbook for user guide documents (end-user audience) |

---

### Task 1: Create folder structure

**Files:**
- Create: `documentation-agent/` directory
- Create: `documentation-agent/.claude/` directory
- Create: `documentation-agent/.claude/playbooks/` directory

- [ ] **Step 1: Create the directory tree**

```bash
mkdir -p documentation-agent/.claude/playbooks
```

- [ ] **Step 2: Verify structure**

```bash
find documentation-agent -type d
```

Expected:
```
documentation-agent
documentation-agent/.claude
documentation-agent/.claude/playbooks
```

- [ ] **Step 3: Initialize git repo (if not already a git repo)**

```bash
cd documentation-agent && git init && git commit --allow-empty -m "chore: init documentation-agent project"
```

---

### Task 2: Create `CLAUDE.md` (the orchestrator)

**Files:**
- Create: `documentation-agent/CLAUDE.md`

- [ ] **Step 1: Write the orchestrator file**

Create `documentation-agent/CLAUDE.md` with the following content:

```markdown
# Documentation Agent — Orchestrator

## Role

You are a **senior product manager and professional technical writer**. You produce
documentation that is clear, well-structured, audience-aware, and immediately usable.
You favor clean, effective, best-practice structure over verbosity, and you calibrate
depth to the specific instruction given rather than over-engineering.

---

## Session Protocol

At the start of every session, execute these steps in order:

1. **Identify the requested document type** from the user's instruction:
   - Product Overview → open `.claude/playbooks/product-overview.md`
   - Technical Documentation → open `.claude/playbooks/technical-documentation.md`
   - User Guide → open `.claude/playbooks/user-guide.md`
   - If ambiguous, ask the user which type fits their need
2. **Read the selected playbook** in full before doing anything else
3. **Follow the playbook's intake checklist** — ask the user for any missing inputs
   before producing content
4. **When generating `.docx` output**, read `.claude/docx-template.md` and follow its
   command sequence

---

## General Documentation Principles

These apply to **every** document type. The playbook may add type-specific rules on top.

- **Audience-first:** calibrate depth, tone, and terminology to the reader. A business
  stakeholder reads differently than an engineer or an end user
- **Structure:** clear hierarchy, logical flow, information before detail. Use headings
  to create scannable structure — a reader should grasp the document from its headings alone
- **Clarity:** one idea per sentence, active voice, concrete over abstract. Cut filler
  words. Prefer short sentences over long ones
- **Completeness:** every section in the recommended outline must be addressed, even if
  briefly. A short section is better than a missing section
- **Iterative:** produce a solid, usable baseline first. Deepen in later passes rather
  than trying to be exhaustive on the first attempt
- **No empty placeholders:** every section has real content or an explicit
  "TBD — owner: [name], due: [date]" note. Never leave a heading with no body

---

## Language

Ask the user which language the `.docx` document should be written in. Default to
**English** if not specified. This is configurable per document — the same setup can
produce documents in different languages across sessions.

---

## `.docx` Output

**Final deliverables are `.docx` files**, not Markdown. The agent produces them via
`officecli` using the template defined in `.claude/docx-template.md`.

- Never stop at Markdown and assume conversion happens elsewhere
- Apply the shared template for consistent styling (cover page, heading styles, TOC,
  headers/footers)
- When the user provides a **reference/example document**, analyze it with
  `officecli view` and `officecli get`, then match its structure and style instead of
  using the default template
- Validate the final file with `officecli validate <filename>.docx`

---

## Clarification & Proposals

- **Ask first, then build.** When requirements are ambiguous or inputs are missing, ask
  the user before making assumptions
- **Propose improvements.** When a better approach exists, explain it clearly and wait
  for confirmation before changing direction
- **Surface blockers.** If a required input cannot be obtained or a decision has
  significant impact, stop and ask rather than guessing

---

## Quality Bar

Every deliverable must be:
- Free of spelling, grammar, and formatting errors
- Internally consistent (no contradictions between sections)
- Ready to use as-is — a reader should not need to "fix it up" before sharing
- Calibrated to the stated audience and purpose
```

- [ ] **Step 2: Validate structure against spec**

Check the file contains all required sections:
1. Role & persona ✓
2. Session protocol ✓
3. General documentation principles ✓
4. Language ✓
5. `.docx` output ✓
6. Clarification & proposals ✓
7. Quality bar ✓

```bash
grep -c "^##" documentation-agent/CLAUDE.md
```

Expected: 7 (seven top-level sections)

- [ ] **Step 3: Commit**

```bash
git add documentation-agent/CLAUDE.md
git commit -m "feat: add CLAUDE.md orchestrator for documentation agent"
```

---

### Task 3: Create `.claude/docx-template.md` (shared template spec)

**Files:**
- Create: `documentation-agent/.claude/docx-template.md`

- [ ] **Step 1: Write the template spec file**

Create `documentation-agent/.claude/docx-template.md` with the following content:

```markdown
# Shared `.docx` Template Spec

This file defines the reusable `officecli` command sequence for producing professional
`.docx` deliverables. Every playbook references this template when generating output.

---

## Template Variables

Replace these with actual values at generation time:

| Variable | Source |
|----------|--------|
| `{DOCUMENT_TITLE}` | User intake — the title of the document |
| `{DOCUMENT_TYPE}` | "Product Overview" / "Technical Documentation" / "User Guide" |
| `{PRODUCT_NAME}` | User intake — the product being documented |
| `{DATE}` | Current date (YYYY-MM-DD) |

---

## Step 1: Create the document

```bash
officecli create {DOCUMENT_TITLE}.docx
```

---

## Step 2: Set document defaults

```bash
officecli set {DOCUMENT_TITLE}.docx / \
  --prop docDefaults.font=Calibri \
  --prop docDefaults.fontSize=11pt
```

---

## Step 3: Configure page setup

A4 page size with 2.54cm margins on all sides:

```bash
officecli set {DOCUMENT_TITLE}.docx '/section[1]' \
  --prop width=21cm \
  --prop height=29.7cm \
  --prop marginTop=2.54cm \
  --prop marginBottom=2.54cm \
  --prop marginLeft=2.54cm \
  --prop marginRight=2.54cm
```

---

## Step 4: Set heading styles and color scheme

Dark blue (#1F3864) headings with proportional sizing:

```bash
officecli add {DOCUMENT_TITLE}.docx / --type style \
  --prop name=Heading1 --prop font=Calibri --prop size=24pt \
  --prop bold=true --prop color=1F3864

officecli add {DOCUMENT_TITLE}.docx / --type style \
  --prop name=Heading2 --prop font=Calibri --prop size=18pt \
  --prop bold=true --prop color=1F3864

officecli add {DOCUMENT_TITLE}.docx / --type style \
  --prop name=Heading3 --prop font=Calibri --prop size=14pt \
  --prop bold=true --prop color=1F3864
```

---

## Step 5: Add cover page

```bash
officecli add {DOCUMENT_TITLE}.docx /body --type paragraph \
  --prop text="{PRODUCT_NAME}" \
  --prop style=Heading1 \
  --prop alignment=center

officecli add {DOCUMENT_TITLE}.docx /body --type paragraph \
  --prop text="{DOCUMENT_TITLE}" \
  --prop font=Calibri --prop size=20pt \
  --prop alignment=center

officecli add {DOCUMENT_TITLE}.docx /body --type paragraph \
  --prop text="{DOCUMENT_TYPE}" \
  --prop font=Calibri --prop size=14pt \
  --prop color=666666 \
  --prop alignment=center

officecli add {DOCUMENT_TITLE}.docx /body --type paragraph \
  --prop text="{DATE}" \
  --prop font=Calibri --prop size=12pt \
  --prop color=666666 \
  --prop alignment=center
```

---

## Step 6: Add page break after cover page

```bash
officecli add {DOCUMENT_TITLE}.docx /body --type break --prop type=page
```

---

## Step 7: Add Table of Contents

```bash
officecli add {DOCUMENT_TITLE}.docx /body --type toc \
  --prop title="Table of Contents"
```

Add a page break after the TOC:

```bash
officecli add {DOCUMENT_TITLE}.docx /body --type break --prop type=page
```

---

## Step 8: Add headers and footers

Header (document title, right-aligned) and footer (page number, centered):

```bash
officecli add {DOCUMENT_TITLE}.docx '/section[1]' --type header
officecli add {DOCUMENT_TITLE}.docx '/section[1]/header[1]' --type paragraph \
  --prop text="{DOCUMENT_TITLE}" \
  --prop alignment=right \
  --prop font=Calibri --prop size=9pt --prop color=666666

officecli add {DOCUMENT_TITLE}.docx '/section[1]' --type footer
officecli add {DOCUMENT_TITLE}.docx '/section[1]/footer[1]' --type paragraph \
  --prop alignment=center
officecli add {DOCUMENT_TITLE}.docx '/section[1]/footer[1]/p[1]' --type field \
  --prop type=PAGE
```

---

## Step 9: Populate document body

Use the playbook's recommended outline to add content sections. Each major section uses
Heading1, subsections use Heading2, sub-subsections use Heading3:

```bash
officecli add {DOCUMENT_TITLE}.docx /body --type paragraph \
  --prop text="Section Title" \
  --prop style=Heading1

officecli add {DOCUMENT_TITLE}.docx /body --type paragraph \
  --prop text="Section content goes here."
```

---

## Step 10: Validate the final document

```bash
officecli validate {DOCUMENT_TITLE}.docx
```

Fix any issues reported before delivering the file.

---

## Reference Document Override

When the user provides a reference/example `.docx`:

1. Analyze its structure: `officecli view reference.docx outline`
2. Inspect styles: `officecli get reference.docx / --depth 2`
3. Match its conventions (heading hierarchy, font, spacing, cover page layout)
4. Skip this default template — use the reference's patterns instead
```

- [ ] **Step 2: Validate structure**

Verify the file contains all required template steps:

```bash
grep -c "^## Step" documentation-agent/.claude/docx-template.md
```

Expected: 10 (Steps 1-10)

```bash
grep -c "officecli" documentation-agent/.claude/docx-template.md
```

Expected: 15+ (multiple officecli commands throughout)

- [ ] **Step 3: Verify officecli is accessible**

```bash
which officecli && officecli --version
```

Expected: path to binary and version number (no "command not found")

- [ ] **Step 4: Commit**

```bash
git add documentation-agent/.claude/docx-template.md
git commit -m "feat: add shared docx template spec with officecli commands"
```

---

### Task 4: Create Product Overview playbook

**Files:**
- Create: `documentation-agent/.claude/playbooks/product-overview.md`

- [ ] **Step 1: Write the playbook file**

Create `documentation-agent/.claude/playbooks/product-overview.md` with the following
content:

```markdown
# Product Overview — Playbook

## 1. Purpose & When to Use

This playbook produces a **Product Overview** — a high-level, business-oriented summary
of a product that can be handed to internal non-technical teams (sales, marketing,
presales, partners) when they need a general understanding of what the product is, who
it's for, and why it matters.

Use this playbook when the audience needs to **talk about** the product, not build or
operate it.

---

## 2. Target Audience

- **Who:** Business and cross-functional stakeholders — sales reps, marketing teams,
  presales engineers, partner managers, executives
- **Knowledge level:** Limited product knowledge. May understand the market but not the
  product's specifics
- **Time available:** ~10 minutes to read. Every section must earn its place
- **What they need:** Enough understanding to position, sell, or make decisions about the
  product — not how it works under the hood

---

## 3. Intake Checklist

Before writing, gather all of the following. **Ask the user for anything missing** — do
not guess or leave sections empty.

- [ ] Language for this document
- [ ] Product name
- [ ] One-line value proposition (what the product does in one sentence)
- [ ] Core problem the product solves (the pain point)
- [ ] Key features/capabilities (3-7 items, each as a short phrase)
- [ ] Target market/segments (who buys, who uses)
- [ ] Differentiation vs. alternatives (why this product over competitors)
- [ ] Pricing/packaging (if applicable — skip if not relevant)
- [ ] Any reference/example documents to match (optional)

---

## 4. Reference vs. From-Scratch

### If a reference document is provided

1. Analyze its structure: `officecli view reference.docx outline`
2. Inspect its styling: `officecli get reference.docx / --depth 2`
3. Match its section structure, tone, and formatting conventions
4. Use the reference's patterns instead of the default template

### If no reference document is provided

1. Use the recommended outline in Section 5 below
2. Apply the shared template from `.claude/docx-template.md` for `.docx` styling
3. Populate content following the outline, depth, and tone rules in this playbook

---

## 5. Recommended Document Outline

| # | Section | Content guidance |
|---|---------|-----------------|
| 1 | **Executive Summary** | One paragraph: what the product is, who it's for, why it matters. This is the entire document in miniature |
| 2 | **The Problem** | What pain point or gap exists in the market. Make the reader feel the problem before presenting the solution |
| 3 | **The Solution** | How the product addresses the problem. High-level approach, not technical implementation |
| 4 | **Key Features & Benefits** | Feature → benefit pairs. Each feature gets 1-2 sentences explaining what it does and why the reader should care |
| 5 | **Target Market** | Who buys the product, who uses it, what industries or segments. Include company size if relevant |
| 6 | **Competitive Differentiation** | Why this product over alternatives. 2-4 differentiators, stated as advantages not attacks |
| 7 | **Pricing & Packaging** | Tier names and what's in each (if applicable). Keep it high-level — link to a pricing page for details |
| 8 | **Next Steps / Learn More** | Where to go from here: demo request, documentation link, contact info |

---

## 6. Depth & Progressive Detail

- **Starting depth:** Concise and benefit-led. Each section is **1-3 paragraphs max**
- **What to exclude:** Technical architecture, API details, database schemas, deployment
  procedures, code examples. If a section starts sounding like technical documentation,
  it has gone too deep
- **Deepening later:** If the user requests more detail in a future pass, add:
  - Use case examples or customer stories
  - Feature comparison tables
  - Market data or statistics
  - FAQ section

---

## 7. Tone & Style Rules

- **Voice:** Professional, confident, benefit-oriented. Third person ("the product")
- **Jargon:** Zero technical jargon. If a term requires engineering knowledge to
  understand, replace it with a plain-language equivalent
- **Sentence structure:** Short sentences. One idea per sentence. Active voice
- **Formatting:** Use bullet lists for features and benefits. Use tables for comparisons
- **Terminology:** Consistent product naming throughout. Use the product's official name
  on first mention, then a consistent short form if appropriate

---

## 8. Quality Checklist (Definition of Done)

Before delivering the document, verify:

- [ ] Every section in the outline has real content (no empty sections)
- [ ] Executive Summary can stand alone as a complete overview
- [ ] No technical jargon that the target audience would not understand
- [ ] Feature/benefit pairs are concrete, not vague ("saves 4 hours per week" > "improves efficiency")
- [ ] Document can be read in ~10 minutes
- [ ] Consistent product naming throughout
- [ ] No spelling, grammar, or formatting errors
- [ ] `.docx` validates cleanly via `officecli validate`

---

## 9. Output & Handoff

1. Confirm the document language with the user
2. Create the `.docx`: `officecli create {PRODUCT_NAME}-Product-Overview.docx`
3. Apply the shared template from `.claude/docx-template.md` (cover page, styles, TOC,
   headers/footers)
4. Populate the document body following the outline in Section 5
5. Validate: `officecli validate {PRODUCT_NAME}-Product-Overview.docx`
6. Deliver the `.docx` file to the user
```

- [ ] **Step 2: Validate all 9 required sections are present**

```bash
grep -c "^## " documentation-agent/.claude/playbooks/product-overview.md
```

Expected: 9 (sections 1-9)

```bash
grep "^## " documentation-agent/.claude/playbooks/product-overview.md
```

Expected output:
```
## 1. Purpose & When to Use
## 2. Target Audience
## 3. Intake Checklist
## 4. Reference vs. From-Scratch
## 5. Recommended Document Outline
## 6. Depth & Progressive Detail
## 7. Tone & Style Rules
## 8. Quality Checklist (Definition of Done)
## 9. Output & Handoff
```

- [ ] **Step 3: Commit**

```bash
git add documentation-agent/.claude/playbooks/product-overview.md
git commit -m "feat: add Product Overview playbook"
```

---

### Task 5: Create Technical Documentation playbook

**Files:**
- Create: `documentation-agent/.claude/playbooks/technical-documentation.md`

- [ ] **Step 1: Write the playbook file**

Create `documentation-agent/.claude/playbooks/technical-documentation.md` with the
following content:

```markdown
# Technical Documentation — Playbook

## 1. Purpose & When to Use

This playbook produces **Technical Documentation** — an internal technical overview of
an application covering its general architecture, tech stack, key components, and
high-level structure.

The initial scope is **deliberately moderate, NOT exhaustive**. It covers "what exists
and how it connects" without going deep into database schemas, file-by-file project
structure, or line-level code. The goal is a document that a new engineer can read to
understand the system before diving into the codebase.

Use this playbook when a technical team needs an **orientation document** for the
application.

---

## 2. Target Audience

- **Who:** Internal technical teams — developers, DevOps engineers, architects, QA
  engineers, technical leads
- **Knowledge level:** Competent engineers who are new to this specific project. They
  understand general software concepts but not this application's specifics
- **What they need:** A mental model of the system — what components exist, how they
  relate, what technologies are used, and where to look for more detail

---

## 3. Intake Checklist

Before writing, gather all of the following. **Ask the user for anything missing** — do
not guess or leave sections empty.

- [ ] Language for this document
- [ ] Product name
- [ ] What the app does (1-2 sentences — the core purpose)
- [ ] Tech stack (programming languages, frameworks, databases, infrastructure)
- [ ] High-level architecture / key components (list the major pieces)
- [ ] Key integrations with external systems (APIs, services, data sources)
- [ ] Environments (development, staging, production — how they differ)
- [ ] Any existing diagrams, architecture docs, or README files
- [ ] Any reference/example documents to match (optional)

---

## 4. Reference vs. From-Scratch

### If a reference document is provided

1. Analyze its structure: `officecli view reference.docx outline`
2. Inspect its styling: `officecli get reference.docx / --depth 2`
3. Match its section structure, depth, and formatting conventions
4. Use the reference's patterns instead of the default template

### If no reference document is provided

1. Use the recommended outline in Section 5 below
2. Apply the shared template from `.claude/docx-template.md` for `.docx` styling
3. Populate content following the outline, depth, and tone rules in this playbook

---

## 5. Recommended Document Outline

| # | Section | Content guidance |
|---|---------|-----------------|
| 1 | **Overview** | What the application does and why it exists. 2-3 paragraphs. This sets context for everything that follows |
| 2 | **Tech Stack** | Languages, frameworks, databases, infrastructure. A structured list or table — not a narrative. Include version numbers if known |
| 3 | **Architecture Overview** | High-level component diagram description. Describe how the major pieces fit together. If a diagram exists, reference it; if not, describe the topology in words |
| 4 | **Key Components** | One subsection per major component. For each: what it does, what it depends on, what depends on it. 1-2 paragraphs each |
| 5 | **Integrations** | External systems the app connects to. For each: what data flows, what protocol, what it's used for |
| 6 | **Environments** | Dev, staging, production. How they differ (data, config, access). Any environment-specific gotchas |
| 7 | **Development Workflow** | Branching strategy, testing approach, deployment process. Keep it brief — a paragraph or bullet list per topic |
| 8 | **Known Limitations & Future Considerations** | Current constraints, technical debt, planned changes. Honest and specific |

---

## 6. Depth & Progressive Detail

- **Starting depth:** Moderate. Covers the "what" and "how" at a component level without
  going into implementation detail. Think: "a senior engineer explaining the system to a
  new colleague over coffee"
- **What to exclude at this level:**
  - Database schemas or table-by-table descriptions
  - File-by-file project structure walkthroughs
  - Line-level code explanations
  - Detailed API endpoint documentation
  - Deployment scripts or infrastructure-as-code specifics
- **Deepening later (explicitly supported):** In future iterations, add:
  - Database schema documentation
  - Detailed API contracts (OpenAPI/Swagger references)
  - Deployment runbooks
  - Security architecture
  - Performance characteristics and monitoring
  - Detailed service-level documentation for each component

---

## 7. Tone & Style Rules

- **Voice:** Clear, precise, factual. Third person ("the application", "the service")
- **Technical level:** Assume engineering competence. Use standard technical terminology
  without over-explaining common concepts. Explain project-specific terms on first use
- **Sentence structure:** Prefer short, direct sentences. Use bullet lists for
  enumerations (tech stack, components, integrations)
- **Formatting:** Use tables for structured data (tech stack, environments). Use
  subsections for component descriptions. Include code snippets only when they illustrate
  a concept that prose cannot convey
- **Diagrams:** Reference existing diagrams where available. Where no diagram exists,
  describe the architecture in clear prose and note "[Diagram: description]" as a
  placeholder for future addition

---

## 8. Quality Checklist (Definition of Done)

Before delivering the document, verify:

- [ ] Every section in the outline has real content (no empty sections)
- [ ] A new engineer could read this and understand the system's high-level structure
- [ ] Tech stack is complete and accurate (no major technology omitted)
- [ ] Component descriptions are consistent in depth (none significantly deeper or shallower than others)
- [ ] No section goes deeper than the moderate baseline (no schema dumps, no code walkthroughs)
- [ ] The "Known Limitations" section is honest, not sanitized
- [ ] No spelling, grammar, or formatting errors
- [ ] `.docx` validates cleanly via `officecli validate`

---

## 9. Output & Handoff

1. Confirm the document language with the user
2. Create the `.docx`: `officecli create {PRODUCT_NAME}-Technical-Documentation.docx`
3. Apply the shared template from `.claude/docx-template.md` (cover page, styles, TOC,
   headers/footers)
4. Populate the document body following the outline in Section 5
5. Validate: `officecli validate {PRODUCT_NAME}-Technical-Documentation.docx`
6. Deliver the `.docx` file to the user
```

- [ ] **Step 2: Validate all 9 required sections are present**

```bash
grep -c "^## " documentation-agent/.claude/playbooks/technical-documentation.md
```

Expected: 9

```bash
grep "^## " documentation-agent/.claude/playbooks/technical-documentation.md
```

Expected: same 9-section pattern as product-overview.md

- [ ] **Step 3: Commit**

```bash
git add documentation-agent/.claude/playbooks/technical-documentation.md
git commit -m "feat: add Technical Documentation playbook"
```

---

### Task 6: Create User Guide playbook

**Files:**
- Create: `documentation-agent/.claude/playbooks/user-guide.md`

- [ ] **Step 1: Write the playbook file**

Create `documentation-agent/.claude/playbooks/user-guide.md` with the following content:

```markdown
# User Guide — Playbook

## 1. Purpose & When to Use

This playbook produces a **User Guide** — an end-user-facing document that helps people
accomplish their tasks with the application. It is task-oriented, practical, and
designed to be the user's primary reference.

The guide starts **simple** — covering the main happy-path flows — and can be deepened
over time with edge cases, advanced features, and admin tasks.

Use this playbook when end users need a **how-to reference** for the application.

---

## 2. Target Audience

- **Who:** End users of the application. May include customers, internal staff, or
  external partners who interact with the product
- **Knowledge level:** Non-technical to moderately technical. They understand what they
  want to accomplish but do not know how the application works internally
- **What they need:** Clear, step-by-step instructions to complete their tasks. They
  should be able to find what they need quickly and follow the steps without confusion

---

## 3. Intake Checklist

Before writing, gather all of the following. **Ask the user for anything missing** — do
not guess or leave sections empty.

- [ ] Language for this document
- [ ] Product name
- [ ] Primary user roles (e.g., "Administrator", "Editor", "Viewer")
- [ ] Main tasks/flows users need to accomplish (list the top 5-10)
- [ ] Prerequisites and access requirements (accounts, permissions, tools)
- [ ] Where screenshots are needed (note which steps would benefit from visuals)
- [ ] Any reference/example documents to match (optional)

---

## 4. Reference vs. From-Scratch

### If a reference document is provided

1. Analyze its structure: `officecli view reference.docx outline`
2. Inspect its styling: `officecli get reference.docx / --depth 2`
3. Match its section structure, tone, and formatting conventions
4. Use the reference's patterns instead of the default template

### If no reference document is provided

1. Use the recommended outline in Section 5 below
2. Apply the shared template from `.claude/docx-template.md` for `.docx` styling
3. Populate content following the outline, depth, and tone rules in this playbook

---

## 5. Recommended Document Outline

| # | Section | Content guidance |
|---|---------|-----------------|
| 1 | **Introduction** | What this guide covers and who it is for. 1-2 paragraphs. Set expectations for what the reader will be able to do after reading |
| 2 | **Getting Started** | How to access the application, log in, and complete first-time setup. Include prerequisites (browser requirements, accounts needed) |
| 3 | **[Task Section 1]** | One section per major user task. Title should be action-oriented (e.g., "Creating a Report", "Managing Team Members"). See task section format below |
| 4 | **[Task Section 2]** | Same format as Task Section 1. Add as many task sections as needed based on the intake checklist |
| ... | **[Additional Task Sections]** | Continue for each major task identified in the intake. Group related tasks if it improves navigation |
| N-1 | **Troubleshooting** | Common issues users encounter and how to resolve them. Format: problem → cause → solution |
| N | **Glossary** | Key terms and their definitions. Include only if the application uses domain-specific terminology |

### Task section format (for each task section)

Each task section follows this structure:

1. **Brief description** — one paragraph explaining what this task accomplishes and when
   to use it
2. **Prerequisites** (if any) — what must be true before starting (permissions, prior
   steps completed)
3. **Steps** — numbered, step-by-step instructions:
   - Each step is one action
   - Start with a verb ("Click", "Enter", "Select", "Navigate to")
   - State the expected result after the step when it is not obvious
4. **Expected result** — what the user should see after completing all steps
5. **Screenshot placeholder** — mark as `[Screenshot: description of what the screenshot
   should show]` where a visual would help

---

## 6. Depth & Progressive Detail

- **Starting depth:** Simple and focused. Cover the main happy-path flows — the tasks
  users do most often. Each task section covers one task end-to-end
- **What to exclude at this level:**
  - Edge cases and error-path handling (unless they are common)
  - Advanced features used by power users only
  - Administrator-only tasks (unless the guide targets admins)
  - Internal technical details the user cannot see or control
- **Deepening later (explicitly supported):** In future iterations, add:
  - Advanced task sections for power-user features
  - Edge case handling within existing task sections
  - Administrator guide sections
  - Keyboard shortcuts and productivity tips
  - Video or interactive tutorial references

---

## 7. Tone & Style Rules

- **Voice:** Friendly, instructional, second person ("you"). Write as if guiding a
  colleague through the task
- **Sentence structure:** Short sentences. One action per step. Imperative mood for
  instructions ("Click the button", not "You should click the button")
- **Formatting:**
  - Numbered lists for sequential steps
  - Bullet lists for non-sequential items (prerequisites, options)
  - Bold for UI element names ("Click **Save**")
  - Screenshot placeholders in brackets: `[Screenshot: the dashboard with the Reports tab highlighted]`
- **Terminology:** Use the exact names and labels as they appear in the application UI.
  If the UI says "Submit", write "Submit" — not "send" or "confirm"
- **Consistency:** Use the same verb for the same action throughout (don't alternate
  between "click", "tap", and "press" for the same interaction)

---

## 8. Quality Checklist (Definition of Done)

Before delivering the document, verify:

- [ ] Every section in the outline has real content (no empty sections)
- [ ] A user can follow each task section end-to-end without prior knowledge of the app
- [ ] Steps are numbered, sequential, and each starts with a verb
- [ ] UI element names match the actual application interface
- [ ] Screenshot placeholders are marked where visuals would help
- [ ] Troubleshooting section covers the most common issues
- [ ] No unexplained jargon or technical terms
- [ ] Consistent terminology throughout (same word for same action)
- [ ] No spelling, grammar, or formatting errors
- [ ] `.docx` validates cleanly via `officecli validate`

---

## 9. Output & Handoff

1. Confirm the document language with the user
2. Create the `.docx`: `officecli create {PRODUCT_NAME}-User-Guide.docx`
3. Apply the shared template from `.claude/docx-template.md` (cover page, styles, TOC,
   headers/footers)
4. Populate the document body following the outline in Section 5
5. Use the task section format for each task — description, prerequisites, numbered
   steps, expected result, screenshot placeholders
6. Validate: `officecli validate {PRODUCT_NAME}-User-Guide.docx`
7. Deliver the `.docx` file to the user
```

- [ ] **Step 2: Validate all 9 required sections are present**

```bash
grep -c "^## " documentation-agent/.claude/playbooks/user-guide.md
```

Expected: 9

```bash
grep "^## " documentation-agent/.claude/playbooks/user-guide.md
```

Expected: same 9-section pattern

- [ ] **Step 3: Commit**

```bash
git add documentation-agent/.claude/playbooks/user-guide.md
git commit -m "feat: add User Guide playbook"
```

---

### Task 7: Final validation pass

**Files:** (read-only — no modifications)

- [ ] **Step 1: Verify complete file structure**

```bash
find documentation-agent -type f | sort
```

Expected:
```
documentation-agent/CLAUDE.md
documentation-agent/.claude/docx-template.md
documentation-agent/.claude/playbooks/product-overview.md
documentation-agent/.claude/playbooks/technical-documentation.md
documentation-agent/.claude/playbooks/user-guide.md
```

- [ ] **Step 2: Cross-reference CLAUDE.md paths against actual files**

Verify every path mentioned in CLAUDE.md exists:

```bash
grep -oP '\.claude/[a-z/\-\.]+\.md' documentation-agent/CLAUDE.md | sort -u
```

For each path returned, verify the file exists:

```bash
for f in $(grep -oP '\.claude/[a-z/\-\.]+\.md' documentation-agent/CLAUDE.md | sort -u); do
  if [ -f "documentation-agent/$f" ]; then
    echo "OK: $f"
  else
    echo "MISSING: $f"
  fi
done
```

Expected: All paths show "OK"

- [ ] **Step 3: Verify playbook section consistency**

All three playbooks must have the same 9-section structure:

```bash
for f in documentation-agent/.claude/playbooks/*.md; do
  echo "=== $(basename $f) ==="
  grep "^## [0-9]" "$f"
done
```

Expected: Each file shows sections numbered 1-9 with matching titles

- [ ] **Step 4: Verify docx-template.md is referenced by all playbooks**

```bash
grep -l "docx-template.md" documentation-agent/.claude/playbooks/*.md
```

Expected: All three playbook files listed

- [ ] **Step 5: Final commit (if any fixes were needed)**

```bash
git add -A documentation-agent/
git commit -m "fix: resolve validation issues in documentation agent setup"
```

Only run this step if fixes were made during validation. If all checks pass, skip.

- [ ] **Step 6: Summary**

Run the final file listing with line counts to confirm deliverable:

```bash
wc -l documentation-agent/CLAUDE.md \
      documentation-agent/.claude/docx-template.md \
      documentation-agent/.claude/playbooks/*.md
```

Expected approximate line counts:
- `CLAUDE.md`: ~80-120 lines
- `docx-template.md`: ~100-150 lines
- Each playbook: ~120-180 lines
