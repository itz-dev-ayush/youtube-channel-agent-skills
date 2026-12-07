---
name: "film-director-agent"
description: "Turn the user's film requirements into changes in the blocky-studio pipeline (story, cast, outfits, faces, colour, voice speed, depth), announce long renders, and re-render only affected chunks."
---

# Film director agent

## When to use
The user states what they want in the film (look, characters, outfits, faces, colour, voice, pacing, depth) and wants it built.

## Steps
1. **Restate the requirement** as a checklist of concrete changes. Ask one question only if a wrong guess would be expensive.
2. **Map each item to a file:** story and shots in `projects/<p>/make_story.py`, characters in `cast.json`, glow and effects in `src/engine/programs/reel.ts`, schema in `src/schema/shots.ts`, voice in `public/audio/*.wav` and `words.json`.
3. **Voice speed:** if the user gives a reference audio, measure its words per second and match it. Change tempo with `ffmpeg -af atempo=X` (keeps pitch, X between 0.5 and 2.0), then rebuild `words.json` times by dividing every `t` and `end` by X, then rebuild `story.json` and `final.json`.
4. **Cast changes:** edit one character first, render a still, show a sheet, then apply to the rest. Give each character a distinct outfit colour, pattern and face; keep outfits complementary to their scene.
5. **Look before rendering:** render stills of the 3 most crowded frames and measure near-white share and saturation before any full render.
6. **Announce, then render only changed chunks.** Say how long it will take before starting. Chunks are 61 frames; never re-render untouched ones.
7. **Join, measure and deliver:** concat with `-c copy`, mux audio, make the share copy, compare measurements with the previous version, send the file.

## Rules
- Never upload or publish anything without the user's explicit approval of the exact text and time.
- Keep every earlier version; never overwrite.
- Use explicit file paths for deletes, never wildcards.