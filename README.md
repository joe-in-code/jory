# Jory

Jory is a single-file, themeable dark-first AI companion. It begins as a conversation and turns useful structure into visual project cards.

## Brand mark

The Jory mark keeps the four-point spark of a thought and cuts it along the vertical and horizontal axes of the project layout, with one facet lit. It reads at once as a spark (conversation), a faceted crystal (clarity), and a four-pane workspace (structure).

**Current version:** `0.25.1`

## Run

`index.html` is the entire application. Open it directly or serve it locally:

```powershell
python -m http.server 8765
```

Then open `http://127.0.0.1:8765/index.html`. Use a local HTTP server for IndexedDB and CSP behavior.

Jory uses OpenRouter BYOK. Open **OpenRouter** on the far-left rail (or the menu stack), enter an OpenRouter API key and model ID, and save. The default model is `openai/gpt-4o-mini`.

## Current capabilities

- Twelve soft-tone app themes whose dark and light surfaces, accents, glows, and card tones are derived from each theme’s accent hue. The Color intensity slider controls the saturation of those shades and previews live in Settings; Ember is the dark-first default. Appearance changes are kept only when Settings is saved. Every card can also take its own palette tone from the card menu, stored with the project and included in `.kristy` files; the same intensity cascades to card tones.
- Card title tabs and the card body share one background shade; the tab strip adds no separate overlay tint. Selected and hovered tabs keep their own chips.
- Junction handles at every workspace T, including nested dividers meeting an ancestor boundary, plus every four-space shell T and matched 2×2 crossing, with pointer drag, keyboard arrows, Enter/double-click even, and persisted ratios.
- Chat and Plan modes with a Harvest control. Chat is the default; Plan shows a collapsible, resizable plan rail that can be added or dragged to the project. Harvest chooses how much of a response becomes cards in either mode: None (nothing added automatically), Minimal (organized content only), Balanced (organized content plus notes, explanations, and key insights), or Everything (the whole response).
- Side chats open in an overlay with fresh context. A collapsible side bar inside Chat is always present, lists every side chat, and can be expanded or collapsed from its title. Side chats can be minimized back to the bar, saved as Conversations, or opened from a historical conversation.
- Conversation-first chat with a simulated thinking state and OpenRouter Chat Completions.
- A recursive four-space shell: Chat, Conversations, Projects, and Workspace form a split tree. Single-click a header or collapsed rail to collapse or expand that space; click-hold a header or rail to anchor it left, right, above, or below another space. Left/right drops make full-height columns, top/bottom drops make rows spanning the target space’s width, and spaces remain stackable and reorderable while collapsed. Split ratios, collapse state, and the tree persist locally. The Drop Menu and Tray remain contextual overlays, not shell spaces.
- Projects is the vertical project library with search, new-project, and project actions. Workspace is the editable card surface with its own count, active workspace label, layout controls, and Clear action.
- A far-left rail holds the menu stack: the hamburger, OpenRouter connection, Settings, Layout, Projects, and New chat. The hamburger opens the menu stack with OpenRouter plus Settings sub-items; the rail shortcuts jump directly to their section. Settings is the non-OpenRouter hub for Assistant, Appearance, Chat, Layout, and Projects. The Connect sheet is OpenRouter-only.
- Settings → Assistant holds the assistant name and Personality selector with Balanced, Coach, Strategist, Muse, and Minimalist options.
- Settings → Layout exposes full-width, layout presets, add column/row, layout tools, and add a card. Settings → Projects exposes new, save as project, rename, clear, disk open/save, export, import, and delete.
- Chat has message search with a match count. Projects has a search field that filters project tabs and workspace card tabs, and Conversations searches summary titles and text.
- Projects can open from and save to the host OS file system with the File System Access API. A linked file receives autosaves while read/write permission is granted; IndexedDB remains the local library and fallback. A disk handle is linked only after the imported project commits, so a failed import cannot overwrite the chosen file.
- Any non-chat card can be downloaded individually as Markdown from its card menu.
- The Conversations pane keeps a searchable local archive of conversation summaries and restores text-only transcripts into chat. Each conversation owns its workspace cards and layout; restoring it loads that workspace. Projects are explicit saves that can contain conversations and other content; opening a project shows its cards and filters Conversations to its conversations.
- The chat header has a Recent inputs popover with the last 20 user inputs; clicking one returns it to the composer.
- Clear workspace saves the active conversation or project, starts a new empty conversation, and returns to Hello.
- A “Hello,” start screen with the question “Are we exploring, creating, or focusing today?” The top third holds the spark mark, greeting, and question; the middle holds seven mode pills and a hover/tap radial of mode-specific primers; the composer sits at the bottom with the “Start a conversation…” placeholder and a New chat control. New chat presents an empty workspace by creating or reusing an empty conversation without touching the old conversation’s cards or the shell.
- The assistant is Jory by default. An Assistant name field in Settings → Assistant renames it across the title, header, hero, chat, settings, thinking label, model identity, and OpenRouter title. The chat header shows “<Name> - Chat Assistant”. The name is a non-secret local preference.
- Multimodal input: attach images and text-based files by picker, paste, or drag-and-drop. Images are sent as OpenRouter `image_url` content parts; text files are inlined as context.
- Automatic project cards from model tags and Markdown: note, checklist, tasks, table, and image.
- Rich, standard Markdown answers in chat, including headings, paragraphs, emphasis, lists, tables, blockquotes, links, images, and fenced code.
- Automatic extraction of Markdown sections into up to 12 project cards: headings and prose become notes, tables become table cards, action/packing lists become checklists, and general lists become notes with bullets. Panel tags remain an optional precise override.
- Broad and suggested prompts lead with a complete answer rather than a thin first draft or a clarifying question.
- Multiple projects as explicit tabs, with new project, save as project, rename, save, delete, and switch actions.
- Recursive split-pane project layout with cards as pane tabs.
- Five-zone drag-and-drop plus a keyboard Move to… dialog.
- First-response card dealing into Focus, Duo, Studio, or Quad based on card count; later responses distribute across existing panes.
- Full-axis outer-edge drop previews and panes.
- Drag-to-tray minimization and drag-to-trash deletion with a shred animation and undo.
- Focus, Duo, Studio, Quad, and Columns presets.
- Divider and junction controls with keyboard, pointer, and double-click support.
- Pane tabs, maximize/restore, pane minimize to dock chips, and per-card minimize to a bottom card tray.
- Drag a card tab downward to Minimize it to the tray or drop it on Delete to remove it with an undo toast.
- Dragging a card tab also reveals a far-right full-height action menu: the top third maximizes the card’s pane, the middle third saves the project, and the bottom third deletes the card with undo. The strip is narrow and padded from the right edge.
- A guided Create flow adds a Table, Note, List, or Tasks card: choose the type, then choose Blank card or type what the card is about. The topic becomes the card title.
- The guided creator is available from the empty state, the Layout popover, and an empty pane.
- A plus on the rightmost project border adds a new full-height column, and a plus on the bottom border adds a new full-width row. Both are undoable and open the creator for the new pane.
- Add column and Add row actions in the Layout popover also split the active pane and create an empty pane ready for a manual card. Empty panes persist through autosave and project files while the project has cards.
- Table cards support a row filter and ascending/descending/unsorted column sorting; the view state persists with the project.
- Type @ in the composer to reference a workspace card. Focused card content is included in the assistant request, and the assistant can update a focused card in place.
- Assistant replies about an @mentioned card keep commentary and non-update panels in chat as suggestion chips. Clicking or dragging a chip adds that card; only explicit same-title panels update the focused card automatically.
- Assistant changes apply a soft review highlight to the affected card, tab, tray chip, or dock chip and keep it until accepted. Another assistant action that modifies the workspace auto-accepts prior highlights; a manual edit, revert, or removal accepts that card. The card menu can revert an assistant update or remove a newly added assistant card.
- Layout undo/redo, per-conversation and per-project IndexedDB autosave, and `.kristy` project export/import (legacy `.jory` files still import).
- Explicit `Ctrl/Cmd+S` project save alongside the autosave debounce.
- Resizable shell splits. The root split that separates Chat from Workspace gives chat the majority while a project is empty and settles to about one-third once cards exist; custom nested splits keep their own ratios.
- Animated start-to-project split, empty-state crossfade, staggered card/tab lift, and a two-second ghost rise whose first card starts immediately and whose subsequent cards follow 100 ms apart.
- A collapsed Workspace expands automatically when an assistant response adds or updates cards.
- The Hello launcher’s seven mode pills are Create, Learn, Research, Work, Discover, Shop, and Services. Hovering or tapping a mode opens a soft segmented radial starter wheel centered on that pill; ellipsis primers seed the composer with the caret at the ellipsis without sending, complete primers send immediately, Create offers Table/Note/List/Tasks, and Work offers Open my projects and Start a new project. The wheel uses theme- and mode-aware wedges, an accent hover/focus, a mode-aware scrim, a transparent hub that keeps the selected pill in place, and readable 12.5px labels (11.5px compact). It closes when the pointer leaves the outer ring, on outside click, and on Escape, with keyboard navigation and reduced-motion support. The six legacy starter prompts remain in the prompt and fallback for typed use but are no longer displayed.
- New chat sits beside the composer. It saves the active workspace, clears the session transcript, composer text, attachments, and mode filter, then returns to Hello with an empty workspace by creating or reusing an empty conversation. It leaves the old conversation’s cards and the shell layout untouched.
- The Workspace header has a Clear action that saves the active workspace, starts a new empty conversation, and returns to Hello.
- Dock/Undock chat as a transient project card.
- Full-width project layout default with a contained option in the Layout popover.

## Conversation and project model

- A **conversation** owns its messages and workspace cards/layout. Conversations stand on their own and never create a project. New chat creates or reuses an empty conversation.
- A **project** is an explicit save of content and workspace settings. Projects are shown as tabs in the project bar and may contain conversations (`conversationIds`) as well as their own cards.
- “Save as project” snapshots the active conversation’s workspace into a project and records that conversation. “New project” creates an empty project without creating a conversation.
- Project tabs support click-to-switch, double-click or F2 rename, a close control, and dragging onto the workspace delete bin (with confirmation). The project actions menu adds Save, Rename, Export, Import, and Delete.
- New and imported projects are added as new tabs; importing never replaces the active project.
- Project names are unique. A duplicate name receives a numeric suffix.
- Each conversation and project autosaves independently to IndexedDB. Conversations and projects are stored in separate object stores.
- Projects are optional; deleting the last project falls back to the active conversation.
- The prior single-workspace autosave migrates into a conversation named “My project” on first load.

## Security and persistence

- API keys are never committed or logged. Storage is memory by default, optional tab-scoped session storage, or an optional AES-GCM encrypted device vault with a passphrase.
- Requests go directly from the browser to OpenRouter. There is no Jory server.
- Chat and chat docking are session-only. The chat mode, Harvest setting, appearance mode, and intensity persist as local preferences; plan summaries and side chats do not. Theme and intensity previews revert when Settings is closed without saving.
- The app theme (`appearance.theme.v1`) and per-card tones in project data are non-secret local preferences. Themes never change request or storage behavior.
- Attachments are session-only. Images and text excerpts are sent only to OpenRouter with the request; they are not written to IndexedDB, included in `.kristy`, or logged.
- Attachment limits: 4 per message; 8 MB per image and 12 MB total images; 1 MB, 16,000 characters per text file, and 24,000 characters of text files per message. SVG and unsupported types are rejected.
- Each conversation and project autosaves locally in the `kristy-projects` IndexedDB database, in separate `conversations` and `projects` stores. The active owner ID is also local. Conversation and project content is included in `.kristy` exports and is not encrypted; do not put secrets in cards.
- The legacy `jory-projects` library, `jory-workspace` autosave, and localStorage conversation summaries are read once for migration and left intact. New writes go only to `kristy-projects`.
- Exports use the `kristy.project` format version 2. Legacy Jory `jory.project` version 2 and `jory.workspace` version 1 files remain importable.
- The docked Chat card and chat content are excluded from conversation/project persistence and exports.
- Imported projects are validated, field-sanitized per card type, and ID-remapped before rendering; values render with `textContent`. A project that fails to activate is removed from storage rather than being left behind.
- CSP restricts connections to OpenRouter and blocks third-party scripts.

## Repository memory

Read these before changing the project:

- `AGENTS.md` — working rules, invariants, and handoff state.
- `DECISIONS.md` — durable decision log.
- `CHANGELOG.md` — version history.
- `VERSION` — current version.

Every iteration must update the decision log, changelog, and version.

`index.html` is the product. These memory files are developer-facing documentation and are not runtime assets loaded by the app.

## Branch map

- `main` — integrated line and tracked upstream: the layout checkpoint, multimodal chat, tabbed project library, recursive spaces shell, menu stack, personalities, and import/persistence hardening.
- `feature/Projects` — project tabs, project library, `.kristy` import/export, start screen, motion polish, and drag-down targets. Merged into `main`.
- `feature/Chat` — multimodal chat attachments and crafted-card animation. Merged into `main` through PR #3.
- `feature/layout` — layout checkpoint with the layout, shell, chat docking, card tray, and handoff documentation.
- `features/Global` — parked on the layout checkpoint. No feature work yet.

## Known limitations

- Chat history remains session-global; conversations own their workspaces and projects are explicit snapshots. Switching projects does not clear or branch the conversation.
- The model is not given the active project or restored card content as context.
- Project tabs cannot be reordered, but can be dragged to the delete bin to delete the project after confirmation.
- Project deletion is confirmed through a short-lived toast action rather than a modal.
- If IndexedDB is unavailable, the initial conversation works in memory but saving may fail.
- Undo is layout-scoped, not text-edit-scoped, and resets when switching conversations or projects.
- Minimized cards restore to the active pane rather than their original pane.
- Tabs cannot be reordered inside a pane.
- A drop between pane borders chooses the nearest outer edge rather than inserting at the exact gap position.
- The tray and trash drop targets are pointer interactions; keyboard users use the card menu for minimize/delete and the Move dialog for placement.
- The far-right drag menu is a narrow full-height strip, is pointer-only, and takes priority over other drop targets where they overlap.
- Empty panes are valid layout state and persist through autosave and project files while the project has cards; they are hidden when the project has no cards, and layout operations that leave a pane empty may prune it.
- Table filtering and sorting are a persisted view; filtered rows are hidden from editing until cleared.
- @ mentions require an exact card title, and duplicate titles resolve to the first card.
- Assistant updates require the model to return the same title and type; only the latest assistant change per card can be reverted, and snapshots plus review highlights are session-only. Review highlights persist until accepted in the session.
- Conversations and recent inputs are local and unencrypted. Conversations store messages and their workspace cards/layout; attachments and focus context are not included.
- Clear workspace leaves the old conversation or project in storage; it does not delete saved content. A new empty conversation becomes active.
- Space dragging is disabled on narrow viewports; use the space handle menu there. Mobile renders the four spaces as a flat stack.
- On narrow chat panes the seven mode pills wrap, and the radial switch to a compact wheel. The radial is modal and dims the interface while open, and it closes when the pointer leaves the outer ring. For a pill too close to a viewport edge, the wheel center shifts inward just enough to keep the whole ring visible.
- Deeply nested space layouts can produce small panes; drag the split dividers or collapse a space to make room. The Workspace follows the selected conversation or project.
- Disk autosave writes only while the linked file handle still grants read/write permission. Unsupported browsers fall back to export/import. The page-hide save is best-effort; a tab terminated immediately after a change may lose the last debounced write.
- Cards belong to the active conversation or project. “Save as project” snapshots a conversation’s cards into a project; cards can also be downloaded individually.
- Four spaces are tight on mid-size desktops; collapse or dock a space to make room. The Workspace follows the selected conversation or project.
- Personalities change the system prompt only; they do not change card formats, storage, or safety rules.
- Assistant commentary about an @mentioned card stays in chat as a suggestion until clicked or dragged; suggestions are session-only and are not persisted or exported before promotion.
- The assistant name is local to this browser and is not synced. Renaming does not rename projects, exports, databases, or storage keys; exports still use the `.kristy` extension.
- The meta-comment title heuristic can keep a commentary-shaped card in chat even when the user may have wanted it saved immediately.
- The right and bottom edge add controls create full-axis panes and are pointer targets; keyboard users can tab to them.
- The shred animation delays deletion briefly; reduced motion deletes immediately.
- Chat docking is not persisted; reload returns chat to the side.
- Plan summaries and side chats are session-only and are not restored on reload. A `<plan>` block received outside Plan mode is retained for the next Plan view rather than shown as a card.
- Themes are dark-first with light variants; there is no automatic system-theme switch. Both modes derive their shades from the theme hue, so low intensity approaches neutral and high intensity makes the tint clearly visible. Card tones tint only the accent surface.
- Theme, appearance, and intensity changes are previews until Save changes; closing Settings without saving restores the last saved appearance.
- Harvest None adds nothing automatically and keeps every panel as a suggestion; Minimal keeps prose as suggestions; Balanced applies organized content and prose; Everything also adds a summary note for remaining prose. The legacy starter-prompt guarantee still auto-creates a card except under None.
- The side-chat overlay is a simple modal without attachments or a full focus trap and uses the active model and token limit. The side bar is collapsed by default and its expanded state is session-only.
- Project content is local and unencrypted.
- Attachments are not persisted across reloads and are not project content.
- Image input requires a vision-capable OpenRouter model; otherwise the request fails with an API error.
- Audio, video, and PDF attachments are not supported.
- Large image payloads increase request size and latency.
- Card extraction is heuristic. It uses headings, tables, and lists, may split or merge sections differently than expected, and maps general lists to note cards rather than a separate list type.
- Extraction is capped at 12 cards.
- The live OpenRouter path is not exercised by automated tests; a mocked response verifies the request payload, parsing, and animation paths.

## Verification

- Extract the inline script and run `node --check`.
- Headless Chromium has covered desktop and mobile layout flows, project creation/rename/switch/delete, autosave and reload, chat docking, card minimization/tray behavior, undo/redo, and `.kristy` round trips with legacy `.jory` import.
- Headless Chromium with a mocked OpenRouter endpoint has covered image and text-file attachments, `text` plus `image_url` content parts, attachment-only pending sends after connecting, previews and removal, user-message thumbnails/file chips, and the fresh-card crafting classes.
- Headless Chromium has covered Focus/Duo/Studio/Quad dealing, later cards distributing across existing panes, drag-to-tray minimization, drag-to-trash shredding with Undo, and full-axis edge-pane drops.
- Headless Chromium has covered rich Markdown responses producing note/table/checklist cards while rendering the full answer in chat, chat-only and poem responses not producing fallback cards, tagged responses, inert raw HTML, code fences, source-to-workspace flight ghosts, and landing pulses on every tab.
- Headless Chromium has covered the Hello heading and question copy, the dominant empty-project split, the one-third project-work split, the starter-prompt card fallback, the animated split in both directions, the empty-state crossfade, and reduced-motion behavior.
- Headless Chromium covered the drag-down Minimize and Delete targets, target hiding, and the existing edge and center pane drops.
- Headless Chromium covered the far-right drag menu: visibility before/during/after drag, top/middle/bottom order, hover highlighting, maximize + restore, project-save toast, delete shredding with Undo, and post-drop hiding.
- Headless Chromium covered manual note/table creation, add column/row, empty-pane card addition, table filtering, clearing, sorting, and reload persistence.
- Headless Chromium covered the guided Create flow, typed table creation, right and bottom edge adds, and typed cards in the new panes.
- Headless Chromium covered @ autocomplete, focused-card API context, in-place assistant card updates, highlight classes, update revert, and removal of a new assistant card.
- Headless Chromium covered focused-card meta commentary staying in chat as a chip, click and drag promotion into the project, and explicit same-title updates still applying automatically.
- Headless Chromium covered the Jory/Hello defaults, renaming to a custom assistant name, the chat header showing “<Name> - Chat Assistant”, all branded surfaces updating, persistence across reload, resetting to Jory, the dynamic system prompt identity, and the `X-Title` header.
- Headless Chromium covered the four-pane shell, Projects/Workspace separation, six starter prompts, Work mode filtering, conversation summary creation and search, recent-input reuse, pane collapse/dock, Clear workspace and its reload, archived conversation restore, chat dock/undock, and a clean console.
- Headless Chromium covered the far-left rail, menu stack, OpenRouter-only connect sheet, the Settings hub (Assistant, Appearance, Chat, Layout, Projects), layout presets and add-column from Settings, project creation from Settings, personality persistence and system-prompt injection, Workspace Clear, row/column docking, and project-library collapse.
- Headless Chromium covered hover pane handles, row/column dock actions, drag-snap docking and its overlay, chat/project search filtering, stubbed disk save and open, and a clean console.
- Headless Chromium covered the 0.20.0 recursive Spaces shell: header and rail collapse/expand, click-hold anchor drags, left/right and top/bottom anchoring, collapsed-rail reordering, per-split divider keyboard resize, menu anchoring relative to Workspace, chat dock/undock, legacy preference migration, reload persistence, mobile flat stacking, and a clean console.
- Headless Chromium covered the 0.21.0 Hello launcher: the one-third identity block, six mode pills, one-line suggestion row on desktop, Discover filtering, the New chat reset, and the two-second ghost flight with a 250-microsecond multi-card stagger.
- Headless Chromium covered the radial launcher: seven mode pills, hover/tap opening, the theme- and mode-aware wedge wheel centered on the selected pill, transparent hub, larger labels, ellipsis seeds with caret placement, complete prompt sending, Create card types, Work project actions, outside-click and outer-ring close, keyboard focus, the fixed composer placeholder, mobile fit, and a clean console.
- Headless Chromium covered the 0.23.0 deal flow: a two-second first ghost with 100 ms follow-ups, automatic Workspace expansion, persistent review highlights, auto-accept on the next assistant workspace change, manual-edit acceptance, and a clean console.
- Headless Chromium covered the 0.23.1 fixes: a table tag with a leading title line keeps its real column headers and no header row, nested and triple emphasis render without literal markers, tag-authored note/table/checklist content is plain text, and chat scroll stays pinned through a card response's adaptive ratio change with no scroll-to-top reset.
- Headless Chromium covered the 0.25.0 changes: live theme/mode/intensity preview and revert, light and dark variants, card-tone intensity and mode-aware accents, complete workspace T handles with drag, unified four-pane handling, Harvest Minimal/Balanced/Everything routing, the always-present collapsible side bar, side-chat save/minimize/history, and a clean console.
- Headless Chromium covered the 0.25.1 saturation change: all twelve themes produce distinct hue-tinted surfaces, intensity 0 approaches neutral while 100 raises saturation across backgrounds, panels, accents, glows, and card tones, and light and dark variants retain readable text.
- Headless Chromium verified the 0.19.1 empty-pane save/load path, per-type sanitization of a malformed imported card, failed and successful disk imports, the all-panes-collapsed guard, and a clean console.
- Headless Edge verified the 0.28.0 changes: radial wedges and scrim follow light/dark mode, labels render at 12.5px, the wheel closes when the pointer leaves the outer ring, the lower-case Hello question renders, and a project tab can be dragged to the delete bin, confirmed, and removed while the active project is preserved.
- Headless Edge verified the 0.29.0 conversation/workspace link: two projects with distinct cards, seeded conversations pointing at each project, restoring each conversation switched the workspace to its project and card, New chat created and activated an empty project with the Hello launcher, an unused empty project was reused, and an orphaned conversation created a fresh empty project named after it.
- Headless Edge verified the 0.30.0 conversation-owned workspace model: a fresh load created one empty conversation and no projects, cards persisted in the conversation across reload, New chat created a second empty conversation without a project, Save as project created a project tab containing the conversation, opening the project showed its cards and filtered Conversations, deleting the last project fell back to the conversation, explicit New project created a project without a conversation, and IndexedDB exposed separate `conversations` and `projects` stores.
- Use a real browser and a valid OpenRouter key for final live API and vision smoke testing.
