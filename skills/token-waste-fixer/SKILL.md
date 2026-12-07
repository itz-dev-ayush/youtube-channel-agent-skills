---
name: "token-waste-fixer"
description: "Find where this session wastes tokens for no reason and change the workflow or project scripts to stop it, after listing the changes for approval."
---

# Token waste fixer

## When to use
The user wants token waste removed, not only reported. This skill acts, with approval.

## Steps
1. **Detect waste from the session:** repeated reads of the same file, frames viewed one by one, polling loops, duplicate searches, full re-renders after small edits, long outputs pasted into chat.
2. **List each fix as a diff-sized change** with what it saves: wrap the render workers so only changed chunks run; make a `contact_sheet.py` helper that builds one sheet from N frames; make a `measure.py` that prints near-white share and saturation so frames need not be viewed; keep a one-page `NEXT_STEPS.md` so history need not be re-read.
3. **Ask for approval of the list once,** then apply it with Edit and Write, test each helper once, and report what was added.
4. **Update the notes file** with the commands so later sessions read it instead of the history.

## Rules
- Change only project helper scripts and notes. Never touch the user's footage, voice files or published content.
- Plan usage is not visible from here; say so instead of guessing.
- Never delete with wildcards.