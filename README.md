# Jory

Jory is a single-file, dark-mode AI companion. It begins as a conversation and turns useful structure into visual project cards.

**Current version:** `0.11.0`

## Run

`index.html` is the entire application. Open it directly or serve it locally:

```powershell
python -m http.server 8765
```

Then open `http://127.0.0.1:8765/index.html`. Use a local HTTP server for IndexedDB and CSP behavior.

Jory uses OpenRouter BYOK. Open **Connect** in the chat header, enter an OpenRouter API key and model ID, and save. The default model is `openai/gpt-4o-mini`.

## Current capabilities

- Conversation-first chat with a simulated thinking state and OpenRouter Chat Completions.
- Multimodal input: attach images and text-based files by picker, paste, or drag-and-drop. Images are sent as OpenRouter `image_url` content parts; text files are inlined as context.
- Automatic project cards from model tags and Markdown: note, checklist, tasks, table, and image.
- Rich, standard Markdown answers in chat, including headings, paragraphs, emphasis, lists, tables, blockquotes, links, images, and fenced code.
- Automatic extraction of Markdown sections into up to 12 project cards: headings and prose become notes, tables become table cards, action/packing lists become checklists, and general lists become notes with bullets. Panel tags remain an optional precise override.
- Broad and suggested prompts lead with a complete answer rather than a thin first draft or a clarifying question.
- Multiple projects as tabs, with new project, rename, save, delete, and switch actions.
- Recursive split-pane project layout with cards as pane tabs.
- Five-zone drag-and-drop plus a keyboard Move to… dialog.
- First-response card dealing into Focus, Duo, Studio, or Quad based on card count; later responses distribute across existing panes.
- Full-axis outer-edge drop previews and panes.
- Drag-to-tray minimization and drag-to-trash deletion with a shred animation and undo.
- Focus, Duo, Studio, Quad, and Columns presets.
- Divider and junction controls with keyboard, pointer, and double-click support.
- Pane tabs, maximize/restore, pane minimize to dock chips, and per-card minimize to a bottom card tray.
- Drag a card tab downward to Minimize it to the tray or drop it on Delete to remove it with an undo toast.
- Layout undo/redo, per-project IndexedDB autosave, and `.jory` project export/import.
- Explicit `Ctrl/Cmd+S` project save alongside the autosave debounce.
- Resizable chat/project shell boundary that gives chat the majority while a project is empty and settles to about one-third once cards exist; each mode has a persisted local ratio.
- Animated start-to-project split, empty-state crossfade, and staggered card/tab lift for newly created cards.
- Start-screen prompts always create a project card, with a deterministic fallback when the model returns no structure.
- Dock/Undock chat as a transient project card.
- Full-width project layout default with a contained option in the Layout popover.

## Project model

- A **project** is an independent saved layout and card set. Projects are shown as tabs in the project bar.
- Project tabs support click-to-switch, double-click or F2 rename, and a close control. The project actions menu adds Save, Rename, Export, Import, and Delete.
- New and imported projects are added as new tabs; importing never replaces the active project.
- Project names are unique. A duplicate name receives a numeric suffix.
- Each project autosaves to IndexedDB and keeps its own cards, layout, undo-independent saved state, and active pane.
- The last project cannot be deleted.
- The prior single-workspace autosave migrates into a project named “My project” on first load.

## Security and persistence

- API keys are never committed or logged. Storage is memory by default, optional tab-scoped session storage, or an optional AES-GCM encrypted device vault with a passphrase.
- Requests go directly from the browser to OpenRouter. There is no Jory server.
- Chat and chat docking are session-only.
- Attachments are session-only. Images and text excerpts are sent only to OpenRouter with the request; they are not written to IndexedDB, included in `.jory`, or logged.
- Attachment limits: 4 per message; 8 MB per image and 12 MB total images; 1 MB, 16,000 characters per text file, and 24,000 characters of text files per message. SVG and unsupported types are rejected.
- Each project autosaves locally in the `jory-projects` IndexedDB database. The active project ID is also local. Project content is included in `.jory` exports and is not encrypted; do not put secrets in cards.
- The legacy `jory-workspace` database is read once for migration and left intact. New writes go only to `jory-projects`.
- Exports use the `jory.project` format version 2. Legacy Jory `jory.workspace` version 1 files remain importable.
- The docked Chat card and chat content are excluded from project persistence and exports.
- Imported projects are validated and ID-remapped before rendering; values render with `textContent`.
- CSP restricts connections to OpenRouter and blocks third-party scripts.

## Repository memory

Read these before changing the project:

- `AGENTS.md` — working rules, invariants, and handoff state.
- `DECISIONS.md` — durable decision log.
- `CHANGELOG.md` — version history.
- `VERSION` — current version.

Every iteration must update the decision log, changelog, and version.

## Branch map

- `main` — integrated line: layout checkpoint, multimodal chat with crafted-card animation, and the tabbed project library.
- `feature/Projects` — project tabs, project library, `.jory` import/export, welcome-first start screen, motion polish, and drag-down targets. Merged into `main`.
- `feature/Chat` — multimodal chat attachments and crafted-card animation. Merged into `main`.
- `feature/layout` — layout checkpoint with the layout, shell, chat docking, card tray, and handoff documentation.
- `features/Global` — parked on the layout checkpoint. No feature work yet.

## Known limitations

- Chat history is global to the session, not stored per project. Switching projects does not clear or branch the conversation.
- The model is not given the active project or restored card content as context.
- Project tabs cannot be reordered or dragged.
- Project deletion is confirmed through a short-lived toast action rather than a modal.
- If IndexedDB is unavailable, the initial project works in memory but creating additional projects may fail.
- Undo is layout-scoped, not text-edit-scoped, and resets when switching projects.
- Minimized cards restore to the active pane rather than their original pane.
- Tabs cannot be reordered inside a pane.
- A drop between pane borders chooses the nearest outer edge rather than inserting at the exact gap position.
- The tray and trash drop targets are pointer interactions; keyboard users use the card menu for minimize/delete and the Move dialog for placement.
- The shred animation delays deletion briefly; reduced motion deletes immediately.
- Chat docking is not persisted; reload returns chat to the side.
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
- Headless Chromium has covered desktop and mobile layout flows, project creation/rename/switch/delete, autosave and reload, chat docking, card minimization/tray behavior, undo/redo, and `.jory` round trips.
- Headless Chromium with a mocked OpenRouter endpoint has covered image and text-file attachments, `text` plus `image_url` content parts, attachment-only pending sends after connecting, previews and removal, user-message thumbnails/file chips, and the fresh-card crafting classes.
- Headless Chromium has covered Focus/Duo/Studio/Quad dealing, later cards distributing across existing panes, drag-to-tray minimization, drag-to-trash shredding with Undo, and full-axis edge-pane drops.
- Headless Chromium has covered rich Markdown responses producing note/table/checklist cards while rendering the full answer in chat, chat-only and poem responses not producing fallback cards, tagged responses, inert raw HTML, code fences, source-to-workspace flight ghosts, and landing pulses on every tab.
- Headless Chromium has covered the Welcome heading, the dominant empty-project split, the one-third project-work split, the starter-prompt card fallback, the animated split in both directions, the empty-state crossfade, and reduced-motion behavior.
- Headless Chromium covered the drag-down Minimize and Delete targets, target hiding, and the existing edge and center pane drops.
- Use a real browser and a valid OpenRouter key for final live API and vision smoke testing.
