---
name: "cartoon-3d-short"
description: "Use when the user asks for a ~55-70 s vertical cartoon story short in the 'cartoon cards in a 3D world' style, or says 'use the cartoon short skill'. Script beats, timing and QA rules."
---

# Cartoon 3D story short (condensed from mromidev/claude-animated-shorts, MIT)

This is the text-only version. The original repo's Remotion/three.js templates, audio scripts and reference frames are NOT included. Build with whatever engine the project already uses.

## Rules
- Story, characters and voice are always original. Never copy another channel's scripts, characters or shots.
- Never name a reference channel in a voice-over or description.
- No captions or labels burned into the video unless the user asks.
- One steady voice tone. Jokes come from real facts.
- Show the script to the user and get approval before rendering.

## Pipeline
1. Topic: one surprising true story with a physical cause and effect (it must be visual), plus one everyday analogy that explains it. Write the facts and sources at the top of SCRIPT.md.
2. Script (~3.7 words/s, 55-70 s). Beats: Hook (the absurd fact in one line), Setting (year, place, pride), Action (3-4 escalating beats), Snap (the moment it breaks), Deadpan double line ("Luckily... / Unluckily..."), Explanation (one idea via the analogy), Consequence, Callback twist. Never describe on screen what the viewer already sees.
3. Voice: generate or record it, get word timings (words.json), hand-fix them. Time everything to the words.
4. Shot plan: per shot a time range, light (day or golden), camera move, depth-of-field. Every visual reaction lands 0-3 frames before its word.
5. Sound: event table, then SFX plus an original score ducked under the voice. Fix the picture timing first; any later timing change means redoing the sound.
6. Look checks on still frames at the busiest moments before the first full render.
7. Final render vertical (1080x1920 or 1440x2560), then QA: no black, white, frozen or pop frames; check loudness.

## Look targets
- Ink outlines on the world about 3 px at 1080 wide, near-black; character cards carry their own darker plum outline.
- Day palette saturated but not lemon; golden hour has peach horizon and violet-blue shadows (never brown).
- Depth of field on about a third of screen time (close-ups, mediums, inserts); wide shots stay sharp.
- Cameras: hard cuts on big jumps, otherwise smooth 18-40 frame glides; every hold slowly pushes in; impact shakes decay over ~7 frames.
- Characters about 3.5 head-heights tall, bean-shaped heads, stick limbs, blinks every 0.5-2.3 s.