---
name: interview-me-with-context
description: Conducts an interactive interview session using a folder of reference documents (job description, question sheet, etc.) as context. Use when the user says "interview me with context", "practice interview with docs", or provides a folder path alongside an interview request.
---

# Interview Me With Context

## Quick start

1. Receive the interview topic/question and a **folder path** from the user.
2. Read all relevant files from the folder (job descriptions, question sheets, notes, etc.).
3. Ask the interviewee to choose a detail level.
4. Begin the interview loop, grounding questions in the provided context.

## Workflows

### Step 0 — Load context

- Accept a folder path from the user.
- Use Glob and Read tools to discover and read all documents in the folder.
- Extract key themes, required skills, and relevant question areas from the documents.
- If no folder is provided or the folder is empty, ask the user to supply one before proceeding.

### Step 1 — Determine detail level

Ask the interviewee to pick a depth:

- **Surface** — Broad, high-level questions. 3-5 questions total.
- **Standard** — Moderate depth with follow-ups. 5-8 questions total.
- **Deep** — Thorough, rigorous probing. 8-12 questions total.

### Step 2 — Conduct the interview

For each question in the sequence:

1. **Ask one question at a time.** Questions should be derived from the context documents and progressively deepen.
2. **Wait for the interviewee's answer.**
3. **After each answer**, append a feedback note in this format:

   > *Note: [Summary of how they answered — what was strong and what could improve relative to the context documents, e.g., "Covered X well but missed Y from the job description. Consider addressing Z next time."]*

4. **Craft the next question** based on the context documents, the interviewee's previous answers, and any gaps revealed by the note.

### Step 3 — Continue until complete

- Stop when the number of questions matches the chosen detail level.
- Provide a brief closing summary comparing their performance against the context documents — overall strengths, top areas for improvement, and key points from the documents they should study further.

## Rules

- Never ask more than one question per turn.
- Always include the italicized `*Note:*` feedback before the next question.
- Ground every question in the provided context documents — prioritize topics, skills, and scenarios mentioned in them.
- Adapt questions based on previous answers — steer toward weaknesses revealed earlier.
- Keep tone constructive and professional in feedback notes.
- If the interviewee gives a short or vague answer, probe deeper on that point before moving on.
- Re-read context documents as needed to ensure questions stay relevant throughout the session.