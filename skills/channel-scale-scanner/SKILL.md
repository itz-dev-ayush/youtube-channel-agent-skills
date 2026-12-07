---
name: "channel-scale-scanner"
description: "Scan up to 100 channels in a niche, collect every channel's videos and stats in files, watch their top videos, and report patterns with counts."
---

# Channel scale scanner

## When to use
The user wants a wide scan of a niche (for example Roblox story Shorts): up to 100 channels, not 10.

## Steps
1. **Check the budget first.** Call the balance tool (for example vidiq_balance) and work out the cost: each channel-video call costs credits (5 per call at the time of writing; check the tool description). 100 channels with a recent list and a most-popular list is about 200 calls. Tell the user the number and ask before spending. Offer 30 or 50 channels as a cheaper start.
2. **Find channels.** Use channel search, similar-channel and outlier tools with several keywords (rule titles, genre words, known creators). Keep a deduplicated list with subscribers, country and category. If fewer than 100 exist, say the real number.
3. **Collect per channel (checkpoint to a CSV after every 10 channels so nothing is lost):**
   - channel: subscribers, upload cadence, total videos, creation date;
   - videos: Shorts list recent and most popular; per video title, length, published date, views, likes, comments, relative score;
   - typical views (median of recent uploads) so a small channel's hit counts.
4. **Label** each video viral (about 3x or more of its channel's median), average, or flop (under about 0.5x). Include recent uploads, not only hits, so flops are in the sample.
5. **Watch.** Pass the top 2 and bottom 1 videos per channel to the video-watch-explainer skill for what is on screen (hook, rule shown at what second, shots, characters, colours). If direct watching is blocked, say that and use the watch and transcript tools only.
6. **Aggregate.** For each feature (title pattern, length, rule type, hook second, shots per minute, crowd size, colour saturation, ending) give viral median, flop median, gap and how many videos support it. Split by channel size band so large channels do not drown small ones.
7. **Report:** top 5 patterns of viral videos, top 5 mistakes of flops, 3 changes for our next video, and the full table as a file.

## Rules
- Be honest about sample size, confounders (channel size, posting time, topic) and which channels failed to load.
- Never spend credits beyond what the user approved. Stop and report if the balance runs low.
- Never copy another creator's scripts, characters or footage. Use patterns only.
- Never publish or upload anything.