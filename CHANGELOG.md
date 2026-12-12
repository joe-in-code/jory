# Version Log

Kristy uses semver-style versioning for a single-file prototype:

- **Patch** — fixes, copy changes, documentation, security hardening without new product capability.
- **Minor** — new user-facing capability or a meaningful architecture change before 1.0.
- **Major** — incompatible product, contract, or data changes; reserve for a production-ready reset.
- **0.x** — prototype series.

The newest entry appears first. Every iteration must add a dated entry and update `VERSION`. Version numbers 0.1.0 through 0.2.0 were assigned retroactively when the log was introduced; the work itself happened in the same build session on 2026-12-05.

The `feature/Chat` and `feature/Projects` lines developed in parallel before 0.11.0 and independently used some of the same version numbers. Entries below 0.11.0 are labeled with their line where numbers overlap; 0.11.0 is the first integrated version.

**Current version:** `0.30.0`

---

## 0.30.0 - 2026-12-12 - Conversation-owned workspaces and explicit projects

**Type:** Minor

### Added
- Conversations now own their workspace cards and layout. Conversation workspaces persist in a dedicated IndexedDB `conversations` store, separate from the `projects` store.
- “Save as project” snapshots the active conversation’s workspace into an explicit project that records the conversation in `conversationIds`.
- Opening a project shows its saved cards and filters the Conversations pane to the conversations the project contains.
- The active owner type and ID persist, so reload restores the active conversation or project.

### Changed
- New chat creates or reuses an empty conversation and never creates a project.
- Projects are explicit saves only. “New project” creates an empty project without creating a conversation.
- Project tabs represent saved projects; no project tab is active while a conversation is active.
- Deleting the last project falls back to the active conversation; the last-project guard is removed.
- Clear workspace saves the active workspace, starts a new empty conversation, and returns to Hello without reloading.
- Legacy localStorage conversation summaries and the legacy single-workspace autosave migrate into the `conversations` store.

### Verified
- `node --check` passes on the extracted inline script.
- Headless Edge verified a fresh load with one empty conversation and no projects, conversation card persistence across reload, New chat creating a second empty conversation, Save as project creating a project containing the conversation, project opening and conversation filtering, last-project deletion falling back to the conversation, explicit New project creating no conversation, and separate IndexedDB stores.

### Known limitations
- Chat history remains session-global; switching projects does not clear or branch the chat.
- Save as project creates a new snapshot each time. Later conversation edits do not update existing projects.
- Project tabs still cannot be reordered.

**Decisions:** D-121 (supersedes D-120).

---

## 0.29.0 - 2026-12-12 - Conversation-linked workspaces and empty New chat

**Type:** Minor

### Added
- Conversation records now store the project they were last active in. Restoring a conversation activates that project, so the workspace shows the cards related to the selected conversation.
- The conversation list metadata shows the linked project name.
- A conversation whose project was deleted gets a fresh empty project named after the conversation and is relinked automatically.

### Changed
- New chat now presents an empty workspace. When the current project has cards or is linked to an archived conversation, New chat creates and activates a fresh empty project; an unused empty project is reused.
- Legacy conversations without a project link adopt the active project on first restore.

### Verified
- `node --check` passes on the extracted inline script.
- Headless Edge verified two projects with distinct cards, restoring each conversation switched the workspace to its linked project and card, New chat created and activated an empty project with the Hello launcher, an unused empty project was reused, and an orphaned conversation created a fresh empty project named after it.

### Known limitations
- Chat history remains session-global; the conversation record links chat to a project, but switching projects without restoring a conversation does not change the chat.
- New chat can add a project tab when the current workspace is in use; the old project and its cards remain in the library.

**Decisions:** D-120 (amends D-118).

---

## 0.28.0 - 2026-12-09 - Theme-aware radial and project drag-delete

**Type:** Minor

### Added
- Project tabs can be dragged onto the workspace delete bin. The bin labels itself “Delete project”, asks for confirmation, and preserves the last-project guard.
- The Hello radial wheel now follows the active theme and dark/light mode: wedge fills use theme panel tokens, the active wedge uses the theme accent, and the backdrop uses a mode-aware scrim.

### Changed
- The radial closes when the pointer travels beyond the outer ring, in addition to outside click and Escape.
- Radial labels increased to 12.5px (11.5px compact) for readability.
- The start-screen question is now “Are we exploring, creating, or focusing today?”

### Verified
- `node --check` passes on the extracted inline script.
- Headless Edge verified dark and light radial colors, 12.5px labels, outer-ring dismissal, the lower-case question, and dragging a project tab to the delete bin with confirmation, a 2→1 project count, and the active project preserved.

### Known limitations
- Project drag supports the delete bin only; project tabs still cannot be reordered.
- Project deletion still asks for confirmation rather than deleting immediately on drop.

**Decisions:** D-119.

---

## 0.27.0 - 2026-12-09 - Far-left menu rail and Settings hub

**Type:** Minor

### Added
- A fixed far-left rail now holds the menu stack: hamburger, OpenRouter status/connect, Settings, Layout, Projects, and New chat. The hamburger opens the menu stack beside the rail, and the rail shortcuts open their destination directly.
- A Settings hub for every non-OpenRouter preference with Assistant, Appearance, Chat, Layout, and Projects sub-items. Layout exposes full-width, presets, add column/row, layout tools, and add a card; Projects exposes new, save, rename, clear, disk open/save, export, import, and delete.
- Assistant name in Settings → Assistant, displayed at the top of the chat as “<Name> - Chat Assistant”.

### Changed
- The Connect sheet is now OpenRouter-only: API key, model, session/encrypted storage, unlock, and forget. Appearance and the assistant name moved to Settings.
- Personality moved from the menu stack into Settings → Assistant; theme, mode, and intensity moved into Settings → Appearance; chat mode and Harvest are mirrored in Settings → Chat.
- All user-facing “Companion name” copy is now “Assistant name”. The `companion.name.v1` storage key is unchanged for compatibility.
- The far-left rail reduces shell width by 56px on desktop and 48px on narrow screens.

### Verified
- `node --check` passes on the extracted inline script.
- Headless Edge covered the rail, menu stack, OpenRouter-only Connect sheet, all five Settings sections, assistant-name persistence and header text, appearance preview/cancel, layout presets and add-column from Settings, and new-project creation from Settings, with a clean console.

### Known limitations
- Personality, chat mode, Harvest, layout, and project actions apply immediately; only appearance previews until Save. Cancel restores appearance but not those immediate settings.
- Browser coverage used Edge rather than Chrome; the app’s CSP and IndexedDB paths were exercised on localhost.

**Decisions:** D-118.

---

## 0.26.0 - 2026-12-09 - Harvest None and shade-matched card titles

**Type:** Minor

### Added
- Harvest now has a fourth level, None, stored as `chat.harvest.v1`. None adds nothing to the workspace automatically and holds every extracted or tagged panel back as a suggestion chip; the starter-prompt fallback is suppressed under None. Explicit focused-card updates still apply, and manual Add to workspace remains available.
- Harvest tooltips now use the requested descriptions: None adds nothing automatically, Minimal adds lists, tables, tasks, checklists, and other organized content, Balanced adds organized content plus notes, explanations, and key insights, and Everything adds the whole response.

### Changed
- The pane tab strip no longer paints a separate ink overlay, so card title bars share the same background shade as the card body. Selected and hovered tabs keep their own chips.
- Legacy `chat.collabRange.v1` `none` now migrates to the None level instead of Minimal.

### Verified
- `node --check` passes on the extracted inline script.
- Harvest routing, persistence, the starter-prompt gate, and the four tooltips were checked in the source; browser smoke-testing was unavailable in this environment.

### Known limitations
- None relies on the model and Markdown extractor still producing structured content for suggestion chips; a purely conversational response yields no chips, which is intended.
- Card titles and the card body share a background, but the selected tab remains a distinct selection chip.

**Decisions:** D-117 (amends D-114).

---

## 0.25.1 - 2026-12-09 - Theme saturation and visible variation

**Type:** Patch

### Fixed
- Themes no longer share near-neutral surfaces. Backgrounds, soft backgrounds, panels, raised panels, gradients, accents, glows, and card tones are now derived from each theme’s accent hue in HSL, so Ember, Sage, Ocean, Rose, Honey, Teal, Violet, and the rest read as distinct palettes in both dark and light modes.
- The Color intensity slider now drives saturation across those shades: 0 approaches neutral, the default 60 gives a soft tint, and 100 makes the hue clearly visible. Card-tone accents also follow the same saturation level.
- Light and dark surfaces keep their mode-specific lightness anchors and text contrast. Graphite remains near-neutral through a chroma factor.

### Verified
- `node --check` passes.
- Headless Chromium measured distinct `--bg`, `--panel`, and `--accent` values for all twelve themes at intensity 100; Sage at 0 versus 100 changed from near-neutral `#0b0c0b` to green-tinted `#0a0e09`, with accent saturation rising and the tone tint moving from 0% to 12%.
- Headless Chromium confirmed tinted light surfaces for Ember, Sage, Ocean, Rose, and Graphite, readable text, and a clean console.

### Known limitations
- Color intensity is a saturation control, not a theme picker; low values intentionally mute all shades toward neutral.
- Light palettes still use the same twelve accents and mode anchors; only their hue and saturation vary.

**Decisions:** D-116 (amends D-112).

---

## 0.25.0 - 2026-12-09 - Appearance preview, complete junctions, Harvest, and the side bar

**Type:** Minor

### Added
- Dark and light variants for all twelve soft-tone themes, persisted as `appearance.mode.v1`.
- A 0–100 tone intensity slider persisted as `appearance.intensity.v1`; it scales theme tint, ambient glows, accent-soft alpha, and every card tone.
- Live appearance preview in Settings: theme, mode, and intensity apply immediately but persist only on Save; closing without saving restores the saved appearance.
- Workspace junction handles from a geometric post-pass at every T divider endpoint, including nested splits meeting an ancestor boundary, while keeping one unified handle at matched four-pane crossings.
- Harvest (`chat.harvest.v1`) with Minimal, Balanced, and Everything, applied in both Chat and Plan modes, with hover descriptions.
- An always-present collapsible side bar inside Chat that lists every side chat and toggles from its title.
- Save and Minimize tooltips in the side-chat overlay; Minimize returns the chat to the bar and expands it.

### Changed
- Removed Collaborate and the None/Low/Medium/High range picker. Legacy collaboration settings migrate to Harvest values, and a stored Collaborate mode migrates to Chat.
- Chat and Plan now both route assistant panels through Harvest; explicit focused-card updates still apply in every setting.
- Theme and card-tone accents are mode-aware; light mode uses dark ink for borders, hovers, and overlays.
- The side bar is a real Chat-pane column instead of a floating strip. Expanded mode hides secondary chat header actions so the header does not overlap the bar.

### Fixed
- Missing workspace sizing handles at nested T-intersections (the red-circled intersections in the report) now receive handles at their exact intersection points.
- Light mode text contrast for assistant messages, note bodies, table/task cells, and secondary content.
- The side chat list and active title update while a side chat grows; conversation rows keep their side-chat control inside the pane.

### Verified
- `node --check` passes.
- Headless Chromium covered theme/mode/intensity preview and revert, Save persistence and reload, all twelve themes, light-mode contrast, mode-aware card tones, nested workspace T handles with drag, unified four-pane handling, Harvest Minimal/Balanced/Everything routing, the always-present side bar with tooltips, and a clean console.

### Known limitations
- Light palettes share a warm neutral surface base and vary by accent; there is no automatic system-theme switch.
- Appearance changes are discarded if Settings is closed without saving.
- Harvest Minimal holds prose as suggestions; Balanced applies structured and prose cards; Everything also adds a summary note.
- The side bar is collapsed by default and its expanded state is session-only; the overlay has no attachments or full focus trap.
- Shell junction handles remain disabled while chat is docked and on mobile.

**Decisions:** D-112 through D-115.

---

## 0.24.0 - 2026-12-08 - Themes, shell junctions, chat modes, plan rail, and side chats

**Type:** Minor

### Added
- Twelve soft-tone global themes with a Settings selector, shared color tokens, and `appearance.theme.v1` persistence. Ember remains the dark-first default.
- Per-card color tones from the same palette list, stored as `panel.tone` in project state and sanitized through import/export.
- Junction handles at every four-space shell T-intersection and at matched 2×2 crossings, with pointer drag, keyboard arrows, Enter/double-click even, and persisted ratios.
- Chat, Plan, and Collaborate modes persisted as `chat.mode.v1`, with mode instructions appended to the request system prompt.
- Chat mode suggestion chips with per-card and bulk Add to workspace actions.
- Plan mode with a `<plan>` rail at the top of chat, collapse/expand, a bottom resize handle, Add to project, and drag-to-workspace.
- Collaborate mode with a None/Low/Medium/High content-building range persisted as `chat.collabRange.v1`.
- Side chats in a modal overlay with independent context, minimize-to-rail chips, reopen, save as a Conversation, and open-from-history.

### Changed
- The header now shows a Side chat control; the composer toolbar hosts the Chat/Plan/Collaborate switch and the collaboration range.
- The Conversations list exposes an Open in side chat action per row.
- Chat and Plan modes keep ordinary assistant structure out of the workspace until the user promotes it, except focused-card updates, collaboration ranges, and the legacy starter-prompt guarantee.
- The system prompt, parser, and card extraction now understand the `<plan>` block and the mode/range instructions.
- The four-space shell junction state follows live ratio changes and hides when either side is collapsed.

### Fixed
- Conversations rows keep their absolute side-chat control inside the conversation pane; the row is now a real flex box instead of `display: contents`.
- Plan-only responses no longer leave an empty assistant bubble, and restored conversations no longer show raw `<plan>` markup.

### Verified
- `node --check` passes on the inline script.
- Headless Chromium covered theme switching and persistence, card-tone selection and reload, shell T and unified-cross junction drag with persistence, mode switching and prompt contents, plan rail add/toggle/resize/drag, Collaboration None/Low/High application, side-chat send/minimize/reopen/save, and historical conversation side chats with no console errors.

### Known limitations
- Chat mode requires explicit promotion for ordinary cards; legacy starter prompts remain the auto-create exception.
- Plan summaries and side chats are session-only. A `<plan>` block received outside Plan mode is retained for the next Plan view rather than shown as a card.
- The side-chat overlay is a simple modal without attachments or a full focus trap and uses the active model and token limit.
- Themes are dark-first soft-tone palettes; there is no light theme. Card tones tint the accent surface, not the card type color.
- Shell junction handles are disabled while chat is docked and on mobile, matching divider behavior.

**Decisions:** D-107 through D-111.

---

## 0.23.3 - 2026-12-08 - Product and documentation repository roles

**Type:** Patch

### Changed
- AGENTS.md now states that `index.html` is the product and the entire runtime application, while `AGENTS.md`, `README.md`, `DECISIONS.md`, `CHANGELOG.md`, and `VERSION` are developer-facing documentation and project memory that the app never loads.
- README.md repeats the same repository-role boundary in its repository memory section.

### Verified
- Documentation-only change; no application code changed.

**Decisions:** D-106.

---

## 0.23.2 - 2026-12-08 - Token-conservative agent output

**Type:** Patch

### Changed
- Added an Output discipline section to AGENTS.md: be token-conservative, keep agentic meta feedback to the required minimum, use compact stage summary bullets, and expand only for material findings, blockers, security issues, or explicit detail requests.

### Verified
- Documentation-only change; no application code changed.

**Decisions:** D-105.

---

## 0.23.1 - 2026-12-08 - Table headers, formatting marks, and chat scroll stability

**Type:** Patch

### Fixed
- A `<table>` or `<tasks>` tag whose body starts with a single-cell title/heading line no longer promotes that line to the header row. The real column names stay in the header, and the title line is dropped instead of becoming row 1.
- Table and task cells, checklist item text, note bodies, and image descriptions created from model tags are normalized to plain text, so Markdown markers no longer appear in workspace content.
- The chat renderer handles nested emphasis (`**bold with *italic* inside**`) and triple-asterisk emphasis without leaving literal `*` markers. Stripping helpers handle the same forms.
- The chat no longer resets to the top when the workspace renders: the shell tree is rebuilt only when chat docking actually changes, and the scroll offsets of Chat, Workspace, Conversations, and Projects are preserved across any rebuild.
- Card responses no longer leave the chat scrolled short of the newest message. Automatic scrolling is deferred until after the adaptive chat/workspace ratio transition and re-pins to the true bottom; mobile scroll uses `block: 'end'`.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium reproduced the original table bug (a title line inside the tag produced headers `People`/empty and pushed `Name`/`Role` into row 1), then confirmed the fixed headers and rows.
- Headless Chromium confirmed nested and triple emphasis render with no literal markers, tag-authored notes show plain text, and chat scroll reaches the final bottom with no reset to the top during a card response.
- Parser unit checks covered one-column tables, leading `#`/bold title lines, Markdown-formatted table cells, and Markdown-formatted checklist items.

### Known limitations
- Automatic response scrolling for card responses lands in two steps (immediately and after the 620 ms shell transition) rather than one continuous smooth scroll.
- Tag bodies are treated as plain text; emphasis that appears only inside a tag body is preserved in the complete Markdown chat answer outside the tag, not in the card.

**Decisions:** D-103, D-104.

---

## 0.23.0 - 2026-12-07 - Deal timing, workspace reveal, and persistent review

**Type:** Minor

### Added
- The first card in each deal uses a two-second ghost flight; each subsequent card follows 100 ms after the previous one. Tab landing pulses and the “Crafting N cards” status follow the flight.
- A collapsed Workspace expands automatically when an assistant response adds or updates cards.
- New and updated assistant cards keep a soft review highlight on the card, tab, tray chip, or dock chip until accepted. The next assistant workspace modification auto-accepts previous highlights; a manual edit, revert, or removal accepts that card.

### Changed
- Review highlights are no longer dismissed by a 2.2-second timer. They are session-only and remain until accepted.
- Ghost, landing-pulse, crafting-status, and workspace-scroll timing now use the shared 100 ms deal stagger.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium verified a two-second first ghost with 0/100/200 ms follow-ups, highlights surviving past the old timeout, a collapsed Workspace expanding on the next deal, old highlights clearing and new ones applying on the next assistant workspace change, modified-card highlighting, manual-edit acceptance, and a clean console.

### Known limitations
- Review highlights are session-only and do not persist across reloads or project switches.

**Decisions:** D-102.

---

## 0.22.0 - 2026-12-06 - Radial mode starters

**Type:** Minor

### Added
- Seven mode pills: Create, Learn, Research, Work, Discover, Shop, and Services.
- Hover or tap a mode to open a radial starter menu with its primers.
- Ellipsis primers seed the composer with the caret at the ellipsis and are not submitted; complete primers send immediately. Create exposes Table, Note, List, and Tasks and opens the guided card creator; Work exposes Open my projects and Start a new project as app actions.
- The radial is a soft segmented wheel centered on the selected pill, with translucent wedges, a soft amber hover/focus, a dimmed backdrop, and a transparent hub that keeps the selected pill in place. Arrow/Home/End navigation, Escape and outside-click close, and reduced-motion handling apply.

### Changed
- Removed the Chat mode pill and the second row of suggested prompts.
- The six legacy starter prompts remain in the system prompt and fallback for typed use, but are no longer displayed on the Hello screen.
- Added a subtle “Hover or tap a mode for starters” hint under the mode row.
- The composer placeholder is always “Start a conversation…” and no longer follows the companion name.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium verified seven modes, hover and tap opening, every radial primer list, the translucent soft wedge wheel centered on the selected pill, ellipsis seeding with caret placement, complete prompt sending, Create type selection, the Work project actions, outside-click close, keyboard focus, the fixed composer placeholder, desktop and mobile fit, and a clean console.

### Known limitations
- The radial is modal and dims the interface while open.
- The wheel centers on the selected pill; pills near a viewport edge shift the center inward just enough to keep the whole ring visible.
- Ellipsis primers wait in the composer until the user completes and sends them.

**Decisions:** D-100, D-101.

---

## 0.21.0 - 2026-12-06 - Hello launcher hierarchy, New chat, and ghost timing

**Type:** Minor

### Added
- A distinct Hello layout: the top third holds the spark mark, “Hello,”, and the question; the middle centers six mode pills above a subordinate suggestion-chip row; the composer sits at the bottom.
- `Discover` joins Chat, Create, Learn, Research, and Work. Suggestions filter by mode, and Discover maps to existing starter prompts.
- A New chat control beside the composer. It archives the current conversation, clears the chat transcript, composer text, attachments, mode filter, and pending prompt, and restores Hello without touching project cards, the active project, or the shell layout.

### Changed
- The hero remains in the DOM while hidden so New chat can restore it; a restored conversation or first message hides it immediately or with the existing collapse animation.
- The suggestion chips are smaller, tighter, and lower-contrast than the mode pills. Both rows stay on one line on a desktop chat pane and wrap responsively on narrow panes.
- The source-to-workspace ghost flight now runs for two seconds. Multiple ghosts start in creation order with a 250-microsecond stagger; tab landing pulses, the crafting status, and the workspace scroll follow the longer flight.

### Fixed
- Restored UTF-8 punctuation and arrows in `index.html` after a tooling pass double-encoded them; document titles, placeholders, separators, and menu labels now render correctly.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium verified the one-third identity block, six mode pills, one-line desktop suggestion row, Discover filtering, New chat reset and focus, the retained hero, two-second ghost duration and 0.25ms multi-card delays, mobile wrapping, and a clean console.

### Known limitations
- The mode and suggestion rows wrap on narrow chat panes and mobile.
- The 250-microsecond stagger is ordered but effectively simultaneous.

**Decisions:** D-098, D-099.

---

## 0.20.0 - 2026-12-06 - Recursive Spaces shell

**Type:** Minor

### Added
- A recursive split-tree shell for Chat, Conversations, Projects, and Workspace. Spaces can be side-by-side or stacked in the same layout.
- Single-click header and collapsed-rail collapse/expand.
- Click-hold header and rail dragging with a live anchor preview. A space can be anchored left, right, above, or below another space.
- Left/right anchoring creates a full-height column; top/bottom anchoring creates a row spanning the target space’s width, including the Workspace width when anchored to Workspace.
- Collapsed spaces stay in the tree and remain draggable and reorderable, including as horizontal bars in stacked groups.
- Per-split dividers generated from the tree with pointer drag, keyboard arrows/Home/End/Enter, double-click reset, and ARIA values.
- `shell.tree.v1` persistence for the split tree, collapsed state, and split ratios. Legacy `shell.order.v1`, `shell.mode.v1`, collapsed, and width keys migrate once.

### Changed
- The shell no longer uses a flat row/column mode. The old panes are now recursive Spaces.
- The adaptive chat ratio applies to the root split only when it separates Chat and Workspace; custom nested splits keep their own ratios.
- Mobile renders the four spaces as a flat stack; desktop drag anchoring is disabled at 860px and below.
- The pane menu now anchors relative to Workspace, or relative to Chat for Workspace itself.
- The Drop Menu and Tray remain contextual overlays; they are not part of the Spaces tree in this iteration.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium verified header and rail collapse/expand, click-hold anchoring with preview, left/right and top/bottom drops, collapsed-rail reordering, stacking with matching Workspace width, per-split divider keyboard resize, menu anchoring, chat dock/undock, reload persistence, legacy preference migration, mobile flat stacking, and a clean console.

### Known limitations
- Space dragging is disabled on narrow viewports; mobile uses a flat stack and the space handle menu.
- Deeply nested layouts can produce small spaces; use the dividers or collapse a space.

**Decisions:** D-096, D-097.

---

## 0.19.1 - 2026-12-06 - Import safety, durable empty panes, and shell fixes

**Type:** Patch

### Fixed
- Open from disk now links the chosen file only after the import commits. A failed or unsupported import leaves the active project and the chosen file untouched.
- A failed new-project activation deletes the just-written record, removes the tab, and restores the previous project instead of leaving a broken project in IndexedDB.
- Empty panes created by Add column/Add row are preserved in autosave, `.kristy` exports, and reloads while the project has cards.
- Adding cards to a workspace that contains only empty panes now distributes into those panes instead of rebuilding the layout.
- Imported card fields are sanitized per type before storage; malformed titles, headers, rows, checklist items, filters, and sort metadata can no longer throw during activation.
- `shellCollapsed.project` was corrected to `shellCollapsed.projects`, so the all-panes-collapsed guard works and docking chat expands Projects.
- `@` card mentions now require a start or whitespace boundary and a non-word ending, so `@Plan` no longer matches `@Planet`.
- Assistant updates to minimized or docked cards highlight the tray or dock chip instead of updating an invisible surface.

### Changed
- `createProject` and `importProjectFile` now return the created record or null so callers can distinguish success from failure.
- Project files retain intentionally empty panes during save/load pruning while still dropping panes whose only card was transient or minimized.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium verified empty-pane save/load, sanitization of a malformed imported card, failed-import safety (no linked handle and no new project), successful import activation, the all-panes-collapsed guard, and a clean console.
- The live OpenRouter path still requires a real key.

### Known limitations
- Page-hide autosave remains best-effort; an immediately terminated tab can lose the last debounced write.
- Layout operations that remove the last card from a pane may still prune that pane during the live session.

**Decisions:** D-092 through D-095.

---

## 0.19.0 - 2026-12-06 - Four atomic spaces, menu stack, personalities, and launcher polish

**Type:** Minor

### Added
- Projects and Workspace are now separate atomic panes. Projects is the vertical project library with search, new-project, and project actions; Workspace is the editable card surface with its own header, focus label, count, layout controls, and Clear action.
- A menu-stack button replaces the brand-mark icon at the left of the Jory name. It contains OpenRouter connection status and Connect/Settings, plus a Personality selector.
- Built-in personalities: Balanced, Coach, Strategist, Muse, and Minimalist. The choice persists as `companion.personality.v1` and is appended to the system prompt.
- A visible Clear action in the Workspace header.

### Changed
- The shell now has four atomic panes: Chat, Conversations, Projects, and Workspace. Each can collapse to a rail, dock left/right/top/bottom, and be dragged to a snap zone. The third divider resizes the Projects column; the chat/workspace and conversation dividers keep their resize behavior.
- The Hello mode row is spaced lower and made more pronounced. Labels/order are now Chat, Create, Learn, Research, Work, and the starter prompts sit lower.
- Work replaces the former Project mode label and filters the project-oriented prompts.
- The Workspace header hides the decorative Auto-organized meta when the pane is narrow.
- Clear in the Workspace uses the existing save, archive, fresh-project, and Hello reload flow.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium covered four-pane rendering, Projects/Workspace separation, the new mode labels and Work filtering, the menu stack, personality persistence and system-prompt injection, Workspace Clear save/reload/archive, workspace Dock top row layout, Projects Dock right column layout, Projects collapse/expand, and a clean console.
- Regression checks passed for card creation, focused-card suggestions, companion naming, pane hover/dock/search/disk flows, and conversation restore.

### Known limitations
- Conversation-owned workspace content is still not separate from project content; Workspace follows the active project.
- Four panes are tight on mid-size desktop widths; collapse or dock panes to make room.
- Row layout uses fixed relative weights and does not expose draggable dividers.
- Personalities change the system prompt only; they do not alter card formats or storage.

**Decisions:** D-089 through D-091.

---

## 0.18.0 - 2026-12-06 - Atomic pane handles, snap docking, search, and disk projects

**Type:** Minor

### Added
- Small atomic-tile handles in each pane header. Hovering or focusing a handle opens Collapse, Dock left, Dock right, Dock top, and Dock bottom.
- Drag docking: drag a handle to a left, right, top, or bottom snap zone. Left/right creates a column layout with the pane at that end; top/bottom creates a row layout with the pane at that end.
- Chat message search with a match count, plus project-bar search that filters project tabs and workspace card tabs.
- Open from disk and Save to disk project actions using the File System Access API. Linked projects write to the selected file on autosave when permission is already granted.
- Download card in the card menu for a Markdown copy of an individual non-chat card.

### Changed
- Pane menus now open on hover as well as click and keyboard focus.
- Row layout gives chat more height than conversations and projects and hides the redundant hero connect hint.
- Collapsing a pane in row layout returns to the column layout so collapsed rails cannot distort the row grid.
- Disk save/open falls back to the existing export/import flow when the File System Access API is unavailable.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium covered hover pane menus, Dock top row mode, Dock right column mode, pointer drag-snap to the left edge, the snap overlay, chat search match/no-match counts, project/card title filtering, a stubbed disk save writing a valid project file, disk open creating a new project, and a clean console.
- Regression checks passed for the three-pane shell, conversation archive, clear workspace, guided card creation, focused-card suggestions, and companion naming.

### Known limitations
- Drag docking is disabled on narrow viewports; use the hover/click menu there.
- Row layout uses fixed relative row weights and does not expose dividers.
- Disk autosave cannot request permission; it writes only while the linked handle still has read/write permission.
- Conversation-owned cards and save-to-project promotion are not implemented yet; cards belong to the active project and can be downloaded individually.

**Decisions:** D-086 through D-088.

---

## 0.17.0 - 2026-12-06 - Conversations pane, dockable panes, and a fresh-start launcher

**Type:** Minor

### Added
- A Conversations pane between chat and projects. It lists local conversation summaries newest-first, searches titles and summaries, and restores a text-only transcript into chat when selected.
- Collapse-to-rail and Dock left/right controls for Chat, Conversations, and Projects. Pane order, collapsed state, and conversation width persist locally.
- A Recent inputs popover in the chat header with the last 20 user inputs; clicking an item restores it to the composer.
- Clear workspace in the project menu and the Conversations pane. It archives the conversation, saves the project, starts a fresh empty project when needed, and returns to Hello.
- A Hello launcher with the spark mark beside the heading, the Chat / Create / Learn / Project / Research mode row, and six starter prompts including Plan a trip and Reflect.

### Changed
- The desktop shell is now three panes with two resizable dividers. A divider involving Conversations resizes that pane; a chat/project divider keeps the adaptive ratio.
- The mobile shell stacks chat, conversations, and projects vertically and keeps the same order and collapse state.
- The starter prompt fallback, system prompt, and empty-state tip use the new labels. Reflect maps to a reflection note.
- Mode chips filter the prompt row; selecting the active mode again shows all prompts.
- Clear workspace does not delete the old project or its saved cards; it leaves it in the library.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium covered the three-pane render, six starter prompts, mode filtering, a mocked structured reply, conversation summary creation and search, recent-input reuse, chat collapse/expand, project Dock left, chat Dock right, Clear workspace save-and-reload, archived conversation restore after reload, chat dock/undock, conversation and project collapse, and a clean console.
- Regression checks passed for the guided card creator, edge add controls, focused-card suggestions, and the customizable companion name.

### Known limitations
- Conversation archives are local and unencrypted and store text only; attachments and focus context are not included.
- Restoring a conversation restores chat text but does not recreate the project cards that were created during it.
- Clear workspace reloads the page to rebuild the Hello screen cleanly.
- Quota pressure trims older conversation records instead of failing silently.

**Decisions:** D-083 through D-085.

---

## 0.16.0 - 2026-12-06 - Hello hero and a customizable companion name

**Type:** Minor

### Added
- A Companion name field in the Connect sheet, with Save name and Save & connect support. The name is stored as a non-secret local preference, defaults to Jory, and is limited to 24 characters.

### Changed
- The start-screen heading is now “Hello,” and the hero copy is “Are we exploring, creating, or focusing today?”
- The default user-facing brand returns to Jory. The configured name now drives the document title, header brand, hero name, chat accessibility label and composer placeholder, composer hint, settings title and server hint, thinking label, OpenRouter `X-Title`, system-prompt identity, and empty-response error.
- Internal `kristy.*` storage and preference keys, the `kristy-projects` database, the `kristy.project` v2 format, and the `.kristy` export extension remain unchanged for compatibility.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium covered the Jory/Hello defaults, saving “Nova” from the Connect sheet, all branded surfaces updating, persistence across reload, resetting to Jory, the dynamic system prompt identity, the `X-Title` header, a successful mocked request, and a clean console.

### Known limitations
- The companion name is local to this browser and is not synced; changing it does not rename exports, databases, or storage keys.
- The name is sent to OpenRouter as the model identity and `X-Title`; it is not a secret.

**Decisions:** D-082.

---

## 0.15.0 - 2026-12-06 - Kristy rebrand, crystallized mark, and storage migration

**Type:** Minor

### Added
- The product is now Kristy across the document title, header, hero, composer, connect sheet, system prompt, thinking status, OpenRouter attribution, error copy, and project import/export.
- A new faceted spark brand mark across the header, hero, project empty state, connect sheet, and assistant avatar, plus a matching simplified favicon. The four-point thought spark now carries the vertical and horizontal cuts of the project layout, with one facet lit, so it reads as conversation becoming structure.
- One-time migration from the legacy `jory-projects` IndexedDB library into `kristy-projects`, preserving project IDs and the active project while leaving the legacy library intact.
- Fallback reads for legacy `jory.*` model, vault, session, and layout-preference keys, with legacy auth copies cleared on save or forget.
- `.kristy` project files using the `kristy.project` version 2 format.

### Changed
- Hero copy now reads “Kristy is an AI companion that turns conversation into clear, structured projects,” and the composer hint follows the new voice.
- Exports use the `.kristy` extension with a `kristy-project` filename fallback.
- Current brand, storage, and export identifiers are Kristy-native; legacy Jory identifiers remain only as read and migration paths.
- Legacy `jory.project` version 2 and `jory.workspace` version 1 files still import, and `.jory` remains accepted by the import picker.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium loads the rebrand with no console errors, the faceted mark renders at header and hero sizes, legacy projects migrate, and `.kristy` export/import round-trips.

**Decisions:** D-080 through D-081.

---

## 0.14.0 - 2026-12-06 - Chat-held commentary, edge add controls, and guided card creation

**Type:** Minor

### Added
- Assistant replies about an @mentioned card now keep non-update panels in chat as suggestion chips. Each chip adds its card when clicked or dragged onto the project; suggestions are session-only until promoted.
- A plus control on the rightmost project layout border adds a new full-height column, and a plus control on the bottom border adds a new full-width row. Both are undoable and open the card creator for the new pane.
- A guided Create flow: choose Table, Note, List, or Tasks, then choose a blank card or type what it is about. The typed topic becomes the card title. The flow is available from the empty state, the Layout popover, empty panes, and the edge add controls.

### Changed
- Focused-card replies now auto-update only through explicit same-title panel tags. Markdown-extracted sections from focused replies stay in chat with a click/drag promotion path.
- Commentary-shaped panel titles such as “Comment on …” are treated as suggestions even without an @ mention.
- The system prompt now tells the model to keep commentary and discussion about a card in chat and to emit a panel for a focused card only when the user asks to change or extend it.
- The Layout popover’s new-card choices now seed the guided creator instead of inserting a blank card immediately, and the labels follow Table / Note / List / Tasks.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium (Playwright with the cached Chromium build) covered the empty-state creator, typed table creation, right/bottom edge adds, typed column and row cards, a focused-card meta comment staying in chat, click promotion, explicit same-title focused updates, drag promotion onto the workspace, and a clean console.

### Known limitations
- Suggested cards are session-only and are not persisted or exported until added.
- Native drag promotion depends on HTML drag-and-drop; the click path remains the keyboard and fallback path.
- The meta-comment title heuristic may hold back a legitimate card whose title starts with a commentary phrase.
- Edge add controls are pointer targets but still keyboard reachable by tabbing; they are not part of project data.

**Decisions:** D-077 through D-079.

---

## 0.13.0 - 2026-12-06 - Manual cards, table tools, mentions, and assistant revisions

**Type:** Minor on the `feature/Chat` line

### Added
- Manual card creation for note, checklist, tasks, and table from the empty state, the Layout popover, and empty panes. Manual cards get unique titles and skip the crafting sequence.
- Add column and Add row layout actions that split the active pane and activate a new empty pane with an Add a card action.
- Table filtering and sorting: a row filter, sortable headers with ascending/descending/unsorted states, and persisted view state.
- @ card mentions in the composer with autocomplete. Focused card content is appended to the API context, and the system prompt can update a focused card by matching its title and type.
- Assistant updates to focused cards now highlight the changed card/tab and expose Revert assistant change in the card menu. New assistant cards expose Remove assistant card.

### Changed
- Table add/delete row and add/delete column now schedule autosave.
- The assistant jump label reports card updates when no new cards are created.
- The composer hint now mentions @ references.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium covered manual note/table creation, add column/row, empty-pane card addition, table filtering, clearing, ascending/descending sorting, and reload persistence.
- Headless Chromium covered @ autocomplete, focused-card API context, in-place assistant updates without duplicate cards, tab/card highlighting, update revert, and removal of a new assistant card, with no console errors.

### Known limitations
- Table filter/sort is a persisted view; filtered rows are hidden until cleared.
- @ mentions require an exact card title; duplicate titles resolve to the first card.
- Assistant updates require the model to return the same title and type.
- Only the latest assistant change per card can be reverted; snapshots are session-only.
- Assistant highlights are transient.

**Decisions:** D-073 through D-076.

---

## 0.12.0 - 2026-12-06 - Far-right drag action menu

**Type:** Minor on the `feature/Chat` line

### Added
- Dragging a card tab now shows a full-height vertical drop menu on the far-right edge with three equal-height zones: Maximize (top), Save (middle), and Delete (bottom). The strip is narrow and padded from the right edge to limit overlap with outer-edge drops.
- Dropping on Maximize activates the dragged card and maximizes its pane without toggling an already maximized pane.
- Dropping on Save persists the active project and shows the project-saved toast.
- Dropping on Delete shreds the drag ghost toward the menu’s Delete zone and runs the normal undoable delete.

### Changed
- The far-right menu takes precedence over pane, outer-edge, tray, and trash drops when the pointer is over it.
- The menu appears and hides with the existing drag targets.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium covered menu visibility before/during/after drag, the full-height top/middle/bottom zones, narrow strip geometry, hover highlighting, maximize + restore, project-save toast, delete shredding with Undo, and clean post-drop hiding.

### Known limitations
- The menu is pointer-only drag chrome; keyboard users retain the card menu and project Save action.
- The menu overlays the far-right edge during drag and has priority over existing targets where they overlap.

**Decisions:** D-072.

---

## 0.11.0 - 2026-12-06 - Integrate projects with the chat line

**Type:** Minor

### Added
- Integrated `feature/Projects` into `main`: project tabs and the local project library now coexist with multimodal chat attachments, Markdown extraction, crafted-card animation, and card dealing.
- The integrated app combines the welcome-first start split, starter-prompt card fallback, start-to-project motion, and drag-down Minimize/Delete targets with the chat line's Focus/Duo/Studio/Quad dealing, outer-edge drops, and "Crafting N cards" sequence.

### Changed
- Project-line decisions that reused IDs D-048 through D-056 were renumbered to D-062 through D-070; the chat line keeps D-048 through D-061.
- The changelog keeps parallel-line entries below 0.11.0 with a line label because the two lines independently used some of the same version numbers.

### Verified
- `node --check` passes on the merged inline script.
- Headless Chromium exercised the merged runtime with mocked completions: project tabs, the Welcome start split, starter-prompt fallback, four-card Quad dealing, the crafting status, drag-to-tray/minimize and drag-to-trash/delete targets, and switching between empty and populated projects, with no console errors.

**Decisions:** D-071.

---

## 0.10.0 - 2026-12-06 - Deal cards into panes and drag to tray or trash

**Type:** Minor on the `feature/Chat` line

### Added
- New cards now deal into an appropriate multi-pane arrangement when the workspace is empty: Focus for one card, Duo for two, Studio for three, and Quad for four or more.
- Cards are dealt round-robin across the new panes so each pane becomes visible with its own card.
- When the workspace already has multiple visible panes, new cards distribute round-robin across those panes instead of all landing in one pane.
- Dragging a card outside the pane boundaries shows a full-axis drop preview and creates a new pane spanning the full top, bottom, left, or right axis of the layout.
- Dragging a card to the bottom-center Minimize target places it in the card tray.
- Dragging a card to the lower-right Delete target removes it with a shred animation, keeping the existing delete Undo snapshot.
- Drag-only Drop targets fade in while a tab is being dragged and disappear after the drop or cancel.

### Changed
- The empty-workspace card creation path replaces the single active pane with the dealt preset tree before rendering.
- The existing source-to-workspace card flight now targets tabs across the newly created panes.
- Outer drops choose the nearest layout edge when dropped in the workspace background or between pane borders; the resulting pane spans the full axis rather than splitting one local pane.

### Verification
- A mocked four-card response produced four Quad panes with one card each.
- A mocked three-card response produced the Studio main pane plus its right-hand stack.
- A second two-card response distributed into two existing panes without adding panes.
- Dragging a tab to the tray target minimized it and showed the tray chip.
- Dragging a tab to the trash target showed the shredding ghost, removed the card after the animation, and offered Undo.
- Dropping a tab in the layout gap showed the full-axis preview and created a full-width top pane.
- `node --check` passes; no console errors were observed.

### Known limitations
- A drop between borders chooses the nearest outer edge; it does not insert a pane at the exact gap position.
- The tray and trash drop targets are pointer interactions. Keyboard users continue to use the card menu for minimize and delete and the Move dialog for placement.
- The shred animation is decorative; the card record is removed only after the animation completes, and reduced motion deletes immediately.

**Decisions:** D-058 through D-061.

---

## 0.9.2 - 2026-12-05 - Make the card crafting sequence legible

**Type:** Patch on the `feature/Chat` line

### Changed
- Lengthened the source-to-workspace flight from 620ms to 820ms, enlarged the ghost card, and raised its travel arc so the motion is easier to see.
- Delays measurement of the flight origin until the hero collapse and assistant-message layout settle, so the ghost lifts from the message's actual position instead of the old empty-state position.
- Anchors the lift to the assistant avatar and pulses the assistant's “cards added” link as the origin; the flight is skipped only when the target tab is not visible, not solely because of viewport width.
- Slowed the active-card materialization and accent sweep, and extended the landing-pulse hold.
- Added a temporary “Crafting N cards” status pill in the workspace header. It appears when a response starts placing cards, uses the actual card count, and fades out after the sequence.
- The status pill is absolutely positioned in the header, so showing it does not shift the undo/redo/layout controls.
- The fresh-card/status timers now scale with the number of cards instead of assuming a short response.

### Verified
- A three-card response showed the status pill, a card-sized ghost lifting from the assistant avatar, two more ghosts staged behind it, three crafting tabs, and landing pulses across all three tabs; the status disappeared after the sequence.
- The delayed origin measurement was checked after the hero collapsed, so the ghost started at the assistant message's settled position rather than the old empty-state position.
- A six-card response produced six ghost flights, six crafting tabs, and landing pulses across all six tabs.
- Mobile still skips the ghost flight but shows the status and per-tab landing pulses.
- Reduced motion disables the flight and pulses; the sequence remains informational only.
- `node --check` passes and no console errors were observed.

**Decisions:** D-057.

---

## 0.9.1 - 2026-12-05 - Every created card lands visibly

**Type:** Patch on the `feature/Chat` line

### Added
- A staggered landing pulse on every card tab created by a chat response, not only the active card.
- The pulse runs on desktop and mobile, including when the longer source-to-workspace ghost flight is skipped.

### Changed
- The existing crafted-card entrance and source-to-workspace flight now coordinate with the per-tab landing pulse so a multi-card response reads as a sequence of crafts and placements.
- The pulse is a short accent wash and border glow; it does not move or resize the tab row.

### Verified
- A mocked six-card response produced six ghost flights, six crafting tabs, and landing pulses across all six tabs in sequence.
- `node --check` passes.
- Reduced motion remains respected by the global animation rule and by the flight/pulse guards.

**Decisions:** D-056.

---

## 0.9.0 - 2026-12-05 - Rich Markdown answers and multi-card extraction

**Type:** Minor on the `feature/Chat` line

### Changed
- Removed the restrictive response shaping that limited chat length and encouraged a thin first draft. The assistant is now asked for the complete, specific answer a high-quality assistant would normally give.
- Markdown is now the primary response format in chat. Headings, paragraphs, bold labels, bullet and numbered lists, tables, task lists, links, images, and fenced code render in the conversation.
- Panel tags are optional. When used, the tag content is also shown in chat and the tag still produces its card.
- The client now extracts cards from ordinary Markdown as well as tags: headings and paragraphs become note cards, Markdown tables become table cards, action or packing lists become checklists, and general lists become note cards with bullets.
- Extraction is capped at 12 cards and still uses the source-to-workspace flight and crafted-card entrance.
- Creative writing prompts are excluded from structural extraction.

### Fixed
- A broad trip request no longer collapses to a single flight table or a short summary when the model returns a full answer.
- Raw Markdown heading and emphasis markers are no longer shown as plain text in the conversation.
- Code fences are preserved for rendering instead of being stripped from every response.

### Security and privacy
- The Markdown renderer builds DOM nodes and uses text nodes; raw HTML from the model is displayed as text and does not execute.
- Links accept only HTTP(S). Images accept HTTP(S) or base64 PNG/JPEG/WebP/GIF data URLs.
- No new network destinations, storage, or third-party code were added.

### Verified
- `node --check` passes.
- A mocked rich NYC trip response rendered headings, lists, and two tables in chat and produced ten cards: note, table, and checklist cards across flights, lodging, neighborhoods, a day-by-day itinerary, budget, packing, and practical tips.
- A Markdown comparison table produced a table card; a packing list produced a checklist card.
- Ordinary chat and poem responses did not create fallback cards.
- Raw `<script>` and event-handler Markdown content rendered as text and did not execute.
- Tagged responses still created cards and showed their content in chat.
- The live OpenRouter model path was not exercised.

**Decisions:** D-053 through D-055.

---

## 0.8.1 - 2026-12-05 - Reliable card capture and card flight

**Type:** Patch on the `feature/Chat` line

### Fixed
- Structured requests such as flight searches no longer stay in chat just because the model omitted panel tags.
- If the model returns structured Markdown without tags and the user asked for a plan, comparison, itinerary, travel option, table, or similar, the client recovers a note or table card automatically.
- Markdown headings and bold labels are stripped from chat display, so raw `###` and `**` markers no longer leak into the conversation.
- The flight/note fallback preserves the useful structure in the card and keeps the chat reply to a short lead-in.

### Added
- A short source-to-destination flight animation: newly generated cards lift out of the assistant message, arc across the shell, and settle into the target workspace tab.
- The flight sequence is staggered for multiple cards, uses the card type icon and title, and is skipped on narrow screens or when reduced motion is preferred.

### Changed
- The system prompt now states that travel searches, itineraries, comparisons, plans, and tables always create cards, even when the user does not say "add to workspace."
- Added explicit flight and trip routing examples to the system prompt.

### Verified
- `node --check` passes.
- Headless Chromium with a mocked endpoint confirmed that a Markdown-only flight response creates a `Flight Options` note card, cleans the chat text, and shows the added-card jump link.
- A Markdown comparison table creates a table card with headers and rows.
- A chat-only cooking response does not create a fallback card.
- Card flight ghosts appear during placement and are removed afterward.

**Decisions:** D-051, D-052.

---

## 0.8.0 — 2026-12-05 — Multimodal chat input and crafted cards

**Type:** Minor on the `feature/Chat` line

### Added
- Attachment input in the composer for images and text-based files, with previews and per-attachment remove controls.
- Click-to-attach, paste-image, and drag-and-drop attachment flows.
- Client-side limits: up to 4 attachments, 8 MB per image and 12 MB total images, 1 MB per text file, 16,000 characters per text file, and 24,000 characters of text files per message.
- Images are sent to OpenRouter as `image_url` content parts using client-side data URLs. Text files are inlined as labeled text context.
- User messages render image thumbnails and compact file chips.
- A draft-first rule for broad or suggested prompts: create general cards first, then ask at most one refinement question.
- A subtle crafted-card sequence for newly generated cards: staggered tabs, a materializing active card, a soft accent sweep, and a brief pane glow.
- Pending prompts and attachments survive opening the connect sheet and send after a key is saved or the vault is unlocked.

### Changed
- The system prompt now explicitly treats switch suggestions and short broad requests as requests for a complete first draft rather than a clarifying question.
- Image history is bounded to the four most recent images across the trimmed conversation; text attachments remain bounded by character limits.

### Security and privacy
- Attachments are session-only. They are not written to IndexedDB, not included in `.jory` exports, and not sent anywhere except OpenRouter with the request.
- SVG images and unsupported file types are rejected. File names and rendered values use `textContent`; the CSP is unchanged.
- File content and images are treated as untrusted model input. The encrypted BYOK and no-third-party-code posture is unchanged.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium with a mocked OpenRouter endpoint confirmed that an image and text file produce `text` plus `image_url` content parts, that attachment previews clear after sending, that attachment-only pending messages send after connecting, that the user message shows thumbnails and file chips, and that newly added cards receive the crafting classes.
- The live OpenRouter vision path was not exercised.

### Known limitations
- The selected model must support image input. Non-vision models will return an API error.
- Audio, video, and PDF inputs are not supported.
- Attachments are not persisted across reloads and are not project content.
- Large image payloads increase request size and latency.
- Multi-model routing remains a later feature.

**Decisions:** D-048 through D-050.

---

---

## 0.9.2 — 2026-12-06 — Restored drag-down minimize and delete targets

**Type:** Patch on the `feature/Projects` line

### Added
- Pane-tab drag now reveals a centered Minimize target and a right-aligned Delete target at the bottom of the project pane, offset above the card tray.
- Dropping on Minimize moves the card to the bottom tray; dropping on Delete plays a shred animation and deletes the card with undo.
- The targets highlight when hovered, take precedence over the pane’s drop zones, and hide on release or cancel.

### Verified
- Inline JavaScript passes `node --check`.
- Headless Chromium covered target visibility during drag, active-state highlighting, drag-to-minimize and tray restore, drag-to-delete with shred cleanup and toast, target hiding after drop, and the existing right-edge split and center-tab drops.
- Headless Chromium with `prefers-reduced-motion: reduce` deleted immediately without shred travel or a leftover ghost.

**Decisions:** D-070.

---

## 0.9.1 — 2026-12-06 — Smoother start-to-project transition and card lift

**Type:** Patch on the `feature/Projects` line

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

**Decisions:** D-069.

---

## 0.9.0 — 2026-12-06 — Welcome-first start screen and guaranteed starter cards

**Type:** Minor on the `feature/Projects` line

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

**Decisions:** D-066 through D-068.

---

## 0.8.0 — 2026-12-05 — Projects with tabs and a project library

**Type:** Minor on the `feature/Projects` line with a storage and file-format change in the 0.x prototype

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

**Decisions:** D-062 through D-065.

---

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
