# Output formats

Read the section for the learner's selected format. Preserve the same verified content, answer key, explanations, and requested assessment behavior across formats.

## Markdown

- Use headings, lists, tables, and code fences where they improve scanning or preserve exact syntax.
- Separate learner-facing questions from the answer key when the selected mode requires answers to be withheld. In practice material, place explanations after each item or in a clearly labeled key, as requested.
- For flashcards, use consistent `Front` / `Back` labels; keep one retrieval target per card.
- Keep citations as direct links adjacent to the claims they support. Avoid wide tables for long scenarios or options.

## Interactive HTML

- Prefer one self-contained HTML file with inline CSS and JavaScript, no frameworks, and no external requests, so it can work offline.
- Make it responsive and keyboard usable. Use semantic controls, visible focus, accessible labels, readable contrast, and feedback that is announced to assistive technology.
- Separate question/content data from rendering and scoring logic so answer keys are inspectable and edits are straightforward.
- Practice mode may reveal feedback after each response. Exam simulation must hide correctness, hints, and explanations until the learner submits. If the learner requests both, offer a clear mode choice before starting and do not blend their feedback rules.
- For short answers, do not claim to grade free text. Show a model answer and rubric or self-check criteria after submission.
- Keep scores and progress claims honest. Do not promise persistence across visits unless it is implemented and checked. Do not collect personal data unless explicitly requested and appropriate.
- Check interactions, scoring, answer reveal timing, and navigation before saying the page was tested. If it cannot be run, say it received a source review only.

## Plain text (`.txt`)

- Use plain headings, numbered items, and clearly separated option labels. Do not depend on color, tables, or rich formatting.
- Use blank lines to separate stems, options, answers, and explanations. Clearly mark where the answer key begins if answers should be withheld during an attempt.
- Preserve punctuation and code exactly where it affects meaning. Use simple front/back separators for flashcards.

## Word (`.docx`)

- Create a real editable `.docx` when the available document tools support it. Use semantic heading styles, readable spacing, and accessible tables only when they improve the material.
- Keep learner-facing items and withheld answer keys in distinct sections or provide a learner copy and an instructor/key section when requested.
- Format flashcards consistently for editing or printing; do not let a page break split a card's prompt from its answer when avoidable.
- If `.docx` creation is unavailable, disclose that and provide Word-ready structured content rather than claiming a Word file was created.
