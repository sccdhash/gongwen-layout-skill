# Claude Adapter

Use this folder as a formatting skill for Chinese Party/government official documents.

- Load `SKILL.md` as the primary workflow.
- Load `references/gbt-9704-2012-layout-rules.md` for exact GB/T 9704-2012 rules.
- Preserve content first, normalize layout second.
- Ask only for blocking metadata; otherwise keep visible placeholders and continue.
- Deliver a `.docx` file by default unless the user explicitly requests another format.
