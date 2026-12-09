---
name: mg-styles-15
description: 'Reference library of 15 motion-design styles as ready-to-use prompts and source code. Use when the user wants a short motion film, reel or social clip in a specific visual style (flat vector, isometric 2.5D, cyberpunk HUD, sticker explainer, Bauhaus, synthwave/VHS, pixel art, liquid motion, etc.) and needs a proven prompt plus the original demo source to adapt. This is a style/prompt library, not an installable tool — no SKILL.md ships upstream.'
---

# mg-styles-15

15 ten-second motion-design films, each originally made by Claude Opus 5.5 writing code from a single prompt. Each style ships its film, the full prompt, and the complete source — copy a prompt, change only the Creative Seed, and render your own version.

Source: https://github.com/Vincentwei1021/mg-styles-15 (MIT, ~4,682 stars)

## The 15 styles

| Style | Best for |
|---|---|
| frame-by-frame / line boil | hand-drawn, sketchy explainers |
| isometric 2.5D | product/architecture showcases |
| flat vector | clean brand explainers, SaaS promos |
| line art | minimal elegant intros |
| 3D render | premium product reveals (needs Blender) |
| shape morph | logo transitions, abstract brand stings |
| sticker explainer | playful social content |
| cyberpunk HUD | tech/gaming/data content |
| collage / cut-out | editorial, zine-style reels |
| aurora glassmorphism | modern fintech/AI brand films |
| Bauhaus | geometric, design-led brand pieces |
| 80s synthwave / VHS | retro, music, nostalgia content |
| pixel art | gaming, retro brand content |
| liquid motion | smooth, premium transitions |
| variety captions (9:16) | captioned vertical social clips |

## How to use

1. Pick a style from `prompts/<style>.md` in the source repo.
2. Copy the prompt and change **only the Creative Seed**: your story, brand, colours and copy. Keep the rest of the prompt intact — the timing, camera and render instructions are what make the original work.
3. Paste the adapted prompt into your coding agent and let it write the code.
4. Compare the result against the original film in `demos/<style>/` and the jury rubric in `rubric.md`. One prompt run rarely matches the original finish — expect 2–3 review/revise rounds.
5. Sound: each style has a soundtrack synthesiser (`audio.py`, 103 instrument samples) — run it with Python 3.11+ to generate matching music.

## Requirements

- Node.js 22.12+, Google Chrome (headless frame capture via `harness/render.mjs`, `window.renderAt(t)`), FFmpeg
- Python 3.11+ for soundtracks
- Blender only for the 3D-render style
- The repo is ~570 MB, mostly video. If you only need the prompts, clone shallow or download `prompts/` only instead of the whole repo.

## When NOT to use

- When you need a finished video with no iteration — this is a starting point, not a one-shot generator.
- For long-form video: every style is a 10-second film by design.
