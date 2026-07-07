# App UI Kit

Runnable interface kit for the Canvas AI Creation Workbench design system.

## Structure

- `index.html` - browser entry point. Loads React, ReactDOM, Babel, `../../colors_and_type.css`, each component file, and mounts `window.App`.
- `components/App.jsx` - composed workspace shell with canvas, sidebar, assistant rail, activity/chat, inspector, and generation composer behavior.
- `components/Sidebar.jsx` - project/workspace navigation and primary app sections.
- `components/AssistantsList.jsx` - assistant/tool/model rail for choosing creation modes and active agent support.
- `components/ChatArea.jsx` - activity surface for agent messages, run updates, and selected node context.
- `components/MessageBubble.jsx` - reusable role/status message component.
- `components/InputBar.jsx` - editable generation composer with mode chips, validation, and submit callback.

## Usage Workflow

1. Open `ui_kits/app/index.html` in the Open Design preview or a local browser.
2. Inspect `components/App.jsx` first to understand composition and product state.
3. Reuse the component roles when creating new screens: do not collapse the workspace into a chat-only layout.
4. Load `../../colors_and_type.css` before adding custom styles so token names stay consistent.
5. Extend product modules with real canvas, asset, run, model, and inspector states as new evidence appears.

## Design Notes

The kit is derived from the setup brief rather than source repository snapshots. It demonstrates a realistic product surface for an ordinary-user AI creation workspace:

- Canvas remains central.
- Sidebar is graphite and compact.
- Generation actions use the violet-blue accent.
- Status chips use semantic running, ready, queued, and failed colors.
- Composer is editable and validates empty prompts.
- Selecting a canvas node changes inspector and activity context.

## Source Basis

Primary evidence: `../../context/source-context.md`. No source component files, runtime icons, logos, or fonts were captured, so this kit is a source-informed applied example rather than a copied implementation.
