---
name: "colour-style-analyst"
description: "Measure a video's colours and backgrounds from its frames, explain why it looks colourful, and compare it with our video."
---

# Colour and style analyst

## When to use
The user asks why a reference video looks colourful, joyful or high quality, or how ours differs in colour and background.

## Steps
1. **Get frames.** From an attached file or our render: `ffmpeg -i V -vf fps=2,scale=270:-1 frames/f_%04d.png`. For a YouTube link, direct download is blocked: use frames or screenshots the user supplies or the watch tool's output, and say so. Never bypass a block.
2. **Measure per frame, in code (Python with Pillow and numpy):**
   - dominant 5 colours (k-means in Lab space) with their share;
   - mean saturation and brightness (HSV), and contrast (luminance spread);
   - hue spread: how many 30-degree hue bins hold more than 5 percent of pixels;
   - warm vs cool pixel share;
   - top third (sky or backdrop) vs bottom third (ground) colours, and the colour of the main character against its backdrop.
3. **Group by scene** (cut detection) and give each scene a palette of 5 swatches. Save a swatch image and the numbers as CSV.
4. **Explain why it is colourful**, using the numbers: saturated gradient skies, complementary pairs, bright characters on a calmer backdrop, glow and bloom, number of hues in one frame, night vs day share.
5. **Compare with our video** in a table: reference vs ours for saturation, brightness, hue count, warm share, contrast, character-to-background separation. Then 5 changes ranked by impact (for example saturate the sky gradient, add a second light colour, brighten character outfits, lift night exposure).

## Rules
- Numbers first, opinion second. State how many frames were sampled.
- A look is not a template: suggest changes that keep our own colourful style.
- Never copy another creator's art. Use measured palettes and principles only.