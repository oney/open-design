---
name: canvas-ai-creation-workbench-design-system
description: Use this design system for web artifacts that model a canvas-centered generative AI creation workspace with draggable AI outputs, generation nodes, asset management, agents, tools, and inspectors.
user-invocable: true
---

# Canvas AI Creation Workbench Design System

This is a reusable Claude Design skill package. It includes What's inside, Source Context, When to use, How to use, and Design System Highlights grounded in source evidence.

## What's inside

- `README.md` - package guide, product context, source references, preview manifest, and reuse workflow.
- `index.html` - package review launcher for canonical docs, previews, and the runnable UI kit.
- `DESIGN.md` - canonical rules for visual foundations, layout, components, motion, voice, and anti-patterns.
- `colors_and_type.css` - reusable OKLCH color tokens, type stacks, spacing, radius, elevation, status roles, and core utility classes.
- `preview/` - focused review cards for colors, themes, typography, spacing, radius, shadows, controls, inputs, canvas nodes, and brand asset status.
- `assets/` - reserved for preserved brand assets; currently only documents that none were captured.
- `source_examples/` - reserved for high-signal source component examples; currently only documents that none were captured.
- `ui_kits/app/` - runnable React/Babel app kit demonstrating the product shell, sidebar, assistant/tool rail, canvas workspace, chat/activity area, composer, and inspector-style modules.

## Source Context

The package is based on `context/source-context.md`. The available evidence describes a web product for canvas-centered generative AI creation, where users generate different media outputs and drag or connect them across an infinite canvas. Adjacent inspirations include Lovart, Lovable, and Lib TV, treated as category references only.

No GitHub repositories, local source folders, Figma files, source fonts, logos, app icons, tray icons, or runtime build assets were linked. Do not invent preserved source assets. If new evidence is added, update `PROVENANCE.md`, `README.md`, `preview/brand-assets.html`, and this skill.

## When to use this skill

Use this skill when creating:

- Canvas-first AI creation products.
- AI media generation workspaces.
- Agent-native creative tools.
- Short-drama, storyboard, image, video, character, or scene generation interfaces.
- Product app screens involving generation nodes, asset browsers, inspectors, runs, tools, agents, or workflow rails.

Do not use it for generic SaaS landing pages unless the artifact specifically needs this product UI language.

## How to use

1. Read `README.md`, `DESIGN.md`, and `PROVENANCE.md`.
2. Load `colors_and_type.css` before writing local artifact styles.
3. Open `index.html` for the package review hub, then review relevant cards in `preview/` for token and component behavior.
4. Inspect `ui_kits/app/index.html` and `ui_kits/app/components/` before generating app prototypes.
5. Keep the canvas central. Use graphite navigation, white panels, crisp borders, violet-blue AI accent, semantic statuses, and compact product controls.
6. Build real interactions for generation, selection, filtering, composing, copying, drawers, tabs, model selection, and status changes when the screen includes those actions.
7. Avoid marketing-page structure, generic chat-only UI, fake metrics, emoji icon rows, and copied third-party visual identity.

## Design System Highlights

- Product category: web-based generative AI creation workbench.
- Visual posture: professional creative software, light canvas, dark app chrome, precise panels.
- Primary accent: violet-blue for AI actions, selected nodes, and active routes.
- Secondary/domain accent: cyan for media/output moments.
- Status language: mint success, amber warning, red danger, accent running.
- Component priorities: app shell, canvas nodes, composer, asset browser, inspector, runs, agents, and tool/model selectors.
- Typography: system display/body stacks with mono metadata and tabular numerics.
- Motion: subtle hover/selection transitions, generation pulse, reduced-motion support.

These highlights are grounded in the available source evidence in `context/source-context.md`; no repository-specific component code or binary brand assets were captured.
