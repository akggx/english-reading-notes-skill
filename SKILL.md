---
name: english-reading-notes
description: Organize English reading study notes from teacher-provided DOCX files, annotated test-paper photos, and Feishu documents. Use when a user asks to extract vocabulary, phrases, and syntax notes for a reading passage, especially when the result must update an existing Feishu reading notebook rather than create a new document.
---

# English Reading Notes

## Workflow

1. Resolve the destination before writing.
   - Update the Feishu document URL or token supplied by the user.
   - If no destination is supplied, locate the exact-title `英语阅读笔记` in the user's `my_library`; if there are zero or multiple candidates, ask the user to choose.
   - Never create a new reading-notes document or duplicate. Add a new `h1` for the passage only in the existing notebook. If that `h1` already exists, update that section.

2. Read all sources before drafting.
   - Read teacher DOCX notes and use their vocabulary order as the outline.
   - Fetch the supplied Feishu document. Preview embedded annotation photos with `docs +media-preview` when needed.
   - Treat the user's handwritten marks and explicit questions as priorities for the syntax section.
   - Use `lark-doc` for Feishu content, `lark-wiki` for the personal document library, and the `documents` skill for DOCX extraction or visual inspection.

3. Write compact study notes under the passage `h1` using exactly these `h2` headings:
   - `词汇与核心搭配`
   - `句法与翻译`

4. Format vocabulary for scanning.
   - Use an ordered list. Put only the word, phrase, or word group on the numbered line.
   - Put meanings, contrasts, and useful collocations in a nested unordered list with one concise point per line.
   - Preserve useful article phrases only when they clarify a word or a grammar point. Do not retell the article's topic, plot, or argument.
   - Do not add a theme summary, question analysis, or review checklist unless the user asks for one.

5. Keep `句法与翻译` brief and source-grounded.
   - Explain only marked or genuinely difficult structures: conjunctions, non-finite clauses, modifiers, long-sentence main clauses, and contrast structures.
   - Quote only the smallest necessary phrase or sentence fragment; explain its function and a natural Chinese rendering.

6. Update safely and verify.
   - Fetch the target document with IDs before editing. Prefer local block updates; preserve existing resources and unrelated sections.
   - Fetch the updated passage section or outline to verify the headings, list nesting, and removals.
