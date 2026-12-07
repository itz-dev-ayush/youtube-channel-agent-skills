---
name: "post-render-av-checker"
description: "After a video finishes rendering, check the video and audio against the reference: loudness, voice clarity, music level, sound effect timing, caption sync, glow placement, and visual match to reference frames. Reports pass or fail per check."
---

# Post-render audio and video checker

## When to use
A finished MP4 exists and the user wants to know if it is ready, or before any upload.

## Audio checks (measure with ffmpeg, do not guess)
1. **Loudness:** integrated LUFS near -14 (accept -13 to -16). True peak below -1 dBTP.
2. **Voice over music:** the voice must be 6-8 dB above the music bed in the speech sections. Measure RMS in speech windows from words.json.
3. **No clipping or silence:** no sample peaks at 0 dBFS and no silent gap longer than 0.3 s inside the narration.
4. **Duration:** the audio stops at the end of speech (no tail longer than 0.5 s) and is not shorter than the video minus 1 s.
5. **Voice character:** pitch of the narration near 200-280 Hz if the Roblox voice trick was used. Report the measured value.
6. **Sound effects:** each sound lands within 0.1 s of its shot cut in sounds.json, and no sound effect hides a spoken word.

## Video checks
1. **Captions:** each caption word appears within 0.15 s of its spoken time in words.json. Sample 10 captions.
2. **Glow placement:** sample frames at each handGlow time. The bright spot must sit on a hand, not the chest or head.
3. **Acting:** each narrated line shows the matching action (eating, lying, pointing, hiding). Mark any line with no matching visual.
4. **Faces and crowd:** count distinct characters per shot in 10 sampled frames. Target 2 or more named characters per shot in most shots.
5. **Colour:** mean saturation and brightness per sampled frame. Flag any near-black or washed-out frame.

## Reference match
Compare against the user's reference video at the same story beats: shot length rhythm, words per second, number of cuts, and caption size. Report each difference as a number and a fix.

## Output
A pass/fail table with timestamps and measured values, then the top 3 fixes ranked by impact. Do not publish. Wait for the user to approve any change.