# AGENTS.md — Jory project memory and working rules

## Project

Jory is a single-file, themeable dark-first AI companion prototype. It begins as a conversation and automatically materializes structured project cards from the conversation. Conversations own their workspace content; projects are explicit saves that can contain conversations and other content.

- **Entry point:** `index.html` (vanilla HTML/CSS/JS; no build step).
- **AI layer:** OpenRouter Chat Completions with a user-supplied API key (BYOK).
- **Default model:** `openai/gpt-4o-mini`; any OpenRouter model ID can be entered in the connect sheet.
- **Current version:** see `VERSION`.
- **Runtime data:** chat, chat docking, plan summaries, side chats, and attachment previews remain ephemeral in memory. Each project’s cards and layout autosave independently to local IndexedDB, along with the active project ID; nothing is sent to a Jory server. The optional encrypted API-key vault, non-secret model preference, assistant name, personality, app theme, appearance mode, tone intensity, chat mode and Harvest setting, card tones in project data, chat/project split ratio, shell layout, and full-width project preference may also persist. Attachments are sent only to OpenRouter with the current request.

## Repository roles

- `index.html` is the product. It contains the entire runtime application: markup, styles, and behavior.
- `AGENTS.md`, `README.md`, `DECISIONS.md`, `CHANGELOG.md`, and `VERSION` are developer-facing documentation and project memory. They explain how to develop, decide, version, and hand off the product; they are not runtime assets and are never loaded by the app.

## Repository state — handoff

- `README.md` is the project entry summary for humans and fresh agent sessions.
- `main` is the integrated line and tracks `origin/main`: the layout checkpoint, multimodal chat with crafted-card animation, the tabbed project library, the recursive spaces shell, menu stack, personalities, and import/persistence hardening.
- `feature/Projects` contains the project tabs, rename/save/delete, project library, `.kristy` import/export, start screen, motion polish, and drag-down targets. It is merged into `main`.
- `feature/Chat` contains multimodal chat attachments and crafted-card animation. It is merged into `main` through PR #3; local `main` is synchronized with `origin/main`.
- `feature/layout` is the layout checkpoint with the layout work, chat docking, card tray, and earlier handoff documentation.
- `features/Global` is parked on the layout checkpoint.
- Keep the integrated line mergeable and the working tree clean before handing off. Commits and pushes only when requested; never commit secrets.

## Project model

Jory keeps conversations and projects as separate stores. A conversation owns its messages and workspace content and stands on its own; starting a new chat creates or reuses an empty conversation, never a project. Projects are explicit saves of content and workspace settings: “New project” creates an empty project, and “Save as project” snapshots the active conversation’s workspace into a project that records the conversation it contains. Project tabs switch saved projects; opening a project shows its cards and filters the Conversations pane to the conversations it contains. Each conversation and project autosaves independently. The legacy single-workspace autosave migrates once into a conversation named “My project.”

## Output discipline

- Be token-conservative. Do not narrate routine tool use, restate the request, or recap unchanged context.
- Keep agentic meta feedback to the required minimum: a short line when starting a multi-step task and a compact final summary when it is done.
- For staged work, report summary bullets per stage rather than prose. Expand only for material findings, blockers, security issues, or explicit user requests for detail.
- Prefer file:line references and terse bullet lists. Do not repeat tool output.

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
- Chat is for questions, discussion, explanations, advice, and creative work. Structured brainstorming can become cards when the user asks for a starting draft.
- Project cards are for genuinely structured content: notes, checklists, tasks, comparisons, and images.
- The model writes normal Markdown. The client extractor (`extractPanelsFromMarkdown`, card renderers in `index.html`) turns headings, tables, and lists into cards; optional panel tags remain a precise override through `parseTags`. Keep the system prompt, extractor, and parser in sync.
- Projects are tabs in a persistent project bar. Tabs switch saved projects, rename on double-click or F2, and expose save, export, import, and delete through project actions. A project tab can be dragged onto the workspace delete bin, which asks for confirmation before deleting. Projects are optional; deleting the last project falls back to the active conversation. New and imported projects are additive.
- Supported panel tags: `<note>`, `<checklist>`, `<tasks>`, `<table>`, `<image>`. Plan mode additionally supports `<plan>`, which feeds the plan rail rather than a card. Keep the system prompt and parser in sync.
- Assistant Markdown renders in chat through the safe in-house renderer. Build DOM with `textContent`; never inject model HTML.
- A project’s workspace is a recursive split-pane tree. Leaves are panes; cards inside a pane are tabs. One card is visible per pane at a time. The internal layout state keeps `workspace` naming; user-facing copy says “project.”
- Cards must remain inline-editable, collapsible, expandable, deletable, animated, and movable between panes. Presets, docking, maximizing, and edge drops must never drop a card.
- All structural layout actions must be undoable and autosaved. Drag-and-drop must have keyboard parity through the Move dialog.
- Panes must retain a usable minimum size; dividers and junctions must support pointer drag, keyboard adjustment, double-click even, ARIA values, and focus rings.
- Preserve the dark-first premium visual language, the soft-tone palette system, responsive shell, and accessible keyboard behavior. Layout controls stay hidden until the project has content.
- Card title tabs and the card body share one background shade: the pane tab strip carries no separate overlay tint. Selected and hovered tabs keep their own chips for affordance.
- The app theme is one of twelve soft-tone palettes with dark and light variants, stored as `appearance.theme.v1` and `appearance.mode.v1` and applied by setting the shared color tokens on the document root. `appearance.intensity.v1` drives the saturation of the surfaces, accents, glows, and card tones: low values approach neutral, high values make each theme’s hue clearly visible. Ember in dark mode is the default. Theme, mode, and intensity changes preview live in Settings and persist only on Save; closing without saving restores the saved appearance. Themes change surfaces, accent, and ambient glows, never content, storage, or request behavior. All palettes must keep readable contrast.
- Every card may carry a per-card tone from the same palette list in `panel.tone`. A card tone overrides only that card’s accent tint; the empty value inherits the app theme, and the tone strength follows the global intensity. Card tones are sanitized on import, included in `.kristy` project data, and set from the card menu. Changing a tone is not an assistant revision and must not create a review highlight.
- The empty-state and first-screen experience must stay simple; layout chrome is progressive disclosure, not a permanent control panel.
- The root split that separates Chat from Workspace is resizable with a keyboard-accessible divider. Its ratio is a non-secret local preference; keep minimum widths. While the active project has no cards, chat takes the majority of the shell; once cards exist it settles to about one-third. Custom nested splits keep their own persisted ratios.
- Programmatic shell ratio changes between the empty and content modes animate; divider drags and the initial load stay immediate. Newly created cards lift in once with a staggered entrance, and structural re-renders must not replay entrance animations. Respect `prefers-reduced-motion`.
- The start-screen heading is “Hello,” with the copy “Are we exploring, creating, or focusing today?” Keep the empty-project chat dominant and the project pane usable.
- The assistant name defaults to Jory and is customizable in Settings → Assistant. Persist it as the non-secret local preference `companion.name.v1`, normalized to 1–24 characters and falling back to Jory when empty. The chat header displays it as “<Name> - Chat Assistant”. The name also drives the document title, hero name, chat aria label, composer hint, settings title and server hint, thinking label, OpenRouter `X-Title`, system-prompt identity, and empty-response error. The composer placeholder is always “Start a conversation…” and does not use the assistant name. Renaming must not migrate projects or rename storage, databases, or `.kristy` exports.
- The project workspace has a full-width default and a contained alternative. Expose the choice in the Layout popover and persist it as a non-secret local preference; it is not part of `.kristy`.
- The chat may be docked into the project as a transient “Chat” card and undocked back to the shell. Docking is undoable within the session but is not persisted; chat content never enters IndexedDB or `.kristy` exports.
- Minimizing a card removes it from its pane and places it in the bottom card tray. Minimized cards must not occupy a panel. Restore returns the card to the active pane (or a newly created pane) and activates its tab.
- Every card can be minimized independently from its pane. Keep per-card minimized state (`workspace.minimizedCards`) distinct from pane minimization (`workspace.docked`).

## Project layout invariants

- The outer shell is a recursive tree of four spaces: Chat, Conversations, Projects, and Workspace. A single click on a header or collapsed rail toggles that space; click-hold drags a header or rail to anchor the space left, right, above, or below another space. Left/right drops create full-height columns; top/bottom drops create rows spanning the target space’s width (the Workspace width when anchored to Workspace). Spaces remain in the tree and can be stacked or reordered while collapsed. Persist the split tree, collapsed state, and per-split ratios locally under `shell.tree.v1`; migrate the legacy order/mode/width keys once. The Drop Menu and Tray remain contextual overlays, not shell spaces.
- Projects is the project library pane: project search, new-project action, project menu, and a vertical project list. Workspace is the editable card surface: active workspace focus label, card count, undo/redo/restore, Layout, Clear, and the card layout/tray. Do not merge the two back into one pane.
- Every shell split has one divider between its two children. Dividers support pointer drag, keyboard arrows/Home/End/Enter, double-click reset, and ARIA values; hide a divider when either subtree is fully collapsed. Clamp ratios against the minimum size of each subtree. The root chat/workspace split carries the adaptive chat ratio.
- The chat panel exposes a Recent inputs popover backed by the last 20 user inputs. The Conversations pane lists searchable local conversation summaries and restores text-only transcripts into chat. Each conversation owns its workspace cards and layout; restoring a conversation loads that workspace. When a project is open, the Conversations pane is filtered to the conversations the project contains.
- Conversations persist their messages and workspace together. Restoring a conversation loads its own workspace; New chat presents an empty workspace by creating or reusing an empty conversation. Projects are separate explicit saves and may reference conversations via `conversationIds`; the conversation list shows the containing project name in its metadata.
- Chat exposes a message search that filters rendered messages and reports a count. The project bar exposes a search that filters project tabs and workspace card tabs by title.
- Projects can open from and save to the host OS file system with the File System Access API. Keep IndexedDB as the local library and fallback, link the file handle per project, and write autosaves only when read/write permission is already granted. Link a disk handle only after the imported project commits; a failed import must not link or overwrite the chosen file. Any non-chat card can be downloaded as Markdown from its card menu.
- Clear workspace saves the active conversation or project, saves the current conversation, starts a new empty conversation, and returns to Hello. It must not delete the old conversation or project.
- New chat sits beside the composer. It saves the active workspace, clears the session transcript, composer text, attachments, plan summary, and pending prompt, then restores the Hello launcher with an empty workspace by creating or reusing an empty conversation. It never creates a project. It must not delete conversation or project content, change the shell layout, or reset the chat mode or Harvest setting.
- The project workspace layout state is the source of truth: root split tree, pane map, docked pane IDs, maximized pane ID, and active pane ID. Cards are stored by ID and referenced from panes.
- Render panes and tabs from that state. Reuse existing card DOM nodes when re-rendering so typed content survives structural changes.
- Keep layout operations lossless: collect all referenced cards (including docked panes) before applying presets; verify the card set is unchanged.
- Use one pointer-drag implementation for tabs with five drop zones: left, right, top, bottom, and center. Show a preview in the target pane. Center adds a tab; edges split the target pane.
- When the workspace has no referenced cards, deal new cards into an appropriate layout: Focus for one, Duo for two, Studio for three, Quad for four or more. Deal round-robin, activate the pane that received the final card, and replace stale empty panes.
- When multiple visible panes already exist, distribute multiple new cards round-robin across them and activate the pane that received the final card. Do not create extra panes solely for chat-created cards.
- Dropping a tab in the workspace background outside all panes previews the nearest outer edge and creates a pane spanning the full width (top/bottom) or full height (left/right). The source pane is pruned if it becomes empty.
- While dragging a tab, show a bottom-center Minimize target and a lower-right Delete target. Dropping on Minimize uses the normal tray minimization path; dropping on Delete runs the shred animation and then the normal delete path, preserving undo. Keep both actions available from the card menu for keyboard users.
- While dragging a tab, also show a far-right vertical menu whose Maximize (top), Save (middle), and Delete (bottom) zones fill the available vertical height as a narrow, padded right-edge strip. It takes precedence over other drop targets, activates and maximizes the dragged card’s pane, saves the active project, and shreds/deletes with undo. Keep the keyboard equivalents in the card menu and project Save action.
- Manual cards use a guided Create flow: choose Table, Note, List, or Tasks, then Blank card or a typed topic that becomes the title. The flow is available from the empty state, the Layout popover, and empty panes. Manual cards use unique titles and skip the crafting sequence. Add column and Add row split the active pane into two equal panes and activate a new empty pane with an Add a card action; empty panes are valid layout state and persist through autosave and project files while the project has cards.
- Show a plus control on the rightmost and bottom-most layout borders while a project has cards. The right control adds a full-height column to the outer layout, and the bottom control adds a full-width row. Both are undoable, clear maximize, activate the new empty pane, and open the guided creator for it.
- Table cards support a persisted filter and ascending/descending/unsorted column sort. Filtering and sorting are a view over the stored rows; row deletion must map to the underlying row object, and structural table edits must schedule autosave.
- Keep the Move dialog as the keyboard equivalent of drag-and-drop. It must remain fully keyboard operable.
- Divider and junction drags update ratios live without rebuilding card DOM. Clamp ratios against a minimum pane size.
- A unified junction handle is used when both children of a split are perpendicular splits with matching ratios. It adjusts the shared crossing.
- Workspace junction handles cover every T where a divider ends at another divider, including nested splits meeting an ancestor boundary, plus matched four-pane crossings. Positions come from a geometric post-pass over the rendered tree, not only direct parent/child pairs. The four-space shell exposes junction handles at every T-intersection and at a matched four-space crossing. All handles support pointer drag, keyboard arrows, Enter/double-click even, and persisted ratios, and follow live ratio changes. Workspace handles update without rebuilding card DOM.
- Minimized panes become dock chips and retain their cards. Maximized panes hide the tree but never destroy it.
- Cards minimize independently by leaving the pane for the bottom card tray; they can be restored from a tray chip. The tray state is part of the layout, undo snapshots, autosave, and `.kristy` portability.
- Dragging a pane tab downward reveals Minimize and Delete targets at the bottom of the project pane. Minimize sends the card to the tray; Delete shreds the ghost and deletes the card with undo. These pointer targets must not remove the pane edge/center drops or the keyboard Move dialog.
- Layout undo snapshots the tree, pane assignments, minimized cards, and docked panes. Do not remove card content from memory when a card leaves the visible layout; restore it on undo.
- The docked chat is a transient card. Filter it out of project serialization and export, including when it is minimized to the tray, and restore the chat shell on reload/import.
- Autosave each project independently to IndexedDB and support `.kristy` export/import. Treat imported files as untrusted; validate and remap IDs before committing. Sanitize card fields per type before storage, and remove a failed import before it can become active.
- The project file format is `kristy.project` version 2 and the export extension is `.kristy`. The IndexedDB database is `kristy-projects` version 2, with a `conversations` store keyed by conversation ID, a `projects` store keyed by random project ID, and a `meta` store for the active owner type and ID. Conversation workspaces use the same `kristy.project` v2 shape internally. Conversations and projects are saved separately. The legacy `jory-projects` library is copied once into `kristy-projects` and left intact; legacy `jory-workspace` version 2 data is read once into a conversation named “My project” and left intact; legacy localStorage conversation summaries are migrated once into the `conversations` store. Legacy Jory `jory.project` version 2 and `jory.workspace` version 1 files remain importable. Importing creates a new project rather than replacing the active one.
- Project IDs must not be derived from the volatile layout ID counter; use `crypto.randomUUID()` with a timestamp/random fallback so a reload cannot reuse a stored key.
- Keep internal storage, database, and file-format identifiers compatible. User-facing branding defaults to Jory and is customizable; `kristy.*` keys, `kristy-projects`, the `conversations` and `projects` stores, `kristy.project` v2, and `.kristy` exports remain compatibility contracts. Legacy Jory database, preference, and export identifiers are read-only compatibility paths; do not reintroduce borrowed external project naming.

## AI and request rules

- The system prompt in `index.html` defines voice, content routing, panel formats, and output constraints. Read it before changing model behavior.
- Chat has two modes persisted as `chat.mode.v1`: Chat (default) and Plan. The active mode’s instruction and the Harvest instruction are appended to the system prompt.
- Harvest is persisted as `chat.harvest.v1` and applies in both modes. None adds nothing automatically and holds every panel back as a suggestion; Minimal applies only organized content (lists, tables, tasks, checklists) and offers prose as suggestions; Balanced applies organized content plus notes, explanations, and key insights; Everything also captures the remaining prose as a summary note. Explicit focused-card updates apply in every mode and Harvest setting.
- In Chat mode, the conversation is primary and Harvest controls automatic card creation. Suggestion chips and the bulk Add to workspace control remain available for anything held back. The legacy starter-prompt guarantee still creates a card except under None, where the user has explicitly opted out of automatic additions.
- In Plan mode, the model returns a `<plan>` block. The plan summary appears in a collapsible, bottom-resizable rail at the top of the chat, can be added to the project, or dragged onto the workspace. The plan is session-only and is not auto-added as a card. Other panels follow Harvest, and explicit focused-card updates still apply.
- Chat modes and Harvest expose hover tooltips describing their behavior and the four Harvest levels.
- Side chats run in a modal overlay with an independent system prompt and history, never enter the main transcript, and live in an always-present collapsible side bar inside the Chat pane. The bar lists every side chat, expands and collapses from its title, and keeps minimized chats. A side chat can be minimized, closed, or saved as a Conversation; historical conversations can be opened in a new side chat. Save and Minimize carry explanatory tooltips. Side chats and plan summaries are session-only.
- The six legacy starter prompts (“Plan my week,” “Organize my project,” “Take meeting notes,” “Plan a trip,” “Brainstorm ideas,” “Reflect”) remain in the system prompt and the client fallback: if a user types one, it must always create at least one card. They are no longer displayed on the start screen. Keep the system-prompt rule and the client fallback in `sendMessage` in sync.
- The Hello launcher fills the chat scroll with a top-third identity block (spark mark, “Hello,”, and the question), a centered mode row of seven pills (Create, Learn, Research, Work, Discover, Shop, Services), and the composer at the bottom with a New chat control. Hovering or tapping a mode opens a soft segmented radial starter wheel centered on the selected pill: prompt primers ending in an ellipsis seed the composer with the caret at the ellipsis and are not submitted; complete primers send immediately. Create exposes Table, Note, List, and Tasks and opens the guided card creator; Work exposes Open my projects and Start a new project as app actions. The wheel uses theme- and mode-aware translucent wedges, an accent hover/focus, a mode-aware dimmed backdrop, and a transparent hub that keeps the selected pill in place. Labels use a readable 12.5px size (11.5px compact). The wheel closes when the pointer travels beyond the outer ring, on outside click, and on Escape. Keyboard arrow/Home/End navigation and reduced motion apply. The six legacy starter prompts remain in the system prompt and fallback for typed use. New chat saves the active workspace, clears the session transcript and composer, restores the Hello launcher, and presents an empty workspace by creating or reusing an empty conversation without touching the old conversation’s cards or the shell layout.
- A far-left rail holds the menu stack: the hamburger menu, OpenRouter status/connect, Settings, Layout, Projects, and New chat. The hamburger opens the menu stack beside the rail; the rail shortcuts open their Settings section directly. The Connect sheet is OpenRouter-only. Settings is the non-OpenRouter hub with Assistant (name, personality), Appearance (theme, mode, intensity), Chat (mode, Harvest), Layout (full-width, presets, add column/row, layout tools, add a card), and Projects (new, save as project, rename, clear, open/save disk, export, import, delete) sub-items.
- Personalities are Balanced (default), Coach, Strategist, Muse, and Minimalist; persist the choice as `companion.personality.v1` and append its instruction to the system prompt. The personality selector lives in Settings → Assistant.
- The Workspace header exposes a visible Clear action that saves the active workspace, starts a new empty conversation, and returns to Hello.
- The starter-prompt fallback creates a card, not a canned chat reply; it must not mask a failed API call. Failures still surface the error path.
- Do not show raw panel markup in chat; parse it before rendering.
- Do not use stored canned responses as a silent fallback for a failed LLM call. Surface the error and offer connection settings.
- Keep conversation history in memory and bounded; do not add server-side memory or a database without a new decision.
- For broad or suggested prompts, the system prompt must request a complete, specific answer rather than a thin first draft. Do not make the first reply a clarifying question when a useful response is possible, and do not artificially shorten the chat.
- Chat attachments are client-side only. Images become `image_url` content parts with data URLs; text-based files become labeled text context. Keep limits and supported types in sync between UI, request building, README, and decisions.
- Structured requests such as flight searches, itineraries, comparisons, tables, and plans must create cards when Harvest applies them, and must always produce at least a suggestion card when Harvest holds them back. Keep the prompt examples in sync, and preserve the bounded client-side recovery fallback for responses that ignore the rule. Recovery must not turn ordinary conversation, creative writing, or chat-only answers into cards.
- The composer supports @ card mentions with autocomplete. The focused-card context is appended to the API user message, capped, and stored in session history. When an assistant panel title matches a focused card, update that card in place, snapshot the previous panel for a session-only per-card revert, and apply the review highlight to the changed card/tab. Manual edits accept the change and clear the pending revert.
- New and updated assistant cards carry a soft review highlight on the card, tab, tray chip, or dock chip. The highlight remains until the card is accepted. Another assistant response that modifies the workspace auto-accepts all previous highlights before applying new ones; a manual edit, revert, or removal accepts that card. Do not apply review highlights to manual cards, suggestion-chip promotions, imports, undo/redo, reloads, or project switches. Review state is session-only.
- Assistant replies about an @mentioned card must not auto-create commentary or meta panels. Only an explicit same-title panel updates the focused card; every other panel stays in chat as a suggestion chip that the user can click or drag into the project. Suggestion chips are session-only and are not serialized until promoted.
- Do not create cards that describe the assistant’s own actions or the workspace. Meta commentary belongs in chat by default.
- Render Markdown safely in chat; never show raw `###`/`**` markers as plain text and never inject model HTML.
- Markdown block extraction and optional tags both drive workspace creation. A future streaming implementation must hide tag syntax and preserve reliable extraction.
- Newly generated cards use the fresh-card animation path. Every card created by a chat response gets its own staggered landing pulse, not only the active card. Do not apply the sequence to imports, undo/redo, reloads, or workspace switches, and keep the global reduced-motion rule effective.
- The source-to-workspace flight is pointer-transparent, waits for the empty-state hero to collapse before measuring its origin, starts from the assistant avatar, and runs for two seconds. The first ghost starts immediately; each subsequent ghost follows 100 ms after the previous one. It runs only when the target tab is visible and is skipped for reduced motion. A transient “Crafting N cards” status and per-tab landing pulses make the sequence legible and follow the longer flight. Do not block card creation or layout rendering on the animation.
- When an assistant response adds or updates workspace cards, expand the Workspace space if it is collapsed so the deal is visible.
- Prefer non-streaming responses while tags drive project creation. A future streaming implementation must hide tag syntax and preserve reliable parsing.

## Security invariants

- Never commit, log, echo, or send an API key to the model. The key belongs only in the OpenRouter `Authorization` header.
- API key storage options:
  - memory by default;
  - optional tab-scoped `sessionStorage`;
  - optional encrypted `localStorage` vault using AES-GCM 256, PBKDF2-SHA256 (310,000 iterations), random salt/IV.
- Never store the passphrase or a plaintext key in persistent storage.
- Conversation and project content is autosaved locally in IndexedDB and included in exported `.kristy` files; it is not encrypted. Conversations live in the `conversations` store and projects in the `projects` store. Linked project files on disk are also unencrypted, and file handles may be stored in IndexedDB meta. Recent inputs persist in `recent.inputs.v1`; it is not encrypted. Do not put secrets in project cards or chat.
- Conversation archives and recent inputs store text only. Never write attachment data URLs or text-file contents into those keys, and never log them.
- Attachments are session-only. Never write image data URLs or text-file contents to IndexedDB or `.kristy`, and never log them. They may be sent only to OpenRouter as part of the current request.
- Attachment limits: 4 per message; 8 MB per image and 12 MB total images; 1 MB and 16,000 characters per text file; 24,000 characters of text files per message; at most four images are included across trimmed history. Reject SVG and unsupported types.
- The docked Chat card is transient and must be excluded from project autosave and export.
- Treat imported `.kristy` content as untrusted: validate its shape and per-type fields, remap IDs, and render values with `textContent`.
- Keep the CSP restrictive: connections only to OpenRouter, no third-party scripts, no external assets.
- Render untrusted content with `textContent`; do not introduce HTML injection. Markdown links must be HTTP(S); Markdown images must be HTTP(S) or base64 image data URLs.
- The connect sheet must keep the key masked by default and clear the input after saving or closing.
- Accept and document the residual client-side BYOK risk: compromised same-origin JavaScript can access the key. CSP and no-third-party-code reduce, but do not eliminate, this risk.

## Verification

- Extract and syntax-check the inline script with Node before finishing:
  - extract between `<script>` and `</script>`;
  - run `node --check` on the extracted JavaScript.
- Confirm `DECISIONS.md`, `CHANGELOG.md`, and `VERSION` agree with the current implementation.
- If a real browser is available, smoke-test: connect sheet, key save/unlock/forget, first-message pending flow, a chat-only prompt, a structured prompt that creates cards, and an API failure.
- Test the start screen and identity: the Hello heading and question copy, the spark mark beside it, the seven mode pills, the New chat reset, the default Jory name, saving a custom assistant name, the chat header showing “<Name> - Chat Assistant”, every branded surface updating, persistence across reload, clearing the preference restoring Jory, and the system prompt and `X-Title` using the custom name against a mocked OpenRouter endpoint.
- Test the Hello radial starters: hover and tap each mode; verify its primer list; click an ellipsis primer and confirm it seeds the composer with the caret at the ellipsis without sending; click a complete primer and confirm it sends to chat; confirm Create opens the guided card creator with the chosen type; confirm Work opens Projects or starts a new project; test arrow/Home/End navigation, Escape, outside-click, and moving beyond the outer ring to close, the fixed “Start a conversation…” placeholder, the larger labels in dark and light modes, and reduced motion.
- Test themes and card tones: switch all twelve themes, dark and light modes, and the intensity slider; confirm each theme tints its surfaces and that intensity 0 approaches neutral while 100 raises saturation across surfaces, accents, glows, and card tones; confirm live preview, that closing Settings without saving restores the saved appearance, and that Save persists `appearance.theme.v1`, `appearance.mode.v1`, and `appearance.intensity.v1`; set and clear a card tone from the card menu; confirm the tone persists through autosave, reload, and `.kristy` export/import and follows the intensity; confirm changing a tone does not create a review highlight.
- Test workspace and shell junctions: build a layout with nested T-intersections and a matched 2×2 cross; confirm a handle at every T for nested splits meeting an ancestor boundary, one unified four-pane handle, pointer drag and keyboard arrows adjust both ratios, Enter/double-click even, and ratios persist. Confirm collapsed subtrees hide shell handles.
- Test chat modes and Harvest: switch Chat and Plan and each Harvest level; confirm persistence and the correct mode/Harvest instructions in the request system prompt. Confirm None adds nothing automatically and offers held-back content as suggestions, Minimal applies organized content only and suggests prose, Balanced applies organized content and prose, and Everything also adds a prose summary card. In Plan mode confirm the `<plan>` rail, collapse/expand, bottom resize, Add to project, and plan drag/drop.
- Test side chats: confirm the side bar is always present and toggles from its title; open a new side chat, send a message, minimize into the bar, reopen from the list, save as a Conversation, close, and open a historical conversation in the side chat. Confirm the Save and Minimize tooltips and that side chats never appear in the main transcript or project data.
- Test the four-space recursive shell: single-click header/rail collapse and expand; click-hold header and rail drags; left/right full-height anchoring; top/bottom anchoring to the target width; expanded and collapsed reordering; menu anchoring relative to Workspace (or Chat for Workspace); divider pointer/keyboard/double-click; persisted split tree/collapse/ratios on reload; legacy order/mode/width migration; chat dock/undock; and mobile flat stacking.
- Test the far-left rail, menu stack, and Settings hub: rail placement and shortcuts, hamburger menu open/close, OpenRouter status and connection, each Settings sub-item, Assistant name and personality, Appearance preview/save/revert, Chat mode and Harvest, Layout presets and add column/row, Project actions, and persistence of every choice. Confirm the Connect sheet contains only OpenRouter fields.
- Test the Workspace header Clear action: save, archive, fresh-project creation, return to Hello, and retention of the old project in the library.
- Test search and disk projects: chat message search counts and clearing, project/card tab filtering, conversation summary search, Save to disk and Open from disk against a stubbed or real File System Access handle, linked autosave, card download, and the export/import fallback when the API is unavailable.
- Test conversation history and clear workspace: a summary appears after each turn, search filters titles and summaries, selecting a record restores its transcript and switches the workspace to that conversation’s cards, recent inputs refill the composer, and Clear workspace saves, archives, starts a new empty conversation, returns to Hello, and leaves the old conversation in the library.
- Test New chat workspace isolation: from a conversation with cards, New chat creates and activates an empty conversation and shows the Hello launcher; from an unused empty conversation it reuses that conversation; restoring an earlier conversation loads its own workspace; and New chat never creates a project.
- Test explicit projects: Save as project from a conversation creates a project tab containing that conversation and its workspace; opening the project shows its cards and filters Conversations to its `conversationIds`; New project creates an empty project without creating a conversation; deleting the last project falls back to the active conversation.
- For chat input, test picker, paste, and drag/drop attachments; image and text-file previews; removal; size/type/count rejection; attachment-only sends; the pending connect flow with attachments; user-message thumbnails and file chips; and the exact `text` plus `image_url` request parts against a mocked OpenRouter endpoint.
- For card crafting, verify freshly generated tabs and the active card receive the crafting classes and that imports, reloads, and workspace switches do not animate.
- For structured routing, test a rich Markdown trip response and confirm multiple note/table/checklist cards are extracted while the full Markdown answer remains in chat. Test a Markdown table, a general list, a packing list, a tagged response, and a creative response. Confirm raw HTML stays inert and the jump count matches.
- For card flight, confirm ghosts lift from the assistant avatar after the hero collapses, run for two seconds, start the first immediately and each subsequent card 100 ms later, fly to the target tabs, and are removed afterward; confirm the flight is skipped when the target is offscreen and with reduced motion.
- Confirm a collapsed Workspace expands when an assistant response adds or updates cards.
- Confirm new and updated assistant cards keep the soft review highlight until accepted; another assistant workspace modification clears previous highlights, and a manual edit, revert, or removal accepts an individual card.
- For card dealing, confirm empty-workspace responses create the expected Focus/Duo/Studio/Quad arrangement and that occupied workspaces distribute new cards across existing panes without adding panes.
- For drag destinations, confirm outer-edge drops create full-axis panes, tray drops minimize, trash drops shred and delete with Undo, drop targets disappear after drop/cancel, and reduced motion skips the shred animation.
- Confirm every card created by a response receives a landing pulse on its tab after the two-second ghost flight, including cards whose ghost flight is skipped on mobile, and that reduced motion disables the pulse.
- Confirm the “Crafting N cards” status appears with the real count, does not shift header controls, covers the two-second flight, and fades after the sequence.
- For layout work, also test: drag with all five zones, keyboard Move, each preset, divider drag/keyboard/double-click for both pane boundaries, junction drag/keyboard/double-click, tab activation/maximize, pane minimize/restore, undo/redo, autosave reload, and `.kristy` export/import at desktop and mobile widths.
- Also test the chat/project divider (drag/keyboard/double-click), chat dock/undock and its transient persistence behavior, per-card minimize to the tray and restore, migration of legacy collapsed cards, mobile docked chat, and the full-width/contained project toggle including reload persistence.
- Test the adaptive shell: an empty project uses the dominant chat split, adding a card moves chat to roughly one-third, removing the last card restores the start split, and switching between empty and populated projects updates the split.
- Test the start-to-project motion: the split eases rather than snaps, the empty state crossfades into the layout, newly created cards and tabs lift once and clean up, structural re-renders do not replay the lift, and reduced motion suppresses the transition and lift.
- Test drag-down targets: they appear on drag, highlight on hover, minimize to the tray, delete with undo, hide after release, and preserve the edge/center drops. Reduced motion skips the shred travel.
- Test the far-right drag menu: visibility before/during/after drag, Maximize/Save/Delete order and highlighting, maximize + restore, project-save toast, delete shredding with undo, and its precedence over overlapping drop targets.
- Test manual cards and layout splits: run the guided Create flow for each type from the empty state and Layout popover, create both blank and typed-topic cards, add cards to an empty pane, add a column and row from the popover, add a right column and bottom row from the edge controls, and confirm undo/autosave.
- Test table tools: filter rows, clear the filter, cycle ascending/descending/unsorted, delete a row and column while sorted/filtered, and reload to confirm persisted view state.
- Test @ mentions and assistant revisions: autocomplete insertion, focused context in the API request, in-place update by matching title/type, persistent tab/card review highlighting, revert of an update, removal of a new assistant card, clearing the pending revert after a manual edit, auto-accepting prior highlights on the next assistant workspace modification, and accepting a card by editing or reverting it. Confirm meta commentary about a focused card stays in chat as a suggestion chip, that clicking and dragging the chip add the card, and that explicit same-title panels still update automatically.
- Test the legacy starter prompts: each of the six typed prompts creates at least one card even when the model returns only chat text, while ordinary chat prompts still create no card.
- Test the project library: create, rename, switch, save, delete, drag a project tab to the delete bin and confirm, duplicate-name suffixing, per-project content isolation, active-project restore after reload, project-tab keyboard behavior, and deleting the last project.
- Test storage and portability: conversations and projects must be stored separately in the `conversations` and `projects` stores; a legacy `jory-projects` library must copy once into `kristy-projects` with the active project preserved; a legacy `jory-workspace` autosave must migrate once into a conversation named “My project”; legacy localStorage conversation summaries must migrate into the `conversations` store; `.kristy` export/import must round-trip; legacy `jory.project` v2 and `jory.workspace` v1 exports must import as new projects.
- Use a local HTTP server rather than `file://` when testing IndexedDB persistence and CSP behavior.
- If browser testing is unavailable, record that limitation in the changelog and decision log.
