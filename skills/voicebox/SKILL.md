---
name: voicebox
description: 'Local-first AI voice studio (Voicebox): clone a voice from a few seconds of audio, generate speech in 23 languages across 9 TTS engines, dictate into any app with a global hotkey, and let MCP-aware agents speak in a cloned voice — all on your own machine, no cloud. Use for video narration/voiceover without an ElevenLabs subscription, podcast/story dialogue, dictation, or giving an agent a voice. An app, not an agent skill — this folder is a usage guide; the app stays upstream.'
---

# voicebox

Voicebox is a desktop app (Tauri/Rust + Python FastAPI backend) that covers both
halves of the voice loop locally: **output** (TTS + voice cloning, the ElevenLabs
half) and **input** (dictation + transcription, the WisprFlow half), bridged by a
bundled local LLM for dictation cleanup and per-profile personas. Models, voice
samples and captures never leave the machine.

Source: https://github.com/jamiepine/voicebox (MIT source; ~61k stars; actively
developed — v0.7 line as of Dec 2026). Site: https://voicebox.sh

The app itself is **not vendored here** — download it from upstream. This guide
covers adoption, engine choice and the licensing traps.

## Install

| Platform | How |
|---|---|
| macOS (Apple Silicon) | DMG from voicebox.sh/download/mac-arm — MLX/Metal acceleration |
| macOS (Intel) | DMG from voicebox.sh/download/mac-intel — 0.7 is the last Intel build; no OmniVoice |
| Windows | MSI from voicebox.sh/download/windows — CUDA backend auto-downloads in-app |
| Linux (x86_64) | AppImage (glibc ≥ 2.35) or .deb from GitHub releases — CUDA/ROCm backends download as native binaries |
| Docker | `docker compose up` from the repo |
| From source | Bun + Rust + Python 3.12 + Tauri prerequisites, then `just setup && just dev` |

Hardware: CPU works everywhere, just slower. A GPU (Apple Silicon, NVIDIA CUDA,
AMD ROCm) makes cloning/generation practical; small engines (Kokoro 82M,
LuxTTS ~1GB VRAM, 150x realtime on CPU) run fine without one. Model weights
download on first use per engine — budget disk space and first-run time.

## Cloning workflow

1. **Profiles → New profile.** Drag in 5–30 seconds of clean reference audio, or
   record in-app. Multi-sample profiles clone better.
2. Name it, add a description and language tag. Optionally attach default
   effects (pitch, reverb, compression…) and a personality (see below).
3. Type or paste the script (up to 50,000 chars; auto-chunked at sentence
   boundaries with crossfade), pick an engine, generate. Takes and effects
   versions keep provenance; export single generations as MP3/WAV, stories as
   chaptered M4B audiobooks.
4. **Stories editor** for multi-voice work: multi-track timeline, drag-and-drop
   clips, inline trimming — conversations, podcasts, narrated scenes.

**Consent:** Voicebox cannot verify who owns a sample — you are responsible for
having the right to clone every voice you use (your own, explicit permission, or
licensed material). Upstream's `RESPONSIBLE_USE.md` prohibits impersonation,
fraud and commercial use of someone's voice without the legal right, and asks
for AI disclosure where law/platform policy requires it. Cloning a client's or a
famous voice for a commercial video without permission is a legal problem, not
a technical one.

## Choosing an engine (licensing matters)

The app code is MIT, but **each model's weights carry their own licence** — that
is what governs the audio you generate. All engines below allow commercial use
**except OmniVoice**.

| Engine | Languages | Strengths | Weights licence |
|---|---|---|---|
| Qwen3-TTS (0.6B / 1.7B) | 10 | High-quality multilingual cloning, delivery instructions ("speak slowly", "whisper") | Apache-2.0 |
| Qwen CustomVoice | 10 | 9 preset voices, natural-language delivery control, no reference audio | Apache-2.0 |
| Qwen VoiceDesign | 10 | Builds a voice from a written description | Apache-2.0 |
| LuxTTS | English | Lightweight, 48kHz, fast on CPU | Apache-2.0 |
| Chatterbox Multilingual | 23 | Broadest language coverage (incl. Portuguese) | MIT |
| Chatterbox Turbo | English | Paralinguistic tags: `[laugh]`, `[sigh]`, `[whispering]`… (only engine that reads them; others read tags literally) | MIT |
| TADA (1B / 3B) | 10 | HumeAI model, 700s+ coherent long-form audio | Llama 3.2 Community (commercial OK under its terms) |
| Kokoro | 8 | 54 preset voices, tiny 82M model, fast CPU inference | Apache-2.0 |
| OmniVoice | 24 | Zero-shot cloning + attribute voice design — **opt-in** | **CC-BY-NC — NO commercial use** |

Rules of thumb:

- **Commercial video narration:** Qwen3-TTS or Chatterbox Multilingual for
  Portuguese; never OmniVoice output in client/commercial work.
- **No reference audio:** Qwen CustomVoice / VoiceDesign, or Kokoro presets.
- **Expressive English:** Chatterbox Turbo with tags.
- Check the licence badge in the app's Models page / engine picker before
  shipping — it mirrors the table above.

Note: distributed binaries bundle GPL-3.0 components (pedalboard, espeak-ng,
phonemizer, pykakasi) and are distributed under GPL-3.0; the source is MIT.
That affects redistributing the app, not the audio you generate with
commercially-licensed engines.

## Dictation & transcription

- Global hotkey (push-to-talk or toggle) transcribes into the focused text
  field; auto-paste is accessibility-verified on macOS (Windows/Linux paste
  parity is on the roadmap). Optional local-LLM cleanup removes fillers and
  false starts.
- STT engines: Whisper family (Base→Large, Turbo ~8x faster) and NVIDIA
  Parakeet TDT 0.6B v3 (25 European languages, CC-BY-4.0 — attribution
  required). Everything lands in the Captures tab with audio + transcript.

## Agent voice (MCP + API)

Voicebox runs a local REST API and MCP server at `http://127.0.0.1:17493`:

```bash
# Claude Code
claude mcp add --transport http voicebox \
  http://127.0.0.1:17493/mcp \
  --header "X-Voicebox-Client-Id: claude-code"
```

Four MCP tools: `voicebox_speak`, `voicebox_transcribe`,
`voicebox_list_captures`, `voicebox_list_profiles`. Pin a different voice per
client in Settings → MCP so you can tell which agent is talking; every
agent-initiated speak shows an on-screen pill (no silent background TTS).
Also: `POST /speak`, `POST /generate`, `POST /transcribe`, and an
OpenAI-compatible `POST /v1/audio/speech` (point any OpenAI TTS client at
`http://127.0.0.1:17493/v1`). Voice personalities can rewrite text in
character before TTS (`personality: true`), via the bundled Qwen3 LLM or your
own OpenAI-compatible endpoint.

**Security note:** the API is local (127.0.0.1) and 0.7 hardened it against DNS
rebinding and cross-site requests. If you expose it through a reverse proxy,
LAN hostname or Docker port mapping, read the Security section of the upstream
0.7.0 changelog first — anything that can reach the port can make your machine
speak and read your captures/profiles.

## When to use

- **Narration for launch/product videos** (pair with cinetic/motionmaxxing +
  ffmpeg): clone your own or a licensed voice once, generate unlimited takes
  locally instead of paying per character.
- **Podcasts, audiobooks, game dialogue:** stories editor + long-form engines.
- **Dictation** into any app, with local cleanup.
- **Giving an agent a voice** for task completions/questions via MCP.

## When NOT to use / vs neighbours in this collection

- **whisperx** is the opposite direction (speech → text with word timestamps
  for captions). Voicebox also transcribes, but for caption burn-in whisperx's
  forced alignment is the tool; Voicebox is for generating voice.
- **openverse-sfx** is music and sound effects with licensing handled — it does
  not generate speech. A full soundtrack = openverse-sfx + voicebox narration.
- **ElevenLabs (cloud)** still wins on zero-setup and raw quality ceiling, and
  needs no GPU. Voicebox wins on cost ($0), privacy, unlimited length and
  offline use — quality varies by engine, so test your language/voice pair
  before committing a client project.
- **OmniVoice** for anything commercial — CC-BY-NC weights. Pick another engine.
