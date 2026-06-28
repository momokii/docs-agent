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
- [ ] No spelling, grammar, and formatting errors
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
