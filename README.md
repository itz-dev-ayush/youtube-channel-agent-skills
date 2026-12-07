# YouTube channel agent skills

A set of 18 agent skills (Claude Skills format: one folder, one `SKILL.md`) that together run a YouTube Shorts story channel: find topics, write scripts and hooks, make the video, check it, package it, plan the calendar and learn from results.

**Safety rule built into the set:** nothing is uploaded, posted or replied to without the owner's explicit approval of the exact text and time.

## The agents and what each one does
| Stage | Skill | Job |
|---|---|---|
| Research | `channel-research-analyst` | Why some videos in a niche go viral and others flop (80+ videos, numbers) |
| Research | `channel-scale-scanner` | Scan up to 100 channels, collect stats in files, report patterns |
| Research | `video-watch-explainer` | Watch a whole video and explain second by second why it works |
| Research | `colour-style-analyst` | Measure a video's colours and compare with ours |
| Research | `reference-gap-analyst` | Compare our video with references and rank what to add |
| Write | `shorts-scripting` | A/B hooks, 30-45 s scripts, on-screen text, series ideas |
| Write | `viral-hook-writer` | 10 ranked hooks for the first 1-3 seconds |
| Plan | `shorts-planning` | 2-week calendar, posting times, test plan |
| Plan | `shorts-story-channel-agent` | Twist-story channel: hooks, scripts, titles, hashtags, 2-a-day plan |
| Make | `blocky-shorts` | Blocky 3D story Shorts with synced voice-over (SKILL.md and references only; the render engine is not included) |
| Make | `cartoon-3d-short` | ~60 s cartoon-in-3D story short rules |
| Make | `film-director-agent` | Turns your film notes into pipeline changes and re-renders only what changed |
| Check | `story-success-predictor` | Score story, colour, joy and uniqueness before posting |
| Check | `post-render-av-checker` | Loudness, voice, music, caption sync, glow and visual match checks |
| Check | `render-error-fixer` | Watches the render, finds broken chunks, fixes and re-renders them |
| Publish | `shorts-packaging` | Cover text, caption, hashtags, first comment, alt text, keywords |
| Cost | `token-use-advisor` | Ranked do/do-not list to save tokens |
| Cost | `token-waste-fixer` | Finds waste and fixes the workflow after your approval |

## How they work together
research -> plan -> hooks and script -> make video -> check (predictor, A/V checker, error fixer) -> package -> **you approve** -> post -> read results -> feed back into research.

## What this set does NOT do
- It does not publish or reply to comments by itself. Posting and replying need a connected tool (for example a YouTube or Buffer connector) and your approval each time.
- It does not guarantee views. Treat predictions as guidance.

## Use
Copy any folder from `skills/` into your agent's skills directory.

## Not included
Third-party skills (for example `roblox-in-this-town` by laSenu, MIT) are not copied. Get them from their own repos.

## Licence
MIT (see LICENSE).
