---
name: "render-error-fixer"
description: "While a video renders, watch the render log and chunk outputs, find errors (crashes, missing assets, blank or broken frames), fix them in the project and re-render only the broken chunks."
---

# Render error fixer

## When to use
A long render is running in resumable chunks (for example Remotion with two workers writing out/<name>_chunks/c_NNNN.mp4).

## Steps
1. **Read the logs first.** Check the worker log for lines containing error, Error, timeout, ENOENT, Cannot, or chunks that never print 'ok'. Count finished chunks against the total.
2. **Classify each error:**
   - Crash or timeout in one chunk: remove the lock directory for that chunk and let the worker retry. If it crashes twice, check the frame range for the shot that starts there.
   - Missing asset or schema error: fix the story or cast file (for example a missing outfit field), rebuild final.json, then restart the affected chunk only.
   - Browser or Chrome death: never kill the browser while two workers run. Restart one worker only.
3. **Check the output, not only the log.** For each finished chunk, extract 3 frames (first, middle, last) and check size, brightness and that the expected people are visible. A near-black or near-white frame is an error even when the log says ok.
4. **Fix the cause once.** Change the scene file, not the output. Rebuild final.json, then re-render only the chunks whose frame ranges use the changed shot.
5. **Record every fix** in the project's NEXT_STEPS.md: symptom, cause, file changed, chunks re-rendered.
6. **Report to the user** only when a fix changes the look or when a chunk cannot be fixed without a decision.

## Rules
- Never delete finished chunks to fix one bad chunk; re-render just that chunk.
- Never use wildcard deletes on output folders.
- Never publish or upload. Only the user approves a release.