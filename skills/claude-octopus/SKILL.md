---
name: claude-octopus
description: Guide to Claude Octopus, a multi-model orchestration plugin for Claude Code — when to use it, how to install it from upstream, and what to know before enabling its hooks and external providers. Use when a task would benefit from several AI models researching, debating or reviewing in parallel with a consensus gate.
---

# Claude Octopus (guide)

This folder is an original guide, not the vendored plugin. Claude Octopus
([nyldn/claude-octopus](https://github.com/nyldn/claude-octopus), MIT) is a
Claude Code **plugin**, not a single skill: 56 `/octo:*` commands, 64 skills,
31 specialist personas, a ~8,600-line bash orchestration engine
(`scripts/orchestrate.sh` plus libraries), an MCP server and a standalone CLI.
Vendoring a slice without the engine would ship broken skills, so the engine
stays upstream and this guide explains how to adopt it deliberately.

## What it does

Every model has blind spots. Octopus runs one research, design or coding task
across several AI models and surfaces their disagreements through a **75%
consensus gate** before you ship. Workflows follow the Double Diamond
(Discover → Define → Develop → Deliver): `/octo:embrace` (full lifecycle),
`/octo:research`, `/octo:council`, `/octo:debate`, `/octo:tdd`,
`/octo:security`, `/octo:prd`, `/octo:design-ui-ux`, `/octo:factory`, and more.
It stays dormant until you type an explicit `/octo:*` command.

Providers: the Claude Code host plus twelve external integrations — Codex,
Antigravity CLI, Copilot, Qwen, Ollama, Perplexity, OpenRouter, OrcaRouter,
OpenCode, Cursor CLI, Grok, Kimi Code. It works with Claude alone; each added
provider lights up parallel research, adversarial debate and cross-model
review. Results land in `~/.claude-octopus/results/`, project state in `.octo/`.

## Install (upstream)

Requires Claude Code v2.1.14+, Node.js/npm for the MCP server. From a
terminal, outside a Claude Code session:

```bash
claude plugin marketplace add https://github.com/nyldn/plugins.git
claude plugin install octo@nyldn-plugins
```

Then run `/octo:setup` inside Claude Code to detect providers. Cursor consumes
it as an MCP server instead (clone the repo, install `mcp-server` deps).

## Before you enable it — read this

- **Hooks.** The plugin attaches 14+ lifecycle hooks to Claude Code
  (`SessionStart`, `PreToolUse`, `PostToolUse`, compaction, plan mode, and
  more) for context injection, budget gates and discipline checks. That is
  much deeper host integration than a skill folder. Review `hooks/` upstream
  before installing, and uninstall cleanly with `claude plugin uninstall octo`
  if it fights your workflow.
- **Your task leaves the machine.** Dispatching to external providers sends
  your prompts and relevant code/context to those providers under **your**
  accounts: subscription seats (Codex via ChatGPT, Copilot) or API keys you
  supply (e.g. `PERPLEXITY_API_KEY`, `OPENROUTER_API_KEY`). Never paste keys
  into chat or commits; expose only the credentials a workflow needs, and
  don't dispatch proprietary client code to a provider you wouldn't paste it
  into manually.
- **Cost multiplies.** A council/debate run bills every seat. The plugin has
  budget gates and cost reporting (`/octo:costs`) — set them before the first
  big run.
- **Overlap.** For single-model visual QA and browser work, `playwright-cli`
  and `webapp-testing` in this collection are lighter. Octopus earns its keep
  when disagreement between models is the point: architecture decisions,
  security review, research synthesis, adversarial code review.

Not affiliated with or endorsed by Anthropic, despite the name.
