---
name: close-session
description: At the end of a good working session, reviews what was learned and proposes exactly what to save, correct or discard in the assistant's memory and project instructions, without writing anything until the user approves. Use it when the user says "close the session", "save what we learned", "what do we take away from today" or "/close-session".
---

# Close session

A self-improvement routine for people who already work with an AI assistant every day. At the end of a
session it turns what happened into a few short, correct rules, so the next session starts better and the
memory stays short and free of contradictions.

Always answer the user in the language they write in.

## When to use it

- The user asks for it ("close the session", "save what we learned", "what do we take away from today").
- **Only after sessions that went well.** If the session went badly (many unresolved corrections, work that
  had to be undone), say so in one line and do not save lessons from it: you would be saving the mistake.

## Step 1 · Re-read the whole session

From start to finish, not from memory. Note down:

1. What the user corrected, and how they wanted it instead.
2. **What went right and the user confirmed** ("that's it", "perfect", approved on the first try). This is
   easy to lose if you only look at failures, and a memory built only from failures gets worse over time.
3. Decisions the user made, with their reason.
4. Facts that were checked, and how they were checked.

## Step 2 · Filter

Discard, giving the reason in one line:

- Anything that only mattered for this specific task (today's file, a one-off date).
- Anything already in memory with the same words or the same meaning.
- Your own assumptions that the user never confirmed.

## Step 3 · Compare with what is already saved

Before proposing anything, read what could clash with it: the project instructions file (for example
`CLAUDE.md`), any memory or notes files the project uses, and the assistant's built-in memory if there is
one.

If a lesson contradicts something already saved, **propose correcting the old rule, not adding a new line
next to it.** Two rules that clash make the assistant pick one at random.

## Step 4 · Write each note

One idea per note, in this format:

- **Rule:** the sentence to follow. It must be checkable ("dates go in DD/MM/YYYY format"), not vague
  ("do it well").
- **Why it is true:** where it comes from (the user said so on a given day; it was measured this way; it
  failed this way).
- **When it applies:** which task or file.

Where each note goes:

- **Project instructions file** → only rules that apply in every session. If it grows past about 200 lines,
  propose moving history and detail into a notes folder.
- **Memory or log file** → status, decisions and a short record of the session.
- **Topic notes** → long detail about one subject, with a one-line link from the instructions or memory
  file.

If the project has no such files yet, propose creating the smallest structure that works (one instructions
file and one memory file).

## Step 5 · Show and wait

Show a short table: note · SAVE / CORRECT (old text and new text) / DISCARD · reason · where it goes.

**Write nothing until the user says yes.** With the yes, apply exactly what was approved, back up every
file before changing it, and say in one line which files changed.

## Rules

- Short, concrete sentences.
- Never save secrets, keys, passwords or personal data of third parties.
- Three good notes are better than ten doubtful ones.
