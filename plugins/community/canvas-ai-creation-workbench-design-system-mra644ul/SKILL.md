# Canvas AI Creation Workbench Design System

Reusable Open Design package for a web-based generative AI creation workspace centered on an infinite canvas.

## Product Overview

This design system is based on the project setup evidence in `context/source-context.md`. The product brief describes a canvas-centered generative AI workspace where users can create many kinds of AI outputs, drag them around, combine them, and use generated results as inputs for further creation. The setup references Lovart, Lovable, and Lib TV as adjacent products, so the system focuses on polished AI creation workflows, direct manipulation, tool execution, and media output management without copying any third-party brand.

The package supports app interfaces for canvas composition, prompt-driven generation, model/tool choice, asset reuse, agent assistance, run tracking, and selected-item inspection.

## Product Context

The source product is an ordinary-user creative workspace for AI-generated media and app-like creative outputs. Its core capabilities are evidenced by the setup brief and package files: canvas composition, generation nodes, prompt composing, model/tool selection, asset reuse, agent assistance, run tracking, and selected-item inspection. The package implements those capabilities through `DESIGN.md`, `colors_and_type.css`, focused `preview/*.html` cards, and the runnable `ui_kits/app/` example.

Primary surfaces supported by this package:

- Infinite creation canvas with draggable prompt, reference, tool, and output nodes.
- Generation composer with prompt input, model/tool selection, attachments, and action states.
- Asset/result browser for generated images, clips, scenes, characters, references, and variants.
- Inspector panel for selected node settings, lineage, prompt, outputs, costs, and reuse actions.
- Runs and agents surfaces for queued jobs, tool execution, status, and workflow progress.
- Project/workspace navigation for Home, Canvas, Assets, Runs, Tools, Agents, Workflows, Vendors, Plugins, and Settings.

## Source References

- `context/source-context.md` - canonical setup evidence and generation contract.
- `PROVENANCE.md` - evidence inventory, unavailable source assets, and generation boundary.
- `DESIGN.md` - canonical product and visual rules.

No GitHub repositories, local code folders, Figma files, brand assets, runtime icons, or font files were linked in the evidence. For that reason, this package intentionally does not include a root `build/` directory or preserved font binaries.

## Package Contents

- `index.html` - package review launcher linking the canonical docs, preview cards, and runnable UI kit.
- `DESIGN.md` - canonical system rules for product context, foundations, layout, components, motion, voice, and anti-patterns.
- `colors_and_type.css` - reusable tokens, type stacks, spacing, radii, status colors, and core utility classes.
- `SKILL.md` - agent-usable skill entry for future Open Design runs.
- `PROVENANCE.md` - source and evidence notes.
- `assets/README.md` - asset folder policy; no source assets were captured.
- `source_examples/README.md` - source example policy; no component snapshots were captured.
- `preview/` - focused review cards for tokens, components, spacing, and brand asset status.
- `ui_kits/app/` - runnable React/Babel app kit demonstrating the workspace shell and core modules.

## Preview Manifest

- `preview/colors-primary.html` - Inspect the core product palette, semantic status colors, and how accent usage should stay controlled. Demonstrates tokens from `colors_and_type.css`.
- `preview/colors-theme-light.html` - Inspect the light workspace canvas, panel hierarchy, selected node state, and generation composer treatment. Demonstrates canvas, panel, accent, and status tokens.
- `preview/colors-theme-dark.html` - Inspect graphite navigation chrome and inverse text treatment. Demonstrates dark shell tokens, active route styling, and compact app navigation.
- `preview/typography-specimens.html` - Inspect display, heading, body, metadata, and mono numeric specimens for product UI density. Demonstrates `--od-font-display`, `--od-font-body`, and `--od-font-mono`.
- `preview/spacing-tokens.html` - Inspect spacing scale usage across toolbar, composer, node list, and inspector blocks. Demonstrates `--od-space-*` tokens.
- `preview/spacing-radius.html` - Inspect radius rules for buttons, chips, nodes, panels, media previews, and modals. Demonstrates `--od-radius-*`.
- `preview/spacing-shadows.html` - Inspect restrained elevation for nodes, popovers, and selected/dragging states. Demonstrates `--od-shadow-node`, `--od-shadow-popover`, and focus treatment.
- `preview/components-buttons.html` - Inspect primary, secondary, ghost, destructive, disabled, and status-bearing controls. Demonstrates button classes and interaction states.
- `preview/components-inputs.html` - Inspect prompt composer, model selector, attachment row, validation, and queued generation state. Demonstrates inputs and composer patterns.
- `preview/components-canvas-nodes.html` - Inspect source-informed canvas node categories: prompt, image output, video output, reference, and tool run. Demonstrates node anatomy and status rules from `DESIGN.md`.
- `preview/brand-assets.html` - Inspect provenance-backed asset status. Since no source assets were provided, this card documents that absence and shows where future `assets/`, `build/`, and `fonts/` files should appear.

Keep this manifest synchronized whenever preview files are added, removed, or renamed.

## Reuse Workflow

1. Read `README.md`, `PROVENANCE.md`, and `DESIGN.md` before generating a new artifact.
2. Load `colors_and_type.css` in prototypes and previews before adding local styles.
3. Use `preview/` cards to inspect token behavior and component posture.
4. Use `ui_kits/app/` as the applied reference for app shell, rails, canvas, composer, inspector, and message/activity modules.
5. If new source assets or implementation snapshots become available, preserve them under `assets/`, `build/`, `fonts/`, or `source_examples/`, then update `PROVENANCE.md`, this README, `SKILL.md`, `preview/brand-assets.html`, and any affected previews.

## Design Notes

The system defaults to a professional creative-tool UI: graphite shell, light canvas, white panels, precise borders, compact controls, and restrained violet-blue AI accent. It is built for implementation-ready app prototypes, not landing pages. Future artifacts should expose real product controls and meaningful interaction states for generation, selection, filtering, copying, composing, and inspecting.

## Provenance

Formalized by Open Design from candidate 18a3186e-3b68-4422-abfa-98b0f07c6f56.
