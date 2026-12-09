---
name: tweakpane
description: 'Compact dependency-free GUI pane library for live parameter tuning in the browser. Use when the user wants sliders, colour pickers or numeric inputs to tweak animation speed, colours, camera values or any demo parameter live instead of editing code and re-rendering — e.g. interactive product demos, portfolio pieces, configurators, or tuning a Remotion/Three.js scene. TypeScript-first, zero dependencies.'
---

# tweakpane

A compact GUI pane (successor to dat.GUI) for fine-tuning parameters and monitoring value changes live in the browser. No dependencies, TypeScript types included.

Source: https://github.com/cocopon/tweakpane (MIT, ~4,800 stars)

## Install

```bash
npm install tweakpane
```

ES modules from v4. Import and use:

```ts
import { Pane } from 'tweakpane';

const pane = new Pane();
const params = { speed: 1.0, color: '#ff0055', showGrid: true };

pane.addBinding(params, 'speed', { min: 0, max: 3, step: 0.1 });
pane.addBinding(params, 'color');
pane.addBinding(params, 'showGrid');
```

Read `params` inside your render loop — values update live as the user drags.

## What it offers

- Inputs: number sliders, text, boolean, colour, 2D/3D/4D points
- Read-only monitors for live values (FPS, frame time, computed values)
- Folders, tabs and buttons to organise controls
- Theming, JSON import/export of parameter sets
- Plugin system for custom inputs

## When to use

- **Motion tuning:** pair with Remotion, Three.js or plain canvas work — drag a slider to tune speed, easing, colour or camera instead of re-rendering.
- **Interactive demos:** GLY portfolio pieces or product configurators where a client tweaks parameters live.
- **Debugging animation:** monitor frame values while a scene plays.

## When NOT to use

- As a full UI framework — it is a debug/tuning pane, not a design system.
- In production customer-facing UI without styling it first — the default look is a developer tool.
