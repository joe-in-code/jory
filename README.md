# Jory

Jory is a single-file, dark-mode AI companion. It begins as a conversation and turns useful structure into visual project cards.

**Current version:** `0.9.2`

## Run

`index.html` is the entire application. Open it directly or serve it locally:

```powershell
python -m http.server 8765
```

Then open `http://127.0.0.1:8765/index.html`. Use a local HTTP server for IndexedDB and CSP behavior.

Jory uses OpenRouter BYOK. Open **Connect** in the chat header, enter an OpenRouter API key and model ID, and save. The default model is `openai/gpt-4o-mini`.

## Current capabilities

- Conversation-first chat with a simulated thinking state and OpenRouter Chat Completions.
- Automatic project cards from model tags: note, checklist, tasks, table, and image.
- Multiple projects as tabs, with new project, rename, save, delete, and switch actions.
- Recursive split-pane project layout with cards as pane tabs.
- Five-zone drag-and-drop plus a keyboard Move to… dialog.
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

- `feature/Projects` — current project-work branch. Contains the project tabs, project library, rename/save/delete, and `.jory` project import/export work.
- `feature/layout` — layout checkpoint, and the base for the project work.
- `feature/Chat` — parked on the layout checkpoint. No feature work yet.
- `features/Global` — parked on the layout checkpoint. No feature work yet.
- `main` — pre-layout checkpoint.

## Known limitations

- Chat history is global to the session, not stored per project. Switching projects does not clear or branch the conversation.
- The model is not given the active project or restored card content as context.
- Project tabs cannot be reordered or dragged.
- Project deletion is confirmed through a short-lived toast action rather than a modal.
- If IndexedDB is unavailable, the initial project works in memory but creating additional projects may fail.
- Undo is layout-scoped, not text-edit-scoped, and resets when switching projects.
- Minimized cards restore to the active pane rather than their original pane.
- Tabs cannot be reordered inside a pane.
- Chat docking is not persisted; reload returns chat to the side.
- Project content is local and unencrypted.
- The live OpenRouter path is not exercised by automated tests.

## Verification

- Extract the inline script and run `node --check`.
- Headless Chromium has covered project creation, rename and duplicate-name handling, tab switching, project-specific content, autosave and reload, active-project restore, project-menu save, `.jory` export, modern import, legacy `jory.workspace` import, deletion, and the last-project guard at desktop width.
- Headless Chromium has also covered the Welcome heading, the dominant empty-project split, the one-third project-work split, the startup-prompt card fallback against a mocked chat-only reply, and the absence of fallback cards for ordinary chat prompts.
- Headless Chromium sampled the animated split in both directions, the empty-state crossfade, card/tab lift cleanup, the reverse transition after removing the last card, and reduced-motion behavior.
- Headless Chromium covered the drag-down Minimize and Delete targets, tray restore, shred cleanup, target hiding, and the existing edge and center pane drops.
- Use a real browser and a valid OpenRouter key for final live API smoke testing.
