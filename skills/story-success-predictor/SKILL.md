---
name: "story-success-predictor"
description: "Before posting a Short, score the story, colour, joy and uniqueness against what worked on comparable videos and say what to change to keep viewers to the end."
---

# Story success predictor

## When to use
A script or finished video exists and the user wants to know how likely it is to hold viewers to the end, and what to change.

## Inputs
Script with word timings, finished video (or frames), title, and a benchmark file from the channel research agent (viral set and flop set) if one exists.

## Checks, each scored 0-5 with a one-line reason
1. **Hook (first 3 s):** the rule or the strange claim is stated in the first sentence, in plain words, and shown on screen.
2. **Rule clarity and escalation:** one simple rule, with examples that get stranger, not the same joke repeated.
3. **Hero and stakes:** the hero is the worst case of the rule, and the story has a real cost by the middle.
4. **Retention beats:** something new (a reveal, a turn, a new character or place) lands at least every 5-6 seconds. List any gap longer than 7 s.
5. **Twist and ending:** the twist reframes the rule, and the last line pays off the first line (callback).
6. **Uniqueness:** compare the premise and title to the benchmark set and to the channel's own past videos. Flag any near-copy of a known idea. Score high only if the rule is new or has a new angle.
7. **Colour and joy:** each scene has its own bright, saturated palette, not one default look. Count distinct colour worlds, expressive faces and distinct characters per shot.
8. **Literal visuals:** each narrated line is shown literally on screen.
9. **Title and cover:** the title states the rule in plain words and is under about 60 characters.
10. **Length and pace:** words per second and total length against the benchmark viral median.

## Output
A score table, a predicted retention curve in words (where viewers drop), and the 3 changes with the biggest expected effect. State that this is a comparison against past results, not a guarantee of views.

## Rules
- Never claim a prediction is certain.
- Never publish or upload. The user approves exact text and time.