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
