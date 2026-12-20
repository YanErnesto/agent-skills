# 20 AI tools from a dark-channel reel, verified

A reference list, not a skill. From a Dec 2026 reel by
[@rhajtxeira](https://www.instagram.com/rhajtxeira) — "20 ferramentas de IA do
meu canal dark que quase ninguém usa" (20 AI tools from my dark/faceless
YouTube channel). Every tool below was checked against its primary source
(official site or repo) on 19/12/2026. Prices are what the official pages
showed on that date and change often; anything not confirmed in a primary
source is marked **not verified** instead of guessed.

The reel's claims mostly hold up, with three corrections: AI33 rebranded to
OpenSpeaker and is not affiliated with ElevenLabs; "Seedream 5" is really
Seedream 5.0 Lite/Pro; and several "free" tools are freemium with commercial
use only on paid plans.

## Video generation

| # | Tool | What it is | Cost | Licence / commercial use |
|---|---|---|---|---|
| 1 | [Seedance 2.5](https://seed.bytedance.com/en/blog/one-take-creation-flexible-referencing-introducing-seedance-2-5) (ByteDance) | Video model: up to 30 s with audio in one generation, up to 30 image + 10 video + 10 audio references, timestamp editing. A "4K" variant is mentioned on the enterprise page, but availability/price of 4K is **not verified** — the official API price table stops at 1080p (US$ 12.84/M input tokens without video, US$ 14.04/M at 1080p). | Paid (API/app) | Closed |
| 5 | [Wan 2.2](https://github.com/Wan-Video/Wan2.2) (Alibaba) | Open video family: text→video, image→video, TI2V-5B 720p, S2V, Animate. TI2V-5B runs on a consumer GPU (4090-class); A14B wants ≥80 GB VRAM single-GPU per the README. | **Free / open source** (your GPU is the cost) | Apache-2.0, including weights; no rights claimed over generated content |
| 6 | [Higgsfield](https://higgsfield.ai/ai-video) | Video platform aggregating models (Kling, Veo, Seedance, Wan) with camera controls / Cinema Studio. | Freemium: Free $0 (10 one-time credits), Starter $19/mo, Plus $59/mo, Ultra from $129/mo | Commercial use on paid plans only |
| 8b | [Hailuo](https://hailuoai.video/tools/minimax-h3) (MiniMax) | MiniMax's video surface (separate product from MiniMax voice, #8). | Freemium paid | See MiniMax terms |

## Image

| # | Tool | What it is | Cost | Licence / commercial use |
|---|---|---|---|---|
| 3 | [Seedream 5.0 Lite / Pro](https://seed.bytedance.com/en/seedream5_0_pro) (ByteDance) | Image generation + editing family, strong on infographics/dense text. There is no product literally called "Seedream 5"; 5.0 Lite and 5.0 Pro are the official names (5.5 already exists). Price per image **not verified** in a primary source. | Paid (API/apps) | Closed |
| 4 | [Nano Banana 2](https://blog.google/innovation-and-ai/technology/developers-tools/build-with-nano-banana-2/) (Google) | Gemini 3.1 Flash Image: generation/editing with in-image text, 512px–4K, wide aspect ratios. "Thumbnails" is a use case, not the product. Developer use requires a paid API key; per-image price and free app tier **not verified** here. | Paid API | Closed |
| 14 | [Magnific](https://www.magnific.com/ai/image-upscaler) | AI image upscaler (up to 16× / 10K on the Magnific model), now inside the Magnific platform (ex-Freepik). The Magnific upscale model itself is paid-tier only. | Freemium | Free = personal use with attribution; commercial on paid plans |
| 15 | [BiRefNet](https://github.com/ZhengPeng7/BiRefNet) | High-resolution dichotomous segmentation model — the background-removal workhorse. | **Free / open source** | MIT, including released weights (author's reading; training-data caveat in the README) |

## Voice & audio

| # | Tool | What it is | Cost | Licence / commercial use |
|---|---|---|---|---|
| 2 | [OpenSpeaker](https://openspeaker.ai/) (ex-AI33.pro) | Independent TTS/long narration, cloning, dubbing workspace with voice sources labelled ElevenLabs/MiniMax/Fish/Vbee in one credit balance. **Not affiliated with ElevenLabs**, and output may come from its own model — do not treat it as official ElevenLabs access. "Cheaper than ElevenLabs" **not verified**. | Paid credits, from US$ 5 / 1M premium credits | Closed |
| 7 | [Hedra](https://www.hedra.com/play/pricing) | AI media Play/API platform; official audio catalogue includes TTS and voice clone. The reel's "talking avatar / Character-3" claim was **not verified** on current primary pages. | Paid: Basic $20/mo, Pro $50/mo, Teams $75/mo, Ultra from $100/mo; no Free card listed | Commercial use on Play plans |
| 8 | [MiniMax Audio](https://www.minimax.io/audio/voices-cloning) | TTS + voice cloning from a clean 10 s clip. Free tier has 3 clone slots; exact US$ plan price **not verified** in a primary source. | Freemium paid | Personal free with credit; commercial from Starter up |
| 9 | [Fish Audio](https://fish.audio/plan/) | Expressive TTS + voice cloning (~10 s instant; verified professional clone on paid plans), web/API. | Freemium: Free $0 (8k credits/mo, no commercial), Plus $15/mo ($11 annual), Pro $100/mo | Paid = commercial for your verified voices. Open weights are partial: Drama 3 / Realtime1-Mini free commercial under US$500k revenue; S2 Pro research/non-commercial only |
| 10 | [Stable Audio 3.0](https://stability.ai/stable-audio) (Stability AI) | Music/SFX generation up to ~6 min. 3.0 exists: Large / Medium / Small / Small SFX, trained on licensed data per Stability. | Freemium: Free $0 (50 credits/mo), Solo $12/mo, Session $30/mo, Producer $90/mo | App/API commercial licence on all listed plans incl. Free. Self-hosted open weights (Medium/Small) under Stability AI Community License: free commercial under US$1M annual revenue |

For local, no-subscription narration, this repo already carries
[voicebox](../skills/voicebox) — compare before paying for any of the above.

## YouTube research (dark channel)

| # | Tool | What it is | Cost |
|---|---|---|---|
| 11 | [1of10](https://1of10.com/) | Outlier-based YouTube growth: videos 10×–100× above a channel's average, AI ideas/titles/thumbnails. | Freemium: Free $0 (60 credits/mo, outlier search capped at 5 results) + paid plans |
| 12 | [ViewStats](https://www.viewstats.com) | Channel/competitor analytics: outliers, thumbnail search, alerts, estimated revenue, rankings. | Paid (Pro subscription); price and any free tier **not verified** on the official page |
| 13 | [NexLev](https://www.nexlev.io/) | Faceless-channel toolkit: Niche Finder (profitable niches, RPM potential), Chrome analytics extension, automation/MCP. | Free tools + paid Lite/Pro packages; exact price **not verified** |

## Code, pipelines & compute

| # | Tool | What it is | Cost | Licence |
|---|---|---|---|---|
| 16 | [Remotion](https://www.remotion.dev/pricing) | Video as React/TypeScript code. Already a skill in this repo: [remotion](../skills/remotion). | Free for individuals (incl. commercial), teams up to 3 people, nonprofits; Company License above that (Creators $25/mo/seat, Automators $0.01/render, $100/mo min) | **Source-available, not open source** — proprietary licence; codec patents not covered |
| 17 | [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | Node-graph GUI/API for diffusion models (image, video, audio, 3D), runs local. | **Free / open source** locally; optional Cloud/partner nodes paid (prices **not verified**) | GPL-3.0 core; model and custom-node licences vary — check before commercial use |
| 18 | [RunPod](https://www.runpod.io/pricing) | Rent GPUs by the second (Pods, Serverless, Clusters) — e.g. RTX 4090 $0.89/h, H100 SXM $4.39/h Secure Cloud on the pricing page checked. | Paid by use; free tier/credits **not verified** | Commercial service |
| 19 | [Codex](https://github.com/openai/codex) (OpenAI) | Coding agent (CLI, IDE, web). The CLI is open source; the models behind it are not free — use needs a ChatGPT Plus-or-above plan or API key. Plan prices **not verified** here. | Paid service | CLI Apache-2.0 |
| 20 | [Claude Code](https://github.com/anthropics/claude-code) (Anthropic) | Agentic coding tool (terminal, IDE, desktop, web). Public repo ≠ open source. | Paid: Claude plan (Pro and up) or Console API usage; subscription price **not verified** here | No open-source licence detected; Anthropic Commercial Terms |

## What to actually reach for

- **Free and local first:** Wan 2.2 (video), BiRefNet (cutouts), ComfyUI
  (pipelines), voicebox/whisperx from this repo (narration/captions).
  Rent the GPU on RunPod only when local hardware is the bottleneck.
- **Paid generation:** Seedance 2.5 / Higgsfield for video, Nano Banana 2 /
  Seedream 5.0 for images and thumbnails, Fish Audio / MiniMax for voice,
  Stable Audio for music — checking the commercial-use line of the exact
  plan/model before publishing, because Free tiers above mostly exclude it.
- **Channel research:** 1of10, ViewStats and NexLev overlap heavily; one is
  enough. Their outlier method is the transferable part, not the subscription.
- **Glue:** Remotion for templated rendering, Codex or Claude Code to build
  the pipeline. That combination — not any single tool — is the reel's real
  point.
