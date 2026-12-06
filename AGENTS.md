# AGENTS.md — Jory project memory and working rules

## Project

Jory is a single-file, dark-mode AI companion prototype. It begins as a conversation and automatically materializes structured project cards from the conversation. Multiple projects are tabs in one local project library.

- **Entry point:** `index.html` (vanilla HTML/CSS/JS; no build step).
- **AI layer:** OpenRouter Chat Completions with a user-supplied API key (BYOK).
- **Default model:** `openai/gpt-4o-mini`; any OpenRouter model ID can be entered in the connect sheet.
- **Current version:** see `VERSION`.
- **Runtime data:** chat and chat docking state remain ephemeral in memory. Each project’s cards and layout autosave independently to local IndexedDB, along with the active project ID; nothing is sent to a Jory server. The optional encrypted API-key vault, non-secret model preference, chat/project split ratio, and full-width project preference may also persist.

## Repository state — handoff

- `README.md` is the project entry summary for humans and fresh agent sessions.
- `feature/Projects` is the current project branch. It contains the project tabs, rename/save/delete, project library, and `.jory` project import/export work built on the layout checkpoint.
- `feature/layout` is the layout checkpoint. It contains the layout work, chat docking, card tray, and earlier handoff documentation.
- `feature/Chat` and `features/Global` are parked on the layout checkpoint. They intentionally contain no feature work yet.
- `main` remains the pre-layout checkpoint.
- Keep the working tree clean before handing off. Commits and pushes only when requested; never commit secrets.

## Project model

The former clean-start question is resolved. Jory keeps a local project library: projects are keyed by random ID, the active project ID is persisted, and startup restores the last active project. Projects are tabs. “New project” creates an empty project without overwriting the current one; importing a project also creates a new tab. Each project autosaves independently. The legacy single-workspace autosave migrates once into “My project.” Chat history remains session-global and is not project-scoped.

## Persistent project memory — mandatory

Before changing Jory, read:

1. `DECISIONS.md` — the durable decision log.
2. `CHANGELOG.md` — the version log.
3. `VERSION` — the current version.

Every iteration must update this memory before it is considered complete:

1. **Add decision entries** to `DECISIONS.md` for every material product, design, engineering, security, or process decision. Use the next `D-XXX` ID.
2. **Add a dated entry** to the top of `CHANGELOG.md` describing what changed, including security changes and known limitations.
3. **Bump `VERSION`** according to the version policy below.
4. **Update the decision index** and `Last updated` date.
5. **Do not delete history.** If a prior decision changes, add a new decision that references the old one and mark the old entry `Superseded` or `Amended`.

A code change without matching log and version updates is incomplete.

## Version policy

Use semver-style versions:

- **Patch** (`0.2.1` → `0.2.2`): fixes, copy changes, documentation, refactors, security hardening without new capability.
- **Minor** (`0.2.1` → `0.3.0`): a new user-facing capability or meaningful architecture change before 1.0.
- **Major** (`1.0.0`): incompatible product, API, data, or storage changes, or a production-ready reset.
- **0.x** is the prototype series.
- Every iteration gets a version entry; do not leave an ambiguous “Unreleased” state at the end of a completed task.

## Architecture and product invariants

- Keep the app in one HTML file unless a new decision explicitly changes that.
- No frameworks, build system, CDN libraries, external fonts, analytics, or third-party scripts without an accepted decision and a CSP update.
- Conversation is the primary interface. The user should rarely or never create panels manually.
- Chat is for questions, discussion, brainstorming, explanations, advice, and creative work.
- Project cards are for genuinely structured content: notes, checklists, tasks, comparisons, and images.
- The model outputs panel tags; the client parser/renderer (`parseTags`, card renderers in `index.html`) remains the only path that creates cards.
- Projects are tabs in a persistent project bar. Tabs switch projects, rename on double-click or F2, and expose save, export, import, and delete through project actions. New and imported projects are additive. The last project cannot be deleted.
- Supported panel tags: `<note>`, `<checklist>`, `<tasks>`, `<table>`, `<image>`. Keep the system prompt and parser in sync.
- A project’s workspace is a recursive split-pane tree. Leaves are panes; cards inside a pane are tabs. One card is visible per pane at a time. The internal layout state keeps `workspace` naming; user-facing copy says “project.”
- Cards must remain inline-editable, collapsible, expandable, deletable, animated, and movable between panes. Presets, docking, maximizing, and edge drops must never drop a card.
- All structural layout actions must be undoable and autosaved. Drag-and-drop must have keyboard parity through the Move dialog.
- Panes must retain a usable minimum size; dividers and junctions must support pointer drag, keyboard adjustment, double-click even, ARIA values, and focus rings.
- Preserve the dark-only premium visual language, responsive shell, and accessible keyboard behavior. Layout controls stay hidden until the project has content.
- The empty-state and first-screen experience must stay simple; layout chrome is progressive disclosure, not a permanent control panel.
- The outer chat/project boundary is resizable with a keyboard-accessible divider. The ratio is a non-secret local preference; keep minimum widths for both panes. While the active project has no cards, chat takes the majority of the shell; once cards exist it settles to about one-third and the project takes the larger area.
- Programmatic shell ratio changes between the empty and content modes animate; divider drags and the initial load stay immediate. Newly created cards lift in once with a staggered entrance, and structural re-renders must not replay entrance animations. Respect `prefers-reduced-motion`.
- The start-screen heading is “Welcome.” Keep the empty-project chat dominant and the project pane usable.
- The project workspace has a full-width default and a contained alternative. Expose the choice in the Layout popover and persist it as a non-secret local preference; it is not part of `.jory`.
- The chat may be docked into the project as a transient “Chat” card and undocked back to the shell. Docking is undoable within the session but is not persisted; chat content never enters IndexedDB or `.jory` exports.
- Minimizing a card removes it from its pane and places it in the bottom card tray. Minimized cards must not occupy a panel. Restore returns the card to the active pane (or a newly created pane) and activates its tab.
- Every card can be minimized independently from its pane. Keep per-card minimized state (`workspace.minimizedCards`) distinct from pane minimization (`workspace.docked`).

## Project layout invariants

- The layout state is the source of truth: root split tree, pane map, docked pane IDs, maximized pane ID, and active pane ID. Cards are stored by ID and referenced from panes.
- Render panes and tabs from that state. Reuse existing card DOM nodes when re-rendering so typed content survives structural changes.
- Keep layout operations lossless: collect all referenced cards (including docked panes) before applying presets; verify the card set is unchanged.
- Use one pointer-drag implementation for tabs with five drop zones: left, right, top, bottom, and center. Show a preview in the target pane. Center adds a tab; edges split the target pane.
- Keep the Move dialog as the keyboard equivalent of drag-and-drop. It must remain fully keyboard operable.
- Divider and junction drags update ratios live without rebuilding card DOM. Clamp ratios against a minimum pane size.
- A unified junction handle is used when both children of a split are perpendicular splits with matching ratios. It adjusts the shared crossing.
- Minimized panes become dock chips and retain their cards. Maximized panes hide the tree but never destroy it.
- Cards minimize independently by leaving the pane for the bottom card tray; they can be restored from a tray chip. The tray state is part of the layout, undo snapshots, autosave, and `.jory` portability.
- Dragging a pane tab downward reveals Minimize and Delete targets at the bottom of the project pane. Minimize sends the card to the tray; Delete shreds the ghost and deletes the card with undo. These pointer targets must not remove the pane edge/center drops or the keyboard Move dialog.
- Layout undo snapshots the tree, pane assignments, minimized cards, and docked panes. Do not remove card content from memory when a card leaves the visible layout; restore it on undo.
- The docked chat is a transient card. Filter it out of project serialization and export, including when it is minimized to the tray, and restore the chat shell on reload/import.
- Autosave each project independently to IndexedDB and support `.jory` export/import. Treat imported files as untrusted; validate and remap IDs before committing.
- The project file format is `jory.project` version 2 and the export extension is `.jory`. The IndexedDB database is `jory-projects`, with a `projects` store keyed by random project ID and a `meta` store for the active project ID. Legacy `jory-workspace` version 2 data is read once into a “My project” project and left intact. Legacy Jory `jory.workspace` version 1 files remain importable. Importing creates a new project rather than replacing the active one.
- Project IDs must not be derived from the volatile layout ID counter; use `crypto.randomUUID()` with a timestamp/random fallback so a reload cannot reuse a stored key.
- Keep file, storage, and UI naming Jory-native. Do not reintroduce borrowed external project naming.

## AI and request rules

- The system prompt in `index.html` defines voice, content routing, panel formats, and output constraints. Read it before changing model behavior.
- The five start-screen prompts (“Plan my week,” “Organize a project,” “Take meeting notes,” “Plan a camping trip,” “Brainstorm ideas”) must always create at least one card. Keep the system-prompt rule and the client fallback in `sendMessage` in sync.
- The starter-prompt fallback creates a card, not a canned chat reply; it must not mask a failed API call. Failures still surface the error path.
- Do not show raw panel markup in chat; parse it before rendering.
- Do not use stored canned responses as a silent fallback for a failed LLM call. Surface the error and offer connection settings.
- Keep conversation history in memory and bounded; do not add server-side memory or a database without a new decision.
- Prefer non-streaming responses while tags drive project creation. A future streaming implementation must hide tag syntax and preserve reliable parsing.

## Security invariants

- Never commit, log, echo, or send an API key to the model. The key belongs only in the OpenRouter `Authorization` header.
- API key storage options:
  - memory by default;
  - optional tab-scoped `sessionStorage`;
  - optional encrypted `localStorage` vault using AES-GCM 256, PBKDF2-SHA256 (310,000 iterations), random salt/IV.
- Never store the passphrase or a plaintext key in persistent storage.
- Project content is autosaved locally in IndexedDB and included in exported `.jory` files; it is not encrypted. Chat history stays in memory. Do not put secrets in project cards.
- The docked Chat card is transient and must be excluded from project autosave and export.
- Treat imported `.jory` content as untrusted: validate its shape, remap IDs, and render values with `textContent`.
- Keep the CSP restrictive: connections only to OpenRouter, no third-party scripts, no external assets.
- Render untrusted content with `textContent`; do not introduce HTML injection. Image URLs must be HTTP(S).
- The connect sheet must keep the key masked by default and clear the input after saving or closing.
- Accept and document the residual client-side BYOK risk: compromised same-origin JavaScript can access the key. CSP and no-third-party-code reduce, but do not eliminate, this risk.

## Verification

- Extract and syntax-check the inline script with Node before finishing:
  - extract between `<script>` and `</script>`;
  - run `node --check` on the extracted JavaScript.
- Confirm `DECISIONS.md`, `CHANGELOG.md`, and `VERSION` agree with the current implementation.
- If a real browser is available, smoke-test: connect sheet, key save/unlock/forget, first-message pending flow, a chat-only prompt, a structured prompt that creates cards, and an API failure.
- For layout work, also test: drag with all five zones, keyboard Move, each preset, divider drag/keyboard/double-click, junction drag/keyboard/double-click, tab activation/maximize, pane minimize/restore, undo/redo, autosave reload, and `.jory` export/import at desktop and mobile widths.
- Also test the chat/project divider (drag/keyboard/double-click), chat dock/undock and its transient persistence behavior, per-card minimize to the tray and restore, migration of legacy collapsed cards, mobile docked chat, and the full-width/contained project toggle including reload persistence.
- Test the adaptive shell: an empty project uses the dominant chat split, adding a card moves chat to roughly one-third, removing the last card restores the start split, and switching between empty and populated projects updates the split.
- Test the start-to-project motion: the split eases rather than snaps, the empty state crossfades into the layout, newly created cards and tabs lift once and clean up, structural re-renders do not replay the lift, and reduced motion suppresses the transition and lift.
- Test drag-down targets: they appear on drag, highlight on hover, minimize to the tray, delete with undo, hide after release, and preserve the edge/center drops. Reduced motion skips the shred travel.
- Test the starter prompts: each of the five prompts creates at least one card even when the model returns only chat text, while ordinary chat prompts still create no card.
- Test the project library: create, rename, switch, save, delete, last-project guard, duplicate-name suffixing, per-project content isolation, active-project restore after reload, and project-tab keyboard behavior.
- Test storage and portability: a legacy `jory-workspace` autosave must migrate once into “My project” and be rewritten as `jory.project` v2; `.jory` export/import must round-trip; a legacy `jory.workspace` v1 export must import as a new project.
- Use a local HTTP server rather than `file://` when testing IndexedDB persistence and CSP behavior.
- If browser testing is unavailable, record that limitation in the changelog and decision log.
