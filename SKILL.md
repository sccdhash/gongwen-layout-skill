---
name: gongwen-layout
description: Format, reflow, and review Chinese Party/government official documents under GB/T 9704-2012, including official documents, red-head documents, notices, requests, reports, letters, commands/orders, minutes, and attachment pages. Use when drafting a new official document, converting an existing draft into compliant layout, checking page setup/fonts/seals/page numbers, or producing a Word/WPS/DOCX deliverable. Default final output is DOCX unless the user explicitly asks for another format.
---

# Gongwen Layout

## Overview

Use this skill to make content conform to the layout rules in GB/T 9704-2012. Preserve meaning and existing wording whenever possible, and treat missing metadata as missing data to confirm or mark explicitly, not as something to invent. Default deliverable is a `.docx` file unless the user explicitly asks for PDF, Markdown, HTML, or a spec-only response.

## Workflow

1. Classify the task before editing.
- Identify whether the document is a standard official document, a letter, a command/order, a minutes document, or an attachment page.
- Identify the target artifact. Default to DOCX for final delivery. Switch only if the user explicitly asks for Word-in-place edits, PDF, Markdown source, HTML/CSS mockup, or a plain-language layout specification.

2. Build the element inventory.
- Check for issuing authority, title, main recipients, body, document number, signer, confidentiality level, urgency, attachment note, issuing date, seal mode, copy recipients, and imprint items.
- If a required element is missing, keep a visible placeholder or ask a focused follow-up only for the blocking item.

3. Apply the baseline layout.
- Use A4 paper and the standard page geometry from `references/gbt-9704-2012-layout-rules.md`.
- Keep the first page showing body text.
- Keep the left-side binding assumption unless the user explicitly asks for another physical production method.

4. Format by zone.
- Format the header first: issuing authority mark, document number, signer block, red separator line, and optional secrecy/urgency elements.
- Format the body next: title, main recipients, body paragraphs, attachment note, issuing authority signature/date/seal block, notes, and attachments.
- Format the imprint last: copy recipients, printing authority/date, and page numbers.

5. Run a compliance pass.
- Check font family and size, line count, paragraph indents, date formatting, full-width punctuation where required, seal/signature placement, attachment consistency, and page-number behavior.
- Report any deliberate deviations or unresolved missing inputs in a short compliance note.
- Before finishing, ensure the default handoff is a usable DOCX artifact rather than only pasted text, unless the user asked for another output mode.

## Non-Negotiables

- Do not invent document number, issuing date, signer, seal status, confidentiality level, or urgency level.
- Do not silently rewrite policy meaning just to make the text fit. Adjust layout before changing wording.
- Prefer preserving official Chinese punctuation and numbering patterns.
- Keep attachment titles and attachment notes textually consistent.
- When the user asks to format by official-document rules, return a DOCX artifact by default plus a short checklist of what was normalized.

## Reference Routing

- Read `references/gbt-9704-2012-layout-rules.md` whenever exact dimensions, fonts, line counts, page-number behavior, or special-format rules matter.
- Use the "Special Formats" section in the reference for `函`, `命令（令）`, and `纪要`.
- Use the "Quick Compliance Checklist" section in the reference before final delivery.

## Output Guidance

- If the user supplies raw text only, create a DOCX draft by default plus a compact layout note listing unresolved metadata.
- If the user supplies an existing document, preserve content and structure, then normalize layout in place and keep DOCX as the default save format.
- If the user asks for review only, list formatting defects first, ordered by severity and with file/section references when available.
- If the user asks only for pasted text and does not want a file artifact, honor that explicit request.
