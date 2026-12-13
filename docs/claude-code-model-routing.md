# Claude Code model routing: Sonnet works, Opus advises, Haiku scouts

A setup tip, not a skill. If you run Opus as the main model for everything, you
pay Opus prices for routine work. Claude Code officially supports splitting the
roles across the three model tiers in one session:

| Role | Model | Job |
|---|---|---|
| Main model | Sonnet | Writes the code, runs commands, drives every turn |
| Advisor | Opus | Consulted only at key moments: before committing to an approach, when an error keeps recurring, before declaring a task done |
| Subagents | Haiku | Small delegated jobs: searching files, mapping the repo, reading pages |

## Setup

1. Update Claude Code (`claude update`) — the advisor needs a recent version
   (v2.1.260+ for the `/advisor` command).
2. Make Sonnet the main model:

   ```text
   /model sonnet
   ```

3. Turn on Opus as the advisor:

   ```text
   /advisor opus
   ```

   This saves `advisorModel` to your user settings, so it persists across
   sessions. Alternatives: set `advisorModel` directly in a settings file, or
   launch one session with `claude --model sonnet --advisor opus`.
   Turn it off with `/advisor off`.
4. Put subagents on Haiku: in each subagent file (`.claude/agents/*.md` in the
   project, or `~/.claude/agents/` globally), set the model in the frontmatter:

   ```markdown
   ---
   name: scout
   description: Maps the repository before any edit. Read-only.
   model: haiku
   ---
   ```

## Rules and caveats

- The advisor must rank at or above the main model. Sonnet main + Opus advisor
  is an accepted pairing; Haiku can't act as an advisor.
- Claude decides when to consult the advisor — there is no setting to force or
  cap consultations, though you can ask in your prompt.
- `/advisor` pairs two models (main + advisor). Haiku subagents are a separate,
  ordinary configuration; the command does not enable them by itself.
- Subagents inherit the advisor and run the same pairing check against their
  own model.
- The advisor is marked **experimental** by Anthropic. If the official docs
  say something different from this note, the docs win:
  <https://code.claude.com/docs/en/advisor>

## Origin

Shared by [@felipetambara.ia](https://www.instagram.com/felipetambara.ia) in a
Dec 2026 reel ("comenta LIMITE"), verified against Anthropic's official Claude
Code advisor documentation before being recorded here.
