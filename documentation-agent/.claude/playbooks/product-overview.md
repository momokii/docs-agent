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
