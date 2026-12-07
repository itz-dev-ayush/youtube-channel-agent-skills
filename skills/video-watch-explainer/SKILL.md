---
name: "video-watch-explainer"
description: "Watch a whole video from its footage and audio, not titles or stats, and explain second by second what happens and why it works."
---

# Video watch explainer

## When to use
The user wants to know what a video actually shows and says (a reference Short, a competitor video, our own render), judged from the video itself.

## Get the video
1. **Attached file or our own render:** use it directly.
   - Frames: `ffmpeg -i V -vf fps=1,scale=360:-1 frames/f_%03d.jpg`, plus scene-cut frames with `select='gt(scene,0.3)'`.
   - Sheets: join 8-12 frames per sheet with hstack/vstack so a few images cover the video.
   - Audio: transcribe with a local tool if one is installed; otherwise use the caption text read off the frames.
2. **YouTube or Instagram link:** direct download is blocked in this sandbox. Use the connected watch tools (for example vidiq_video_watch, vidiq_watch_shortform_content) and the transcript tool. Never bypass the block with mirrors or other routes. If only titles and stats are available, say the video was NOT watched and stop.

## Build the understanding
1. **Timeline table**, one row per shot or per 1-2 s: time, setting, who is on screen, what they do, expression, caption text, sound, camera (wide/medium/close, move).
2. **Structure:** hook (0-3 s), how the world works (3-8 s), escalation, twist, ending type (callback, cliffhanger, resolve). Give the second each starts.
3. **The rule:** at what second is it shown happening, not only said?
4. **Counts:** number of shots, average shot length, characters, distinct places, props, text on screen.
5. **Why it holds attention:** 3-5 points, each tied to a timestamp.
6. **For our video:** what to copy, what to avoid, 3 concrete changes.

## Rules
- Everything comes from frames, audio or transcript. Anything taken from titles, tags or stats is marked as outside the video.
- Say how much was watched: every second, or sampled frames (name the sampling).
- Never copy another creator's script, characters or footage. Use patterns only.
- Never publish or upload anything.