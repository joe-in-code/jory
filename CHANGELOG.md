# Version Log

Jory uses semver-style versioning for a single-file prototype:

- **Patch** — fixes, copy changes, documentation, security hardening without new product capability.
- **Minor** — new user-facing capability or a meaningful architecture change before 1.0.
- **Major** — incompatible product, contract, or data changes; reserve for a production-ready reset.
- **0.x** — prototype series.

The newest entry appears first. Every iteration must add a dated entry and update `VERSION`. Version numbers 0.1.0 through 0.2.0 were assigned retroactively when the log was introduced; the work itself happened in the same build session on 2026-12-05.

**Current version:** `0.9.2`

---

## 0.9.2 — 2026-12-06 — Restored drag-down minimize and delete targets

**Type:** Patch

### Added
- Pane-tab drag now reveals a centered Minimize target and a right-aligned Delete target at the bottom of the project pane, offset above the card tray.
- Dropping on Minimize moves the card to the bottom tray; dropping on Delete plays a shred animation and deletes the card with undo.
- The targets highlight when hovered, take precedence over the pane’s drop zones, and hide on release or cancel.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium covered target visibility during drag, active-state highlighting, drag-to-minimize and tray restore, drag-to-delete with shred cleanup and toast, target hiding after drop, and the existing right-edge split and center-tab drops.
- Headless Chromium with `prefers-reduced-motion: reduce` deleted immediately without shred travel or a leftover ghost.

**Decisions:** D-056.

---

## 0.9.1 — 2026-12-06 — Smoother start-to-project transition and card lift

**Type:** Patch

### Changed
- The chat/project split now animates between the 68% start mode and the one-third content mode instead of snapping. Divider drags stay immediate, and the initial project load skips the animation.
- The workspace empty state now crossfades into the project layout when the first card arrives.
- Newly created cards and their pane tabs lift in with a staggered entrance, a short blur, and a soft shimmer. The lift runs only for new cards, not whenever the workspace re-renders.
- Reduced motion hides the empty state immediately, skips the card lift, and effectively removes the split transition.

### Fixed
- Removed the old card entrance animation that replayed on structural re-renders and was too subtle to read as a lift.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium sampled the split animating across roughly 580ms in both directions, the empty state fading before hiding, `cardLift` and `tabLift` running and cleaning up, the reverse transition after deleting the last card, and project switching without an intermediate bounce.
- Headless Chromium with `prefers-reduced-motion: reduce` confirmed the empty state hides immediately, the card lift does not run, and the split transition duration collapses to near zero.

**Decisions:** D-055.

---

## 0.9.0 — 2026-12-06 — Welcome-first start screen and guaranteed starter cards

**Type:** Minor

### Added
- Content-aware shell split: the chat pane takes the majority (default 68%) while the active project is empty, then settles to about one-third once the project has cards, and returns to the start split when the last card is removed.
- Deterministic fallback cards for the five start-screen prompts when a successful model reply contains no panels.

### Changed
- The start-screen heading is now “Welcome”; the document title is `Jory — Welcome`.
- The system prompt now requires the five starter prompts to produce at least one panel and forbids answering them with only a question or a request for details.
- The chat/project divider double-click now resets the split to the current mode’s default instead of an even split.
- The content split now defaults to one-third and uses a new persisted key; the start split has its own persisted key.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium at desktop width covered the welcome heading, the 68% empty-project split, the 34% split after cards, starter fallback card creation for a chat-only model reply, switching to a new empty project (split returns to 68%), a non-starter chat-only prompt creating no card, and restoring the card and split on switch-back.
- No new external dependencies; the CSP is unchanged.

### Known limitations
- The starter fallback creates an empty or templated card when the model supplies no structure; card content still depends on the model.
- The split change is desktop-only; the stacked mobile layout still ignores the ratio.
- The live OpenRouter path is not exercised by automated tests; the starter fallback was verified with a mocked completion.

**Decisions:** D-052 through D-054.

---

## 0.8.0 — 2026-12-05 — Projects with tabs and a project library

**Type:** Minor with a storage and file-format change in the 0.x prototype

### Added
- Project tabs in the workspace header: one tab per project, with click-to-switch, double-click or F2 rename, and a close control.
- New project action that creates an empty project without overwriting the current one.
- Project actions menu with Save project, Rename project, Export project, Import project, and Delete project.
- Explicit save with `Ctrl/Cmd+S`; autosave still runs on a short debounce and on page hide.
- Unique project names: new, imported, and renamed projects receive a numeric suffix when a name is already in use.
- Keyboard support for project tabs: arrow keys move between projects, F2 renames, and Shift+F10 or the Context Menu key opens project actions.
- A project library in IndexedDB: projects are stored by random project ID, with a persisted active project ID.
- One-time migration of the previous single-workspace autosave into a project named “My project”.

### Changed
- User-facing “workspace” language is now “project”: the header, hero, layout actions, exports, imports, toasts, and system prompt.
- Project exports use the `jory.project` format version 2 and include the project name. The `.jory` extension is unchanged.
- Importing a project now creates and activates a new project instead of replacing the current layout.
- Legacy Jory `jory.workspace` version 1 files remain importable and are normalized into the current project format.
- The project bar stays visible and scrolls horizontally on narrow screens; the layout popover is positioned below it.

### Persistence and privacy
- Each project autosaves independently in the `jory-projects` database. The legacy `jory-workspace` database is read once for migration and left intact.
- Project content, including imported projects, is stored locally and unencrypted. Chat history and chat docking remain session-only.
- Imported project files are treated as untrusted: shape, card types, and IDs are validated and remapped before rendering.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium at desktop width covered project creation, rename, duplicate-name suffixing, tab switching, project-specific card content, autosave and reload, active-project restore, project menu save, `.jory` export, modern import, legacy `jory.workspace` import, deletion, and the last-project guard.
- Switching away from and back to a project preserved independently edited card content.
- No new external dependencies; the CSP is unchanged.

### Known limitations
- Chat history is global to the session, not stored per project. Switching projects does not clear or branch the conversation.
- The model is not given the active project or its cards as context.
- Project tabs cannot be reordered or dragged.
- Project deletion is confirmed through a short-lived toast action rather than a modal.
- If IndexedDB is unavailable, the initial project works in memory but creating additional projects may fail.

**Decisions:** D-048 through D-051.

---

## 0.7.0 — 2026-12-05 — Jory-native workspace files

**Type:** Minor with a breaking file-format change in the 0.x prototype

### Changed
- Workspace exports now use the `jory.workspace` format version 1 and the `.jory` extension.
- The Layout popover action is now “Export workspace”; the import picker accepts `.jory` and JSON.
- IndexedDB storage now uses database version 2 and the `workspaces` store.
- Current README, changelog, decisions, and AGENTS use Jory-native workspace terminology.

### Added
- One-time IndexedDB migration copies values from any legacy stores into `workspaces`.
- The local loader accepts the legacy stored payload shape and rewrites it in the current format.
- Validation of imported `.jory` files against the current format/version.

### Removed
- Borrowed external project naming from the current source, UI, storage, and documentation.
- Support for importing legacy exported workspace files.

### Verified
- Inline JavaScript passes `node --check`.
- A simulated legacy IndexedDB workspace migrated into `workspaces` and rendered correctly.
- The migrated workspace autosaved as `jory.workspace` version 1.
- Export produced `jory-workspace.jory`; import round-tripped its card.
- No console errors.

### Known limitations
- Legacy exported workspace files cannot be imported; use a current `.jory` export.
- Legacy IndexedDB stores may remain unused in the browser after migration.
- `.jory` currently supports format version 1 only.

**Decisions:** D-047.

---

## 0.6.1 — 2026-12-05 — Repository handoff checkpoint

**Type:** Patch (repository and documentation)

### Added
- `README.md` with run instructions, current capabilities, security notes, branch map, known limitations, and the clean-start design question.
- Repository-state and open-question sections in `AGENTS.md`.

### Changed
- Checkpointed the layout, shell, chat docking, card tray, and full-width workspace work on `feature/layout`.
- Based the parked `feature/Chat`, `feature/Projects`, and `features/Global` branches on the layout checkpoint.
- Kept `main` at the pre-layout checkpoint; no push was performed.

### Runtime
- No application behavior changes in this release.

**Decisions:** D-046.

---

## 0.6.0 — 2026-12-05 — Minimized card tray

**Type:** Minor (layout behavior)

### Added
- A bottom card tray for minimized cards, separate from the minimized-pane dock rail.
- Tray chips with card type, title, and restore affordance.
- Persistence of minimized cards in the layout, undo snapshots, IndexedDB, and `.jory` files.
- Migration of legacy `collapsed: true` cards from panes into the tray on load.

### Changed
- Minimizing a card now removes it from its pane and leaves no placeholder in the workspace. A pane is pruned when its last card is minimized.
- Restoring a tray card adds it to the active pane (or a new pane) and activates its tab.
- Presets now collect minimized cards as well, redistribute them, and clear the tray.
- The docked Chat card can be minimized to the tray; it remains docked and transient until restored.
- Toasts shift above visible card/pane trays so they do not obscure tray chips.

### Persistence and privacy
- Normal minimized cards persist in the workspace and exported `.jory`.
- The transient Chat card is filtered from persistence and exports even when minimized.
- Chat content and chat docking remain session-only.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium tests covered minimize/restore, pane pruning when all cards are minimized, reload persistence, legacy collapsed-card migration, undo of minimize, preset redistribution out of the tray, export/import of minimized cards, and Chat minimize/restore/undock.
- No new external dependencies; the CSP remains unchanged.

### Known limitations
- Restoring from the tray targets the active pane, not the card's original pane.
- Minimized cards cannot be edited, renamed, or deleted until restored.
- A minimized Chat card remains in the docked workspace mode until restored and undocked.

**Decisions:** D-045.

---

## 0.5.0 — 2026-12-05 — Full-width workspace option

**Type:** Minor (layout preference and user-facing option)

### Added
- A “Full-width workspace” option in the Layout popover.
- Full-width workspace mode, which removes the 1240px centered cap and lets panes use the available workspace.
- Local persistence for the workspace width preference.

### Changed
- Full-width is the default workspace width, especially visible when chat is docked and the workspace spans the screen.
- Unchecking the option restores the original contained 1240px layout.
- The Layout popover scrolls when its content exceeds the viewport height.

### Persistence
- The workspace width preference is stored in `localStorage` as a non-secret UI preference and is not included in `.jory` exports.
- Chat docking and chat content remain session-only and excluded from workspace persistence.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium at 1876×952 confirmed the full-width default, the contained 1240px alternative, and persistence across reload.
- No new external dependencies; the CSP remains unchanged.

**Decisions:** D-044.

---

## 0.4.0 — 2026-12-05 — Shell resize, chat docking, and card minimize

**Type:** Minor (layout and shell capabilities)

### Added
- Resizable chat/workspace boundary with pointer drag, keyboard arrows, Home/End, and Enter/double-click even split.
- Minimum widths for chat and workspace, live ARIA separator values, and a persistent local split preference.
- Dock/Undock chat controls in the chat header and chat card menu.
- Docked Chat as a live card/tab in the workspace; the workspace expands to full width while chat is docked.
- Automatic pane maximize when docking chat into an existing pane narrower than 360px.
- Direct per-card Minimize/Restore control in the pane actions, alongside the existing menu action.
- Compact minimized-card placeholder with a Restore action.

### Changed
- The app shell uses a three-column desktop grid: chat, 8px resizer, workspace.
- The workspace border was replaced by the shell divider.
- The card menu labels “Collapse/Expand card” became “Minimize/Restore card”; the chat card shows “Undock chat” instead of “Delete card.”
- Docked chat participates in layout undo/redo, dragging, presets, minimization, and maximize within the session.

### Persistence and privacy
- The chat/workspace ratio persists in `localStorage` as a non-secret UI preference.
- The docked Chat card and chat content are excluded from IndexedDB autosave and `.jory` export. Reload/import returns chat to the shell.
- Workspace content remains locally autosaved and unencrypted; the API-key vault is unchanged.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium tests covered shell divider keyboard and pointer resize, ratio persistence, chat dock/undock from empty and populated workspaces, dock undo/redo, exported workspace chat exclusion, per-card minimize/restore, and mobile docked chat.
- No new external dependencies; the CSP remains unchanged.

### Known limitations
- Chat docking is session-scoped; reloading returns chat to the shell.
- Docking auto-maximizes only for existing panes narrower than 360px.
- The chat card counts toward the visible card total while docked.
- Per-card minimization is not part of layout undo history.
- The chat/workspace ratio is a local preference, not part of an exported workspace.

**Decisions:** D-040 through D-043.

---

## 0.3.0 — 2026-12-05 — Recursive workspace layout

**Type:** Minor (architecture and user-facing capability)

### Added
- Recursive split-pane workspace with cards as tabs inside panes.
- Five-zone tab drag-and-drop (left, right, top, bottom, center) with drop previews and a pointer drag ghost.
- Keyboard Move to… dialog for choosing a destination pane and placement.
- Five presets: Focus, Duo, Studio, Quad, and Columns. Presets redistribute every card, including docked cards, without loss.
- Divider controls with pointer drag, arrow keys, Shift for larger steps, Home/End, and double-click/Enter to even.
- Junction handles where dividers cross, including a unified four-pane handle that adjusts the shared crossing.
- Click-to-activate tabs, double-click maximize, right-click/Shift+F10 card menus, F2 rename, pane minimize to dock chips, and pane maximize/restore.
- Layout undo/redo with 30 snapshots and Ctrl/Cmd+Z, Shift+Ctrl/Cmd+Z, and Ctrl/Cmd+Y shortcuts.
- IndexedDB workspace autosave and `.jory` export/import, including ID remapping and validation.
- Toast feedback with Undo actions.
- ARIA tab, pane, separator, menu, and dialog semantics; focus traps; focus restoration; and reduced-motion handling for the new controls.

### Changed
- The workspace is no longer a vertical panel stack. The active pane receives new AI-created cards as tabs.
- Card titles are displayed and renamed through tabs; card actions live in the pane/tab menu.
- The workspace header gains undo, redo, restore, and Layout controls only when cards exist.
- The empty state gains a subtle “Import a saved workspace” link.
- Existing card content renderers and LLM tag parsing are reused inside the layout engine.

### Persistence and privacy
- Workspace layout and card content autosave locally in IndexedDB. Chat remains memory-only.
- Exported `.jory` files contain workspace content. Neither IndexedDB workspace data nor exports are encrypted; do not put secrets in cards.
- API-key storage remains unchanged: memory, optional tab-scoped session storage, or an AES-GCM encrypted device vault.
- No new external dependencies; the CSP remains unchanged.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium tests passed at 1440×960 and 390×844 for load/restore, presets, divider keyboard resize, junction keyboard adjustment, minimize/dock/restore, maximize/restore, context menu, Move dialog, tab drag-and-drop, delete/undo, undo/redo, content autosave reload, invalid import handling, and `.jory` export/import.
- A mocked OpenRouter response verified that conversational text stays in chat while tagged note and checklist content becomes cards in the active pane.
- The layout was tested against a seeded local workspace; no live OpenRouter request was made.

### Known limitations
- Narrow panes scroll internally; wide task/table content can require horizontal scrolling.
- Undo is layout-scoped: it does not undo text edits or tab activation.
- Tabs cannot be reordered within a pane; same-pane center drag/drop is a no-op.
- Restoring a docked pane appends it at the root rather than its original position.
- Workspace autosave is local, unencrypted browser storage.
- Chat history does not persist, and the model is not given restored workspace context.
- `.jory` import supports version 1 only.

**Decisions:** D-028 through D-039.

---

## 0.2.1 — 2026-12-05 — Persistent repository memory

**Type:** Patch (documentation and process)

### Added
- `DECISIONS.md` with the full decision history, index, statuses, and maintenance rules.
- `CHANGELOG.md` as the version log.
- `VERSION` as the current-version source of truth.
- `AGENTS.md` with mandatory iteration closeout rules for future agents.

### Changed
- Retroactively documented versions 0.1.0, 0.1.1, and 0.2.0 from the initial build session.
- Established the rule that every iteration updates the version, changelog, and decision log.

### Runtime
- No changes to `index.html` behavior in this release.

**Decisions:** D-026, D-027.

---

## 0.2.0 — 2026-12-05 — OpenRouter LLM companion and BYOK

**Type:** Minor (architecture and user-facing capability)

### Added
- OpenRouter Chat Completions integration at `https://openrouter.ai/api/v1/chat/completions`.
- BYOK connection sheet with API key, model ID, session persistence, encrypted persistence, unlock, and forget-key flows.
- Default model `openai/gpt-4o-mini`; any OpenRouter model ID can be entered.
- System prompt that routes conversational content to chat and structured content to workspace panels.
- Connection status in the chat header and a connect hint in the hero.
- Pending-prompt behavior: the first message is sent automatically after connecting or unlocking.
- Friendly OpenRouter error handling with a settings action, timeout, and failed-turn rollback from API history.
- In-memory, character-capped conversation history.
- Strict Content Security Policy and no-referrer policy.

### Changed
- The chat send path now uses the LLM instead of local simulated responses.
- Removed the local demo, intent-matching, poetry, and tag-message simulation code.
- The original no-network rule was narrowed to allow only OpenRouter.

### Security
- API key is held in memory by default, optionally in tab-scoped `sessionStorage`.
- Optional persistent key storage uses AES-GCM 256 with PBKDF2-SHA256 at 310,000 iterations, random salt/IV, and a user passphrase that is never stored.
- Key input is masked, clearable, never logged, and never sent to the model.
- Model and user output is rendered with `textContent`; image URLs are limited to HTTP(S).

### Known limitations
- No streaming; responses appear after the full completion.
- A client-side BYOK key remains exposed to compromised JavaScript despite CSP and the no-third-party-code policy.
- Model output must follow the panel tag contract; malformed markup may not render.
- Browser smoke-testing was unavailable in the build environment because Chromium was not installed.

**Decisions:** D-012 through D-025.

---

## 0.1.1 — 2026-12-05 — Direct creative responses

**Type:** Patch (prototype behavior)

### Changed
- Creative requests such as “write a poem about Jory” returned an actual poem instead of a generic follow-up.
- Poetry intent was checked before the structured-prompt demo router.
- Generic local replies were rewritten to answer more directly rather than only asking for clarification.

### Notes
- This local behavior was later superseded by the LLM integration in 0.2.0.

**Decisions:** D-011.

---

## 0.1.0 — 2026-12-05 — Initial Jory prototype

**Type:** Initial prototype

### Added
- Single-file `index.html` built with vanilla HTML, CSS, and JavaScript.
- Dark-only premium visual system with warm accent, serif display type, soft shadows, large radii, and restrained motion.
- Two-pane desktop layout and stacked mobile layout.
- Hero zero-state with “Jory,” “Start here.,” product description, and suggested prompts.
- Inviting empty workspace state.
- Note, Checklist, Tasks, Table, and Image panels with inline editing, collapse/expand, delete, and entry/removal animation.
- Nested checklist items with add, edit, check, collapse, and delete.
- Editable tasks table with status and priority controls.
- Editable table with add/delete rows and columns.
- Image panel with preview fallback, description, and notes.
- Initial local AI simulation, structured tag parser, and curated demo responses for camping, meeting notes, week planning, projects, and brainstorming.
- Responsive behavior, keyboard support, reduced motion support, and accessible labeling for core controls.

**Notes**
- The original prototype was fully offline and simulated all AI behavior.
- Versions 0.1.0 and 0.1.1 were assigned when the version log was introduced.

**Decisions:** D-001 through D-010.
