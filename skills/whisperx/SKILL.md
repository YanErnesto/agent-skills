---
name: whisperx
description: 'Fast local speech recognition with word-level timestamps for captions. Use when the user needs accurate subtitles or TikTok-style word-by-word highlighted captions for a video (Reels/Shorts/TikTok), especially in Portuguese, without sending audio to any cloud service. Runs locally with faster-whisper; outputs SRT/VTT/JSON with per-word timing for caption burn-in (see the ffmpeg skill).'
---

# whisperx (local)

WhisperX is fast automatic speech recognition (up to ~70x realtime with `large-v2`) with **word-level timestamps** via wav2vec2 forced alignment, voice activity detection, and optional speaker diarization.

Source library: https://github.com/m-bain/whisperX (BSD-2-Clause, ~26,598 stars)

> Use the **local library**. Do not use the Pruna/Replicate cloud wrapper floating around in skill directories: it uploads your audio to Replicate, needs a paid `REPLICATE_API_TOKEN`, and costs money per call. Local WhisperX is free and your audio never leaves the machine.

## Install

```bash
pip install whisperx
# FFmpeg must be on PATH. CUDA 12.8 is optional; CPU works with int8.
```

## Basic use

```bash
# Word-level timestamps, highlighted words, VTT + SRT + JSON output
whisperx audio.wav --model large-v2 --highlight_words True --output_format all

# CPU-only (slower, no GPU needed)
whisperx audio.wav --model large-v2 --compute_type int8 --highlight_words True

# Brazilian Portuguese
whisperx audio.wav --model large-v2 --language pt --highlight_words True
```

Outputs: `.srt`, `.vtt` and `.json` with per-word `start`/`end` timestamps.

## Speaker diarization (optional)

Diarization (who spoke when) needs a Hugging Face token for the gated pyannote model:

```bash
whisperx audio.wav --model large-v2 --diarize --hf_token YOUR_HF_TOKEN
```

Only enable it when the video actually has multiple speakers.

## Caption workflow

1. Transcribe the video's audio with WhisperX (`--highlight_words True`).
2. Burn the captions into the video with the **ffmpeg skill** in this repo (`caption.py`, `--animate pop --karaoke` for word-by-word highlight).
3. For Portuguese Reels/Shorts, prefer `--model large-v2` (best accuracy) or `medium` if speed matters more than the last bit of accuracy.

## When NOT to use

- When you only need a rough transcript with no timing — plain `faster-whisper` is lighter.
- For sensitive audio you cannot process locally — but note local WhisperX is the private option; the cloud wrapper is the one to avoid.
