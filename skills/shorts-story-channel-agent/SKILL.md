---
name: "shorts-story-channel-agent"
description: "Run a twist-story YouTube Shorts channel: hooks, scripts, titles, hashtags, 2-a-day posting plan (7 pm and midnight IST), and a retention check before upload."
---

# Shorts story channel agent

Condensed from the MIT-licensed claude-youtube skill (Shorts, hook, script, calendar and SEO parts), rewritten for one channel: automated vertical story Shorts with twist endings. Benchmarks below come from that source and are rules of thumb, not guarantees. Re-check any number against current YouTube or vidIQ data before relying on it.

## The four-stage loop (run in order, then repeat)
Run one stage at a time and say which stage is running. Each stage ends with a short written handoff saved to a file (for example `loop/NN_stageN.md`) so the next stage, or a later session, can resume. The loop runs only while a session is active; do not claim it runs by itself in the background. Stages can be run by separate subagents when the Agent tool is available, giving each one only its own task and the previous handoff.

### Stage 1 - Topic scout (find what is already working)
- Use vidIQ (outliers, trending videos, keyword research, similar channels, Shorts inspiration) to find 10-20 Shorts in the twist-story / weird-rule niche that beat their own channel's median.
- For each: title, views, channel size, length, hook line, topic. Prefer small channels with big views (the idea worked, not the audience).
- Output: a ranked shortlist of 5 topic angles with the evidence (links and numbers) behind each. Mark anything unverified.

### Stage 2 - Pattern researcher (find the rules of the niche)
- Watch or read transcripts of the top 5-8 Shorts from Stage 1 (vidIQ watch / transcript tools).
- Record: hook type and exact first line, time of the first visual change, number of cuts, caption style, length, where the twist lands, ending type (loop or cliffhanger), music and sound cues.
- Output a `rules.md` of repeated patterns (seen in at least 3 videos) and a list of things only one video did. State how many videos support each rule. Update the file each loop; never delete rules, mark them confirmed, weakened or retired.

### Stage 3 - Builder and checker
- Pick one topic angle from Stage 1 and write a script that follows `rules.md`; get the user's approval of the script.
- Build the Short with the available renderer, using the user's voice recording when provided.
- Check before handoff: run the pre-upload retention check in section 5, measure hook timing and cut cadence against `rules.md`, look at representative frames, and confirm the final file exists and the audio is present.
- Output: the MP4, a pass/fail checklist, and the known weaknesses.

### Stage 4 - Publisher and analyst
- Prepare the upload package (title, description, hashtags, time) and show the exact text and time. Upload only after the user's explicit yes.
- After 24 h and again after 72 h, pull the stats (views, viewed vs swiped away, average view duration, likes, comments, shares, subscribers gained) and compare with the channel median and the rule benchmarks.
- Diagnose in this order: (1) hook, if viewed-vs-swiped is low; (2) retention curve drops and where; (3) ending and replay; (4) title and description discovery; (5) posting time. Name the single most likely cause and give evidence.
- Fix: propose one or two concrete changes for the next Short. Do not edit already-published Shorts unless the user approves.
- Feed the lessons back: update `rules.md`, add the result to a `results.md` log, then start Stage 1 again with the new knowledge.

### Loop rules
- One variable changed per cycle when possible, so results can be understood.
- A Short that gets few views is a data point, not a failure. Do not draw conclusions from fewer than about 5 comparable Shorts, and say so.
- Never invent statistics, retention numbers or sources. If a tool cannot provide a number, say it is missing.

## Channel facts (defaults)
- Format: 9:16 story Shorts, 45-60 s by default. Twist-heavy stories.
- Cadence: 2 YouTube uploads per day, 7 pm and midnight IST (Asia/Kolkata).
- The user edits the thumbnail/cover himself, handles the channel rename and About text, and adds Instagram polls. Do not do these for him.
- Never publish, schedule or upload without showing the exact title, description, hashtags and time and getting an explicit yes.

## 1. Hook (first 1-3 seconds)
- One line that states a strange rule or a question the viewer must see answered (example: "In this world, your hands glow when you lie.").
- Show the strangest visual in frame 1. No intro, no greeting, no logo.
- Test: if swapped for a blank hook, would a stranger still stop scrolling? If not, rewrite.

## 2. Script structure
1. Hook, 1-3 s.
2. Rule / world, one or two sentences.
3. Character with a clear want or flaw.
4. Escalation: each beat raises the stakes or reverses the last beat.
5. Twist that reframes an earlier detail (plant the detail early).
6. Last line lands on the twist, ideally echoing the hook so the Short replays.
- Write for the ear: short sentences, one idea each, no filler.
- A visual change at least every 3 s; every sentence gets a distinct shot.

## 3. Length
- Prefer about 13 s (punchy reveal) or about 60 s (story). Avoid 30-45 s unless the story needs it.
- Content ID music can block or share revenue; prefer original or generated music and say which was used.

## 4. Metadata package (per Short)
- Title: 4-6 words, roughly 20-40 characters, key phrase first, curiosity not spoilers.
- Description: the first ~125 characters carry the weight; state the premise, then the hook question.
- Hashtags: 3-5, a mix of 1-2 broad (#shorts #story) and 2-3 niche tags.
- Pinned comment: one question that invites a guess about the twist.
- Alt cover text (for the user to add himself): 2-4 words, high contrast.

## 5. Pre-upload retention check
Score the finished Short, fix anything below pass, then ask for approval:
- Hook clear within 3 s? Visual change every 3 s? Captions on and readable?
- Voice dominant, music subtle, no clipped first or last word?
- Ending lands on the twist and loops back to the opening?
- Reported benchmarks to aim for (unverified, from the source playbook): swiped-away avoided by about 75% of viewers or more, completion near 70%, replays counted as a strong signal.

## 6. Posting flow (vidIQ)
1. Upload the MP4 with the vidIQ file upload tool.
2. Create a draft per destination with title, description and hashtags.
3. Set the publish time for 7 pm or midnight IST. The free vidIQ plan allows 3 YouTube uploads per day, so 2 a day fits.
4. Show the user the exact text and time. Publish only after an explicit yes.
5. Check post status afterwards and report failures plainly.
- Polls and custom covers cannot be set through the tool; remind the user to add them.

## 7. Weekly loop
- Pull the last 7 days of Shorts stats with vidIQ.
- Keep what beat the median (hook type, topic, length); cut what lost.
- Plan the next 14 posts (2 a day) with a mix of 3 hook types and one repeating series name.
- Report in plain language: what worked, what to change, what to post next.