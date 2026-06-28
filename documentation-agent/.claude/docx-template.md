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
