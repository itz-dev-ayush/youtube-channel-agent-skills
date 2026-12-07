---
name: "token-use-advisor"
description: "Review this session's activity and give a ranked do and do-not list that saves tokens, without changing any files."
---

# Token use advisor

## When to use
The user asks where tokens are going or how to use fewer. This skill only advises; it changes nothing.

## Steps
1. **Say what can be seen.** Plan usage and balances are not visible from inside a session. Work only from this session's own activity (tool calls, file reads, images viewed, repeated searches) and say so.
2. **List the biggest consumers** from the session: images viewed, long file reads, many sequential tool calls, repeated web or vidIQ calls, long summaries, re-rendering unchanged work.
3. **Give two ranked lists:**
   - DO: batch independent calls, view one contact sheet instead of many frames, read only the line range needed, measure in code before looking, render only changed chunks, start a fresh chat per video, keep a short notes file instead of re-reading history.
   - DO NOT: re-read large files, view frames one by one, poll long jobs, re-run searches with the same query, ask for 100-channel scans without a credit budget, rebuild finished assets.
4. **Attach an estimate** (small, medium, large saving) to each item and the evidence from this session.
5. **End with the top 3 actions** for the next hour.

## Rules
- Never invent token counts. Say 'estimate' and give the reasoning.
- Do not edit files or settings.