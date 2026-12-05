# AGENTS.md — Jory project memory and working rules

## Project

Jory is a single-file, dark-mode AI companion prototype. It begins as a conversation and automatically materializes structured workspace panels from the conversation.

- **Entry point:** `index.html` (vanilla HTML/CSS/JS; no build step).
- **AI layer:** OpenRouter Chat Completions with a user-supplied API key (BYOK).
- **Default model:** `openai/gpt-4o-mini`; any OpenRouter model ID can be entered in the connect sheet.
- **Current version:** see `VERSION`.
- **Runtime data:** chat and chat docking state remain ephemeral in memory. Workspace cards and their layout autosave to local IndexedDB and are not sent to a Jory server. The optional encrypted API-key vault, non-secret model preference, chat/workspace split ratio, and full-width workspace preference may also persist.

## Repository state — handoff

- `README.md` is the project entry summary for humans and fresh agent sessions.
- `feature/layout` is the current checkpoint. It contains the layout work, chat docking, card tray, and handoff documentation.
- `feature/Chat`, `feature/Projects`, and `features/Global` are parked on the layout checkpoint. They intentionally contain no feature work yet.
- `main` remains the pre-layout checkpoint.
- Keep the working tree clean before handing off. Commits and pushes only when requested; never commit secrets.

## Open architectural question

Starting clean while retaining saved workspaces should use a workspace library with workspaces keyed by ID, a last-active workspace ID, and a cold-start chooser (continue / start clean / library). “Start clean” must create a new workspace without overwriting old ones. This is not implemented; see `README.md`.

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
- Workspace panels are for genuinely structured content: notes, checklists, tasks, comparisons, and images.
- The model outputs panel tags; the client parser/renderer (`parseTags`, card renderers in `index.html`) remains the only path that creates cards.
- Supported panel tags: `<note>`, `<checklist>`, `<tasks>`, `<table>`, `<image>`. Keep the system prompt and parser in sync.
- The workspace is a recursive split-pane tree. Leaves are panes; cards inside a pane are tabs. One card is visible per pane at a time.
- Cards must remain inline-editable, collapsible, expandable, deletable, animated, and movable between panes. Presets, docking, maximizing, and edge drops must never drop a card.
- All structural layout actions must be undoable and autosaved. Drag-and-drop must have keyboard parity through the Move dialog.
- Panes must retain a usable minimum size; dividers and junctions must support pointer drag, keyboard adjustment, double-click even, ARIA values, and focus rings.
- Preserve the dark-only premium visual language, responsive shell, and accessible keyboard behavior. Layout controls stay hidden until the workspace has content.
- The empty-state and first-screen experience must stay simple; layout chrome is progressive disclosure, not a permanent control panel.
- The outer chat/workspace boundary is resizable with a keyboard-accessible divider. The ratio is a non-secret local preference; keep minimum widths for both panes.
- The workspace has a full-width default and a contained alternative. Expose the choice in the Layout popover and persist it as a non-secret local preference; it is not part of `.jory`.
- The chat may be docked into the workspace as a transient “Chat” card and undocked back to the shell. Docking is undoable within the session but is not persisted; chat content never enters IndexedDB or `.jory` exports.
- Minimizing a card removes it from its pane and places it in the bottom card tray. Minimized cards must not occupy a panel. Restore returns the card to the active pane (or a newly created pane) and activates its tab.
- Every card can be minimized independently from its pane. Keep per-card minimized state (`workspace.minimizedCards`) distinct from pane minimization (`workspace.docked`).

## Workspace layout invariants

- The layout state is the source of truth: root split tree, pane map, docked pane IDs, maximized pane ID, and active pane ID. Cards are stored by ID and referenced from panes.
- Render panes and tabs from that state. Reuse existing card DOM nodes when re-rendering so typed content survives structural changes.
- Keep layout operations lossless: collect all referenced cards (including docked panes) before applying presets; verify the card set is unchanged.
- Use one pointer-drag implementation for tabs with five drop zones: left, right, top, bottom, and center. Show a preview in the target pane. Center adds a tab; edges split the target pane.
- Keep the Move dialog as the keyboard equivalent of drag-and-drop. It must remain fully keyboard operable.
- Divider and junction drags update ratios live without rebuilding card DOM. Clamp ratios against a minimum pane size.
- A unified junction handle is used when both children of a split are perpendicular splits with matching ratios. It adjusts the shared crossing.
- Minimized panes become dock chips and retain their cards. Maximized panes hide the tree but never destroy it.
- Cards minimize independently by leaving the pane for the bottom card tray; they can be restored from a tray chip. The tray state is part of the layout, undo snapshots, autosave, and `.jory` portability.
- Layout undo snapshots the tree, pane assignments, minimized cards, and docked panes. Do not remove card content from memory when a card leaves the visible layout; restore it on undo.
- The docked chat is a transient card. Filter it out of workspace serialization and export, including when it is minimized to the tray, and restore the chat shell on reload/import. 
- Autosave the workspace to IndexedDB and support `.jory` export/import. Treat imported files as untrusted; validate and remap IDs before committing.
- The workspace file format is `jory.workspace` and the export extension is `.jory`. The IndexedDB store is `workspaces`; legacy local stores are migrated once during the database upgrade. Imported files must use the Jory format; older exported workspace files are not supported.
- Keep file, storage, and UI naming Jory-native. Do not reintroduce borrowed external project naming.

## AI and request rules

- The system prompt in `index.html` defines voice, content routing, panel formats, and output constraints. Read it before changing model behavior.
- Do not show raw panel markup in chat; parse it before rendering.
- Do not use stored canned responses as a silent fallback for a failed LLM call. Surface the error and offer connection settings.
- Keep conversation history in memory and bounded; do not add server-side memory or a database without a new decision.
- Prefer non-streaming responses while tags drive workspace creation. A future streaming implementation must hide tag syntax and preserve reliable parsing.

## Security invariants

- Never commit, log, echo, or send an API key to the model. The key belongs only in the OpenRouter `Authorization` header.
- API key storage options:
  - memory by default;
  - optional tab-scoped `sessionStorage`;
  - optional encrypted `localStorage` vault using AES-GCM 256, PBKDF2-SHA256 (310,000 iterations), random salt/IV.
- Never store the passphrase or a plaintext key in persistent storage.
- Workspace content is autosaved locally in IndexedDB and included in exported `.jory` files; it is not encrypted. Chat history stays in memory. Do not put secrets in workspace cards.
- The docked Chat card is transient and must be excluded from workspace autosave and export. 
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
- Also test the chat/workspace divider (drag/keyboard/double-click), chat dock/undock and its transient persistence behavior, per-card minimize to the tray and restore, migration of legacy collapsed cards, mobile docked chat, and the full-width/contained workspace toggle including reload persistence.
- Test the workspace storage upgrade: a legacy local workspace must migrate into `workspaces`, reload correctly, and be rewritten in the `jory.workspace` format. `.jory` export/import must round-trip.
- Use a local HTTP server rather than `file://` when testing IndexedDB persistence and CSP behavior.
- If browser testing is unavailable, record that limitation in the changelog and decision log.
