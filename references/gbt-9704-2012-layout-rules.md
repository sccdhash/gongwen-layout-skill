# GB/T 9704-2012 Layout Rules

This reference condenses the working rules from `党政机关公文格式.pdf` for repeated agent use. Read this file when exact geometry or element placement matters.

## Baseline Page Setup

- Paper: `A4`, `210 mm x 297 mm`.
- Top margin: `37 mm +/- 1 mm`.
- Left margin / binding edge: `28 mm +/- 1 mm`.
- Text area: `156 mm x 225 mm`.
- Inference from A4 and text-area dimensions: right margin `26 mm`, bottom margin `35 mm`.
- Default font when no other rule overrides it: `3号仿宋体`.
- Default density: `22` lines per page, `28` characters per line, fill the text area where possible.
- Default text color: black.
- Physical production: left-side binding.

## Document Zones

- Header: everything above the red separator line on page 1.
- Body: everything below the red separator line and above the first imprint separator line.
- Imprint: everything between the first and last imprint separator lines on the final page.
- Page numbers sit outside the text area.

## Header Rules

- Copy number: optional, usually `6` Arabic digits in `3号`, top-left first line.
- Confidentiality / duration: optional, usually `3号黑体`, top-left second line; duration digits use Arabic numerals.
- Urgency: optional, usually `3号黑体`, top-left; if multiple header-left items exist, stack them from top to bottom as copy number, confidentiality, urgency.
- Issuing authority mark:
  - Use the full issuing authority name or standardized abbreviation, often with `文件`.
  - Center it horizontally.
  - Place its top edge `35 mm` below the top edge of the text area.
  - Prefer red `小标宋体`.
- Document number:
  - Place it two lines below the issuing authority mark, centered.
  - Use Arabic numerals for year and sequence number.
  - Write the full year in hex brackets like `〔2026〕`.
  - Do not use leading zeros in the sequence number.
  - Do not add `第`.
  - End with `号`.
- Signer block:
  - Use `签发人：` plus the name.
  - Place it on the same vertical level as the document number area, right-aligned with one-character right padding.
  - Use `3号仿宋体` for `签发人`, `3号楷体` for the name.
- Red separator line: place a red full-width line `4 mm` below the document number.

## Body Rules

### Title

- Use `2号小标宋体`.
- Place it two lines below the red separator line.
- Center it.
- If it wraps, keep the meaning complete and shape the lines symmetrically; prefer trapezoid or diamond-like visual balance.

### Main Recipients

- Place them one line below the title.
- Align left at the text area edge.
- If a recipient line wraps, keep wrapped lines flush left.
- End the final recipient with a full-width colon.
- If recipient lines are so long that page 1 cannot show body text, move them into the imprint area and label them as `主送`.

### Body Text

- Page 1 must show body text.
- Use `3号仿宋体`.
- Start each natural paragraph with a two-character indent.
- Wrapped lines within the same paragraph return to the left margin.
- Preferred numbering ladder:
  - Level 1: `一、` with black type.
  - Level 2: `（一）` with kai style.
  - Level 3: `1.` with fangsong style.
  - Level 4: `（1）` with fangsong style.

### Attachment Note

- If attachments exist, place the note one line below the body.
- Write `附件：` after a two-character left indent.
- If there are multiple attachments, number them with Arabic numerals such as `附件：1. XXX`.
- Do not add punctuation after the attachment name.
- If an attachment name wraps, align wrapped lines with the first character of the attachment name.

### Issuing Authority Signature, Date, and Seal

- Date digits:
  - Use Arabic numerals for year, month, and day.
  - Write the full year.
  - Do not zero-pad month or day.

- Sealed single-authority document:
  - Place the date with four-character right padding.
  - Place the issuing authority signature above the date, centered against the date.
  - Use a red seal.
  - Do not leave a blank seal image.
  - Let the seal press down across the issuing authority signature and date, centered slightly low.
  - Keep the top of the seal within one line of the body text or attachment note above it.

- Sealed joint document:
  - Arrange all issuing authority signatures in order.
  - Place corresponding seals neatly, centered, and non-overlapping.
  - Do not let any row of seals exceed the text area width.

- Unsealed document:
  - Place the issuing authority signature one line below the body or attachment note, with two-character right padding.
  - Place the date on the next line.
  - Shift the first character of the date two characters to the right of the first character of the signature.
  - If the date is longer than the signature, keep the date at two-character right padding and increase the signature's right padding accordingly.

- Signer-signature-seal document:
  - Place the signature seal two lines below the body or attachment note, with four-character right padding.
  - Place the signer's title two characters to the left of the signature seal and vertically centered to it.
  - Place the date one line below the signature seal, with four-character right padding.

- Special rescue rule:
  - If the remaining blank space cannot contain the seal or the date block, adjust line spacing or character spacing before changing text content.

### Note and Attachment Pages

- Note: if present, place it on the line below the date, left indented by two characters, inside parentheses.
- Attachment page:
  - Start on a new page and bind it with the main document before the imprint.
  - Place `附件` and any attachment sequence number in `3号黑体` at the top-left first line.
  - Place the attachment title centered on line 3.
  - Keep attachment numbering and titles consistent with the attachment note.
  - Use the same format rules as body text.
  - If an attachment cannot be bound together with the body, place the document number at the top-left first line of the attachment and mark it as an attachment.

## Imprint Rules

- Separator lines:
  - Same width as the text area.
  - First and last lines are thick; recommended height `0.35 mm`.
  - Middle separators are thin; recommended height `0.25 mm`.
  - The last separator line coincides with the lower edge of the final-page text area.

- Copy recipients:
  - Usually `4号仿宋体`.
  - Place above the printing authority/date line, with one-character padding on both left and right.
  - Write `抄送：` plus the recipient list.
  - If the line wraps, align wrapped lines with the first character after the colon.
  - End the final recipient with a period.
  - If main recipients must move to the imprint, change the label from `抄送` to `主送`.

- Printing authority and printing date:
  - Usually `4号仿宋体`.
  - Place above the last separator line.
  - Put the printing authority with one-character left padding.
  - Put the date with one-character right padding.
  - Use Arabic numerals for year, month, and day, with full year and no zero padding.
  - Add `印发` after the date.

## Page Number Rules

- Use `4号` half-width Song-style Arabic numerals.
- Place them below the lower edge of the text area.
- Put a one-character horizontal line on each side of the page number.
- The horizontal lines sit `7 mm` below the lower edge of the text area.
- Odd pages: one-character right padding.
- Even pages: one-character left padding.
- Do not place page numbers on blank pages before the imprint or on the imprint page itself.
- If attachments are bound with the main text, page numbers continue across them.

## Special Formats

### Letter Format (`函`)

- Use the full issuing authority name or standardized abbreviation as the mark.
- Center it horizontally.
- Place its top edge `30 mm` below the top page edge.
- Place a red double line `4 mm` below the issuing authority mark.
- Place another red double line `20 mm` above the lower page edge.
- Optional copy number / confidentiality / urgency items go under the top double line at the left edge.
- The document number goes under the top double line at the right edge, spaced from the line by `7/8` of a `3号` Chinese character height.
- Place the title centered, two lines below the last item above it.
- Do not show a page number on page 1.
- Do not include printing authority, printing date, or imprint separator lines in the imprint; place the imprint content at the bottom of the final page.

### Command / Order Format (`命令` or `令`)

- Build the issuing authority mark from the full issuing authority name plus `命令` or `令`.
- Center it horizontally.
- Place its top edge `20 mm` below the top edge of the text area.
- Prefer red `小标宋体`.
- Place the order number centered two lines below the mark.
- Place the body two lines below the order number.
- Format the signer's title, signature seal, and date using the rules for signer-signature-seal documents.

### Minutes Format (`纪要`)

- Build the mark as `XXXXX纪要`.
- Center it horizontally.
- Place its top edge `35 mm` below the top edge of the text area.
- Prefer red `小标宋体`.
- If attendee names are listed, place `出席：` one line below the body or attachment note with a two-character left indent; use `3号黑体` for the label and `3号仿宋体` for units/names after the colon.
- If leave or observer lists are included, start a new line and change the label to `请假：` or `列席：`, following the same formatting method.
- Allow practical tailoring of minutes format when real-world needs require it.

## Quick Compliance Checklist

- A4 page and standard text area used.
- Default font and sizes match the element type.
- First page shows body text.
- Title, recipient, and body spacing follow the standard sequence.
- Date uses Arabic numerals with full year and no zero padding.
- Seal or signature block matches the declared document mode.
- Attachment note matches actual attachment pages.
- Page numbers follow odd/even placement and omit the imprint page.
- Any deviation is explained explicitly.
