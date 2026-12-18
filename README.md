# agent-skills

Curated, LLM-agnostic agent skills for creating **video and motion with code** — launch films, product videos, social clips, captions and sound — plus **web design, design & art, documents and marketing** sections for building sites that don't look AI-made and selling what you built. No After Effects required.

Every skill here is a standard `SKILL.md` (name + description frontmatter) that works with **any** coding agent — Claude Code, Cursor, GitHub Copilot, Codex, Gemini CLI, Muse, or a plain LLM pointed at the folder. Nothing here is Claude-only.

**Origin:** curated from 18 open-source repositories shared in an Instagram reel by [@nikolassfaria](https://www.instagram.com/nikolassfaria) (Dec 2026). Each repo was verified, read, and security-checked before inclusion. 13 made the cut; the 5 that didn't are listed at the bottom with the reason. Six more skills were added later (Dec 2026) from posts by [@felipe.sf.insider](https://www.instagram.com/felipe.sf.insider) (reverse-engineering any video into code) and [@quaseemprod](https://www.instagram.com/quaseemprod) (five tools to give Claude Code visual direction), checked with the same bar. A second @nikolassfaria reel (Dec 2026, 12 skills for Muse) added nine more entries after the same audit — Remotion and Lottie motion-design were already here, Blender stayed excluded — **28 entries total**. A Dec 2026 carousel by [@pedro___neres](https://www.instagram.com/pedro___neres) added four more after the same audit — its fifth pick, Taste Skill, was already here as `design-taste-frontend` — **32 entries total**. A Dec 2026 carousel by [@erickscur](https://www.instagram.com/erickscur) added one more, the Voicebox local voice studio, as an original guide — **33 entries total**. Two original engineering skills were written for this collection (Dec 2026) — `code-review-ecossistema` and `orquestrador` — **35 entries total**.

## How to use

### Install a skill

Copy the skill folder into your agent's skills directory:

| Agent | Skills directory |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Cursor | `~/.cursor/skills/` (or `.cursor/skills/` per project) |
| GitHub Copilot | `.github/skills/` |
| Codex | `~/.codex/skills/` |
| Gemini CLI | `~/.gemini/skills/` |
| Muse | point it at this repo's `skills/` folder |
| Any other LLM | paste the skill's `SKILL.md` into the conversation |

```bash
# Example: install the ffmpeg skill for Claude Code
cp -r skills/ffmpeg ~/.claude/skills/ffmpeg
```

Or clone the whole collection and let your agent discover skills from it:

```bash
git clone https://github.com/YanErnesto/agent-skills.git
```

### Just ask

Once installed, you don't need to invoke skills by name. Describe the job and the agent picks the right one:

- *"Make a 30-second launch video for this product"* → cinetic
- *"Cut this footage to 9:16, add captions and export for Reels"* → ffmpeg
- *"Clone the hero animation from this site into my Next.js app"* → reanimate
- *"How was this reference video made? Is it AI? How do I remake it?"* → rea-video
- *"Build a landing page that doesn't look AI-made"* → design-taste-frontend (+ awesome-design-md for direction)
- *"Add background music and sound effects, properly licensed"* → openverse-sfx

## Skills

### Core pipeline — start here

| Skill | What it does | When to use it | Stack / deps | Source |
|---|---|---|---|---|
| [ffmpeg](skills/ffmpeg) | Local video editor for agents: cut, join, reframe 9:16, captions, loudness, platform exports, verification. 41 typed tools, probe → edit → verify. | Every video job: cutting, captioning, reframing, exporting for YouTube/Reels/TikTok. The foundation under everything else here. | FFmpeg 6.1+, Python 3.10+, stdlib only, no cloud | [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) (MIT) |
| [remotion](skills/remotion) | Official Remotion skills (14 sub-skills): video as React/TypeScript code — create, markup, studio, render, captions, maps, SaaS. Start at `remotion-best-practices`. | Building product videos, demos and templated social clips as versioned code, rendered in CI. | Node 16+, React + TypeScript, Remotion 4 | [remotion-dev/skills](https://github.com/remotion-dev/skills) |
| [motion-design](skills/motion-design) | Motion principles for UI: timing/easing tables, Disney's 12 principles adapted for UI, 4 motion personalities, ready recipes. Zero dependencies. | Before any other skill: consistent timing, easing and a brand motion identity for sites and videos. | None (text only) | [LottieFiles/motion-design-skill](https://github.com/LottieFiles/motion-design-skill) (MIT) |

### Films & product videos

| Skill | What it does | When to use it | Stack / deps | Source |
|---|---|---|---|---|
| [cinetic](skills/cinetic) ⭐ | Turns the agent into a film director: concept → plan from 273 techniques → renders 20–60 s launch films, UI walkthroughs, teasers and logo stings in Remotion (React) or HyperFrames (HTML + GSAP). | Launch films and product promos. **Top pick for this collection.** | Node 22+, FFmpeg 6+, headless Chromium | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) (MIT) |
| [anidoodle](skills/anidoodle) ⭐ | Illustrations drawn entirely as code (Canvas + three.js): stills, films, explainers, 3D motion, 32 illustration styles, launch-video kit with 16:9/1:1/4:5/9:16 from one timeline. Deterministic output. | Illustrated product videos, launch videos, social loops/stickers, site art. **Top pick for marketing content.** | Node 18+, Playwright Chromium, FFmpeg | [alexgreensh/anidoodle](https://github.com/alexgreensh/anidoodle) (Apache-2.0) |
| [motionmaxxing](skills/motionmaxxing) | Builds launch films/promos as plain HTML + GSAP, rendered in Chrome + FFmpeg. Captures a brand from its website, then grades its own render with measured gates (slop → mid → maxxed). | The alternative to cinetic: pick **cinetic OR motionmaxxing, not both**. Choose this one for HTML-based films or its stricter self-critique. | Node 22+, Python 3, FFmpeg, Chrome | [Tejashmakwana/motionmaxxing](https://github.com/Tejashmakwana/motionmaxxing) (Apache-2.0) |
| [effectcraft](skills/effectcraft) | Agent skill for EffectCraft, a free open-source After Effects alternative (Rust): layered comps, keyframes, 308 effects, keying/masks/tracking, Lottie import/export. | Real VFX/compositing: logo reveals, lower thirds, overlays. **Watchlist — the app is alpha and not yet recommended for production client work.** | Rust 1.95+ or prebuilt app | [hermes-pro/storytold-skills](https://github.com/hermes-pro/storytold-skills) (skill) · [storytold/effectcraft](https://github.com/storytold/effectcraft) (app) |

### Animation & interactive

| Skill | What it does | When to use it | Stack / deps | Source |
|---|---|---|---|---|
| [reanimate](skills/reanimate) | Reverse-engineers an animation from a URL, recording or Lottie file, rebuilds it in your own codebase, then compares the clone frame-by-frame (timing ±80 ms, easing, pixels) until it matches. | Cloning a reference hero/loader/card animation into a Next.js/React site, with measured proof it matches. | Bun 1.1+, Playwright + Chromium, FFmpeg | [NiazMorshed2007/reanimate](https://github.com/NiazMorshed2007/reanimate) (MIT) |
| [rea-video](skills/rea-video) | Reverse-engineers a whole reference video: shot-by-shot breakdown (live action / film clip / AI-generated / 3D / 2D / code-rendered / screen recording), overlay layers (captions, stickers, picture-in-picture), voice/music/SFX placement, editing rhythm — then an executable remake plan. Skill text is mostly Chinese; it replies in your language. The CLI itself is not vendored; the skill installs it from upstream. | "How was this video made / is it AI / how do I remake it?" — whole-video analysis + remake plan, where reanimate clones a single site animation. | Python 3.10+, FFmpeg; CLI via `pip install` from upstream | [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) (Apache-2.0) |
| [r3f-postprocessing](skills/r3f-postprocessing) | React wrapper for post-processing in React Three Fiber: Bloom, Depth of Field, Noise, Vignette, Chromatic Aberration, Tone Mapping, SSAO. | Adding a filmic finish to a 3D scene or product visual in React/Next.js. | React 19, @react-three/fiber ≥ 9.7, three ≥ 0.156 | [enzed/r3f-skills](https://github.com/enzed/r3f-skills) (MIT) · lib: [pmndrs/react-postprocessing](https://github.com/pmndrs/react-postprocessing) |
| [gsap](skills/gsap) | Official GreenSock skills (8 sub-skills): core tweens, timelines, ScrollTrigger, plugins (Flip, Draggable, SplitText…), utils, React (`useGSAP`), Vue/Svelte, performance. Start at `gsap-core`. | Any GSAP animation work on the web — scroll-driven sections, pinned scenes, framework cleanup done right. The library motionmaxxing/cinetic render with, taught by its makers. | `npm install gsap` (+ `@gsap/react` for React) | [greensock/gsap-skills](https://github.com/greensock/gsap-skills) (MIT) |
| [anatomy](skills/anatomy) | Explains a technical idea as a real physical object: invents an instrument (dial gauge, lock, plotter) whose working *is* the concept, drawn as detailed interactive isometric SVG/WebGL with live readouts. Examples folder not vendored (see Binary assets). | Explainer figures for docs, landing pages and posts where a box-and-arrow diagram would be forgettable. Slow, crafted work — a figure can take an hour+. | Node 20.10+, Chrome/Chromium for checks | [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) (MIT) |
| [tweakpane](skills/tweakpane) | Dependency-free GUI pane: sliders, colour pickers, numeric inputs to tune parameters live in the browser. | Tuning animation values live, interactive demos and configurators. A library, not an agent skill — this folder is a usage guide. | None | [cocopon/tweakpane](https://github.com/cocopon/tweakpane) (MIT) |

### Audio & captions

| Skill | What it does | When to use it | Stack / deps | Source |
|---|---|---|---|---|
| [openverse-sfx](skills/openverse-sfx) | Licensed soundtrack for $0: searches Openverse's 5.2M free audio files, beat-matches music to cuts, places one SFX per big move, masters to −16 LUFS, writes `credits.txt`. | Music and sound effects for any video, with licensing handled properly. | FFmpeg, Python 3 + librosa | [Varnan-Tech/opendirectory](https://github.com/Varnan-Tech/opendirectory) (MIT) |
| [whisperx](skills/whisperx) | Fast **local** speech recognition with word-level timestamps for captions. | TikTok-style word-by-word highlighted captions for Reels/Shorts, in Portuguese or English, without sending audio to any cloud. | Python, PyTorch, FFmpeg | [m-bain/whisperX](https://github.com/m-bain/whisperX) (BSD-2-Clause) |
| [voicebox](skills/voicebox) | Original guide to Voicebox, a local-first AI voice studio: clone a voice from seconds of audio, generate speech in 23 languages across 9 TTS engines, dictate into any app, and let MCP agents speak in a cloned voice. The app stays upstream. | Narration/voiceover for videos without an ElevenLabs subscription, podcasts, dictation, agent voice output. The generation counterpart to whisperx (speech→text) and openverse-sfx (music/SFX). | Desktop app (Tauri); GPU recommended, small engines run on CPU | [jamiepine/voicebox](https://github.com/jamiepine/voicebox) (MIT source; per-engine weights licences vary — see Security notes) |

### Style reference

| Skill | What it does | When to use it | Stack / deps | Source |
|---|---|---|---|---|
| [mg-styles-15](skills/mg-styles-15) | 15 motion-design styles as ready prompts + original demo source (flat vector, isometric 2.5D, HUD, sticker explainer, Bauhaus, synthwave, pixel art…). | Picking a visual style for a short film/reel and starting from a proven prompt. A reference library, not an installable tool. | Node 22+, Chrome, FFmpeg | [Vincentwei1021/mg-styles-15](https://github.com/Vincentwei1021/mg-styles-15) (MIT) |

### Web design & interface

| Skill | What it does | When to use it | Stack / deps | Source |
|---|---|---|---|---|
| [design-taste-frontend](skills/design-taste-frontend) ⭐ | Anti-slop frontend skill ("tasteskill"): builds company/product sites at figma.com / x.ai level — plain copy in its own voice, one design system, real photography, quiet micro-interactions, plus a checker/finish gate that verifies the result in a real browser. Code-first. | Any landing page or company/product/shop/SaaS site that must not look generic or "AI-made", static HTML/CSS or inside React/Next.js/Vue/Svelte/Astro/Tailwind. **Top pick for client sites.** | Node 22+, Chrome/Edge/Chromium (FFmpeg optional) | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (MIT) |
| [image-to-code](skills/image-to-code) | Image-first website building: generates the design image(s) first, analyses them deeply, then implements the site to match — section by section, hero kept clean and readable. | Visually-led pages where you want to approve the look as an image before code exists. The image-first counterpart to design-taste-frontend's code-first flow. | Image generation tool + any frontend stack | [Leonxlnx/imagegen-skills](https://github.com/Leonxlnx/imagegen-skills) (MIT) |
| [awesome-design-md](skills/awesome-design-md) | Guide to a library of 134 `DESIGN.md` files reverse-engineering real design systems (Apple, Airbnb, Anthropic, Arc…): colour/typography/spacing tokens an agent can build against. The 134 files stay upstream; this folder explains how to pick and adapt one. | Starting a site with no design system, or giving a client 2–3 proven visual directions fast. Adapt the tokens, don't impersonate the brand. | None (text only) | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (MIT) |
| [web-design-guidelines](skills/web-design-guidelines) | Reviews UI code against Vercel's Web Interface Guidelines: accessibility, focus states, forms, animation, typography, performance details. | "Review my UI / audit this page for accessibility and UX best practices" before shipping. | None (text only) | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) (MIT declared in README; no LICENSE file upstream) |
| [frontend-design](skills/frontend-design) | Anthropic's official design-direction skill: subject-grounded aesthetic choices, typography as personality, a named list of AI-default looks to avoid, plan → critique → build. Text only, zero deps. | Before building any UI, alongside design-taste-frontend: this one sets direction and taste, tasteskill enforces build quality with its gate. | None (text only) | [anthropics/skills](https://github.com/anthropics/skills) (Apache-2.0) |
| [ui-ux-pro-max](skills/ui-ux-pro-max) | Searchable local design intelligence: 80 styles, 194 product palettes with reasoning, 74 font pairings, 141 UX guidelines, icons, GSAP presets, chart types, 23 stacks — queried by a bundled Python search, no cloud. | Picking a style/palette/font system for a product type fast, and UX rule checks. Overlaps web-design-guidelines (Vercel's audit rules) — this one generates the system, that one audits against rules. | Python 3, no other deps | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (MIT) |
| [impeccable](skills/impeccable) | Paul Bakaus' anti-slop design skill: 24 commands (shape, critique, audit, polish, bolder, quieter, animate, harden, onboard…) across four surface modes (Persuade/Operate/Read/Experience), PRODUCT.md/DESIGN.md context, craft-floor checks and screenshot verification via a bundled engine launcher. | Designing or refining any frontend surface with a command vocabulary for each pass. Overlaps design-taste-frontend/frontend-design/ui-ux-pro-max — this one is the iterative critique/polish loop with persistent project context. | Shell launcher; engine binary downloaded once, checksum-verified (see Security notes) | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) (Apache-2.0) |
| [playwright-cli](skills/playwright-cli) | Official Playwright CLI skill: drive a real browser from the agent — navigate, click, fill forms, screenshot, record video, mock requests, generate tests. Token-efficient alternative to Playwright MCP. | Verifying what a page actually looks like/behaves like, form flows, visual QA of the sites the other skills build. | Node, `npm install -g @playwright/cli` | [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) (Apache-2.0) |

### Workflow & orchestration

| Skill | What it does | When to use it | Stack / deps | Source |
|---|---|---|---|---|
| [caveman](skills/caveman) | Terse answer-first voice: no ceremony, short words, articles optional, payload (code, paths, numbers, errors) verbatim, plain prose restored for security warnings and irreversible actions. Prompt-only, 2 files. The upstream repo's CLI/proxy/hooks plugin are not vendored. | Cutting output tokens and reading time in terminal sessions. Honest numbers from upstream: ~3% fewer output tokens than a plain "answer concisely" control at the median — the win is readability, not magic. | None (text only) | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) (Apache-2.0) |
| [gstack](skills/gstack) | Curated subset (5 of 66 skills) of Garry Tan's engineering-team toolkit: `office-hours` (pushes back on your idea, writes a design doc), `review` (production bugs in your diff), `qa` (tests in a real browser), `careful` + `guard` (destructive-command protection). The full toolkit — setup script, Bun-compiled tools, remaining 61 skills — stays upstream. | A second look before merging, QA on a staging URL, and a guard against destructive shell commands. Overlaps playwright-cli/webapp-testing on browser QA — gstack adds the review/ship workflow around it. | Git + Bun upstream for full install; vendored skills are Markdown | [garrytan/gstack](https://github.com/garrytan/gstack) (MIT) |
| [claude-octopus](skills/claude-octopus) | Original guide to the Claude Octopus plugin: multi-model orchestration (Claude host + 12 external providers), Double Diamond workflows, 75% consensus gate. The plugin engine stays upstream — this folder explains adoption, hooks and provider-credential caveats. | Research, architecture and review tasks where disagreement between models is the point. Heavier than anything else here; read the guide before installing. | Claude Code v2.1.14+, Node; provider CLIs/API keys optional | [nyldn/claude-octopus](https://github.com/nyldn/claude-octopus) (MIT) |
| [code-review-ecossistema](skills/code-review-ecossistema) | Senior code review (pt-BR) sized by risk: triage picks Enxuto / Completo / Épico from signals (contract change, migration, auth, money/fiscal, queues, multi-repo). Maps the repo's ecosystem (upstream/downstream, reverse proxy, queues, shared tables), checks contracts and edge regressions, architecture fit, and whether tests prove anything (trivial-test detection, mental mutation). Épico mode adds cross-epic dependencies, test plan and rollout order. Every finding needs `file:line` + a concrete failure scenario. | Reviewing a diff, branch, PR or a whole epic, especially in multi-repo systems where a change in B can break A. | None (text only) | Original (this repo) |
| [orquestrador](skills/orquestrador) | Orchestration layer (pt-BR) that composes with any task skill: a mandatory gate decides whether delegating is worth it (small tasks run directly), routes mechanical subtasks to cheaper models/subagents and keeps judgment on the strong model, and verifies every worker result (literal-quote evidence check, negative-claim re-search, circuit breaker on high rejection rate). | Large reviews, migrations or codebase analysis where several independent subtasks read much more than they return, to save tokens without trusting unchecked output. | Subagents or a second model in your agent; otherwise it declines to orchestrate | Original (this repo) |

### Design & art

| Skill | What it does | When to use it | Stack / deps | Source |
|---|---|---|---|---|
| [algorithmic-art](skills/algorithmic-art) | Generative art with p5.js: writes an algorithmic philosophy, then a seeded, reproducible interactive viewer with parameter controls. | Original generative visuals for posts, covers and site art — reproducible from a seed, not a one-off image. | p5.js (CDN), browser | [anthropics/skills](https://github.com/anthropics/skills) (Apache-2.0) |
| [canvas-design](skills/canvas-design) | Static visual art as PNG/PDF: invents a design-philosophy movement, then expresses it as a poster-grade canvas, 90% visual / 10% text. Bundled fonts not vendored (see Binary assets). | Posters, covers, social art pieces with a deliberate aesthetic system behind them. | Python (reportlab/Pillow) | [anthropics/skills](https://github.com/anthropics/skills) (Apache-2.0) |

### Documents & testing

| Skill | What it does | When to use it | Stack / deps | Source |
|---|---|---|---|---|
| [pptx](skills/pptx) | Anthropic's PowerPoint skill: create/edit decks with python-pptx, template editing via XML, thumbnails and validation scripts. | Client decks and pitch presentations as real .pptx files. Note: many agents already do documents natively — this is the portable, script-backed version. | Python, python-pptx, LibreOffice for thumbnails | [anthropics/skills](https://github.com/anthropics/skills) (Apache-2.0) |
| [webapp-testing](skills/webapp-testing) | Anthropic's Playwright testing skill: server lifecycle helper, element discovery, console-log capture, screenshot-first automation patterns. | Verifying a local web app end-to-end. Overlaps playwright-cli (interactive browser driving) — this one is test-script oriented. | Python, Playwright | [anthropics/skills](https://github.com/anthropics/skills) (Apache-2.0) |

### Marketing

| Skill | What it does | When to use it | Stack / deps | Source |
|---|---|---|---|---|
| [marketing](skills/marketing) | Curated subset (6 of 53) of Corey Haines' marketing skills: `ads` (Google/Meta/LinkedIn paid strategy), `ad-creative`, `pricing`, `offers`, `launch`, `copywriting`. The other 47 stay upstream. | Planning paid campaigns, pricing an offer, launching a product/infoproduct, writing landing-page copy. Strategy and copy only — no account connections. | None (text only) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (MIT) |

## Suggested order

1. **ffmpeg** + **remotion** — the core pipeline
2. **motion-design** — foundations (timing, easing, brand motion)
3. **cinetic** — launch films
4. **anidoodle** — illustrated / social content
5. **openverse-sfx** + **whisperx** + **voicebox** — audio and captions: music/SFX, transcription, generated narration
6. **reanimate** — when cloning a reference animation
7. **r3f-postprocessing** + **tweakpane** — interactive 3D / demo work
8. **mg-styles-15** — style reference
9. **motionmaxxing** — the cinetic alternative
10. **effectcraft** — watchlist, revisit when the app leaves alpha
11. **rea-video** — when a reference video needs dissecting before a remake
12. **design-taste-frontend** + **awesome-design-md** — client sites: direction from a DESIGN.md, build quality from tasteskill
13. **image-to-code** — image-first alternative for visually-led pages
14. **web-design-guidelines** + **playwright-cli** — audit and visually verify before shipping
15. **frontend-design** + **ui-ux-pro-max** — direction and a searchable design system before building
16. **gsap** — web animation done the official way
17. **algorithmic-art** + **canvas-design** + **anatomy** — original art and explainer figures
18. **marketing** — ads, offers, pricing, launch, copywriting
19. **pptx** + **webapp-testing** — decks and test scripts when the agent lacks them natively
20. **impeccable** — iterative design critique/polish loop on top of the design skills
21. **gstack** — review, QA and destructive-command guard before shipping
22. **caveman** — terse output when tokens and reading time matter
23. **claude-octopus** — multi-model consensus for big decisions, guide first

## Setup tips

Not skills — configuration notes worth keeping next to them:

- [Claude Code model routing](docs/claude-code-model-routing.md) — Sonnet as the main model, Opus only as advisor (`/advisor opus`), Haiku for subagents. Stops paying Opus prices for routine work. From a Dec 2026 reel by [@felipetambara.ia](https://www.instagram.com/felipetambara.ia), verified against Anthropic's official docs.

## What was left out (and why)

From the original 18, these 5 were deliberately excluded:

| Skill | Why |
|---|---|
| huashu-art-motion | Docs in Chinese, Python/uv toolchain, art-history styles with little B2B use; duplicates anidoodle's explainer grammars. |
| Manim | Math-education animation (equations, proofs); its own docs say it is not for social/marketing video, and the skill wrapper is stale since Jan 2026. |
| blender-skills | Full 3D/game production pipeline (rigging, baking, LODs) — massive overkill for marketing/product video. |
| three.quarks | Game VFX (explosions, magic, weather) for three.js games; niche for this collection. |
| librosa (standalone) | Beat detection is already covered by openverse-sfx and ffmpeg; the only verified wrapper was a 0-star monorepo. |

## Security notes

- Every `SKILL.md` and README in this collection was read in full and checked for hidden exfiltration, credential theft, obfuscated code and prompt-injection language. **None was found.**
- Bundled scripts in the large packs (anidoodle, cinetic, motionmaxxing, design-taste-frontend, anatomy, ui-ux-pro-max, pptx, impeccable, gstack) were **not** line-audited in full. Audit scripts before running them in a production workflow, and only install skills from the known source repos linked above.
  - `design-taste-frontend` declares a Claude Code **Stop hook** in its frontmatter that auto-runs `scripts/gate.mjs` (its finish gate) at the end of a session. It is the skill's own checker, but know it executes automatically — remove the `hooks:` block from `SKILL.md` if you don't want that.
  - `rea-video` has commercial sponsors (ChatCut, Doubao) and its remake references route some workflows through them; an optional Gemini VLM step sends frames to Google if you enable it. The core analysis runs locally.
  - `playwright-cli` can attach to your **real browser profile** (cookies and logged-in sessions) via its extension/CDP mode. Powerful for testing your own accounts; treat anything it can see as exposed to the agent, and prefer a clean profile by default.
  - `web-design-guidelines` comes from a repo whose README declares MIT but which ships **no LICENSE file** — vendored as-is with that caveat.
  - `marketing` comes from a library funded by disclosed "Verified Partners" (tool integrations listed in the upstream README). The six vendored skills are strategy/copy text with no account connections, credentials or checkout flows; partner tools were not vendored.
  - `pptx` scripts shell out to LibreOffice (`soffice`) and compile a small socket shim for sandboxed VMs — local document conversion only, no network.
  - `ui-ux-pro-max` runs a bundled Python search over local CSV data; it does not install packages or phone home.
  - `impeccable`'s launcher script downloads its engine binary once on first run and verifies it against the bundled `engine-checksums.txt` before executing. Optional edit hooks exist upstream (`reference/hooks.md`); the vendored `SKILL.md` declares no auto-run hook.
  - `gstack`'s `careful` and `guard` skills declare **PreToolUse hooks** that intercept shell commands and ask before destructive ones — protective by design, but they do execute on every command while active. The upstream setup also compiles tools with Bun; only Markdown skills are vendored here.
  - `claude-octopus` is a guide, not vendored code: the upstream plugin attaches 14+ lifecycle hooks and dispatches your tasks to external AI providers under your own accounts/API keys. Read `skills/claude-octopus/SKILL.md` before installing it.
  - `caveman` as vendored is prompt-only text. The upstream repo also ships a CLI, a compression proxy and a hooks plugin — none of that is included here.
  - `voicebox` is a guide, not vendored code: the upstream app runs a local API/MCP server on `127.0.0.1:17493` (hardened in 0.7 against DNS rebinding/cross-site requests — read the upstream changelog before exposing it via proxy/LAN/Docker). Model weights download per engine; the app code is MIT but weights licences differ — **OmniVoice is CC-BY-NC (no commercial use)**, TADA is Llama 3.2 Community, Parakeet is CC-BY-4.0, the rest Apache-2.0/MIT. Voice cloning consent is on you: upstream cannot verify sample ownership.
  - `motion-design` suggests the LottieFiles Creator MCP **once**, only if you explicitly ask for a rendered file — an upsell, not a hidden instruction.
  - `motionmaxxing`'s bundled GSAP runtime is **not open source** — check its license before commercial use. Its ElevenLabs integration is opt-in and only uses a key you provide.
  - `whisperx` here is the **local** library. A cloud wrapper exists that uploads audio to Replicate and charges per call — it is intentionally not included.
  - `reanimate` downloads assets from the target site when capturing — respect the original site's copyright; cloning a competitor's assets wholesale is a legal risk, not a technical one.

## Binary assets

This repo ships **text only**. A few binary assets from the upstream skills are not included: the fonts bundled with `anidoodle` (`engine/assets/fonts/*.ttf`), its reference images, and the sample brand logos in `cinetic/kit/public/logos/`. Everything else in those skills works without them (anidoodle falls back to system fonts for rendering; cinetic fetches real logos on demand).

`design-taste-frontend` is vendored as text only (`SKILL.md`, `references/`, `scripts/`): its upstream `assets/` and `library/` folders — ~1,600 files including licensed stand-in photographs (WebP/PNG/JPG) and component/icon libraries — are **not included**. The skill's guidance and gate scripts work without them; the photo/component libraries need the upstream copy.

`canvas-design` is vendored without its bundled font files (`canvas-fonts/*.ttf`, ~5 MB; the OFL license texts are kept) and `anatomy` without its `examples/` folder (~25 MB including PDFs and screenshots). Both skills work without them — canvas-design falls back to system fonts, anatomy builds new figures from its kit.

To restore the exact upstream assets, shallow-clone the source repo and copy the folder:

```bash
git clone --depth 1 https://github.com/alexgreensh/anidoodle.git
cp -r anidoodle/skills/anidoodle/engine/assets skills/anidoodle/engine/assets

git clone --depth 1 https://github.com/Leonxlnx/cinetic.git
cp -r cinetic/skills/cinetic/kit/public skills/cinetic/kit/public

git clone --depth 1 https://github.com/Leonxlnx/taste-skill.git
cp -r taste-skill/skills/taste-skill/assets taste-skill/skills/taste-skill/library skills/design-taste-frontend/

git clone --depth 1 https://github.com/anthropics/skills.git
cp -r skills/skills/canvas-design/canvas-fonts skills/canvas-design/

git clone --depth 1 https://github.com/wheresryan22/anatomy.git
cp -r anatomy/examples skills/anatomy/
```

## Licenses

Each skill keeps its original author's license (MIT, Apache-2.0 or BSD-2-Clause — see the table and each skill folder; `web-design-guidelines` is the exception noted above). This collection's own files (this README and the six original guides in `mg-styles-15`, `tweakpane`, `whisperx`, `awesome-design-md`, `claude-octopus` and `voicebox`) are MIT.

## Contributing

Found a better skill, a broken link, or a security issue in a vendored skill? Open an issue or PR. New skills should be: usable by any LLM (not Claude-only), vendored with their scripts (not just a link), and checked with the same security bar as above.
