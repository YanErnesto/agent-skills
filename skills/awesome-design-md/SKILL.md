---
name: awesome-design-md
description: 'Library of 134 DESIGN.md files reverse-engineering the design systems of well-known sites (Apple, Airbnb, Anthropic, Arc…). Use when building a site or landing page and you want a proven visual direction instead of inventing one: pick the DESIGN.md whose look fits the brief, copy it into the project, and have the agent build against its tokens (colours, typography, spacing, components). A reference library, not an installable tool — this folder is a usage guide.'
---

# awesome-design-md

A curated collection of `DESIGN.md` files: each one is a structured analysis of a real company's design system — colour tokens, typography scale, spacing, component specs and do/don't rules — written so an AI coding agent can build new pages in that visual language.

Source: https://github.com/VoltAgent/awesome-design-md (MIT, 134 DESIGN.md files)

The 134 files are **not vendored here** (they update upstream and would bloat this repo). Fetch the one you need from the source repo.

## How to use

1. Browse the catalogue at https://github.com/VoltAgent/awesome-design-md/tree/main/design-md — one folder per brand (`apple/`, `airbnb/`, `anthropic/`, `arc/`, …), each with a `DESIGN.md` and a `README.md` preview.
2. Pick by **look**, not by brand loyalty: photography-first gallery (Apple), warm marketplace (Airbnb), editorial AI lab (Anthropic), playful browser chrome (Arc). Match the mood of the brief.
3. Copy that single `DESIGN.md` into your project root (or `docs/design/`):

```bash
git clone --depth 1 https://github.com/VoltAgent/awesome-design-md.git
cp awesome-design-md/design-md/apple/DESIGN.md ./DESIGN.md
```

4. Point your agent at it before building: *"Build this landing page following DESIGN.md — use its colour and typography tokens exactly, adapt the content to our brand."*
5. **Adapt, don't impersonate:** swap the brand name, logo and copy for your own. The tokens and layout rules are the reusable part; shipping a page that looks like it *is* Apple/Airbnb is a trademark problem, not a design shortcut.

## What a DESIGN.md contains

- YAML frontmatter: `colors`, `typography`, `rounded`, `spacing` and per-component tokens (button, card, nav…) with exact hex values and sizes
- Prose sections: visual theme, colour roles, typography hierarchy, layout principles, elevation/shadows, responsive behaviour, do's and don'ts

## When to use

- Starting a landing page or site with no design system yet — a proven token set beats an agent improvising one.
- Giving a client 2–3 visual directions fast: build the same page against two different DESIGN.md files and compare.
- Pairing with `design-taste-frontend` (build quality) or `image-to-code` (image-first): the DESIGN.md supplies the direction, the other skill supplies the craft.

## When NOT to use

- When the client already has a brand/design system — use theirs.
- As a copy-paste of another company's identity (logo, name, imagery) — see step 5 above.
