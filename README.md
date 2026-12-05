# Jory

Jory is a single-file, dark-mode AI companion. It begins as a conversation and turns useful structure into visual workspace cards.

**Current version:** `0.7.0`

## Run

`index.html` is the entire application. Open it directly or serve it locally:

```powershell
python -m http.server 8765
```

Then open `http://127.0.0.1:8765/index.html`. Use a local HTTP server for IndexedDB and CSP behavior.

Jory uses OpenRouter BYOK. Open **Connect** in the chat header, enter an OpenRouter API key and model ID, and save. The default model is `openai/gpt-4o-mini`.

## Current capabilities

- Conversation-first chat with a simulated thinking state and OpenRouter Chat Completions.
- Automatic workspace cards from model tags: note, checklist, tasks, table, and image.
- Recursive split-pane workspace with cards as pane tabs.
- Five-zone drag-and-drop plus a keyboard Move to… dialog.
- Focus, Duo, Studio, Quad, and Columns presets.
- Divider and junction controls with keyboard, pointer, and double-click support.
- Pane tabs, maximize/restore, pane minimize to dock chips, and per-card minimize to a bottom card tray.
- Layout undo/redo, local IndexedDB autosave, and `.jory` export/import (`jory.workspace` format).
- Resizable chat/workspace shell boundary with a persisted local ratio.
- Dock/Undock chat as a transient workspace card.
- Full-width workspace default with a contained option in the Layout popover.

## Security and persistence

- API keys are never committed or logged. Storage is memory by default, optional tab-scoped session storage, or an optional AES-GCM encrypted device vault with a passphrase.
- Requests go directly from the browser to OpenRouter. There is no Jory server.
- Chat and chat docking are session-only.
- Workspace cards and layout autosave to local IndexedDB and are included in `.jory` exports. This content is not encrypted; do not put secrets in cards.
- The docked Chat card and chat content are excluded from workspace persistence and exports.
- CSP restricts connections to OpenRouter and blocks third-party scripts.

## Repository memory

Read these before changing the project:

- `AGENTS.md` — working rules, invariants, and handoff state.
- `DECISIONS.md` — durable decision log.
- `CHANGELOG.md` — version history.
- `VERSION` — current version.

Every iteration must update the decision log, changelog, and version.

## Branch map

- `feature/layout` — current checkpoint. Contains the layout, shell, chat docking, card tray, and handoff documentation.
- `feature/Chat` — parked on the layout checkpoint. No feature work yet.
- `feature/Projects` — parked on the layout checkpoint. No feature work yet.
- `features/Global` — parked on the layout checkpoint. No feature work yet.
- `main` — pre-layout checkpoint.

The parked branches intentionally contain no additional commits. Start new capability work from the layout checkpoint.

## Known limitations

- Undo is layout-scoped, not text-edit-scoped.
- Minimized cards restore to the active pane rather than their original pane.
- Tabs cannot be reordered inside a pane.
- Chat docking is not persisted; reload returns chat to the side.
- Workspace autosave is local and unencrypted.
- The model is not given restored workspace content as context.
- `.jory` currently supports format version 1 only.
- Workspace files exported before 0.7 use a retired format and are not importable; local IndexedDB workspaces migrate automatically.
- The live OpenRouter path is not exercised by automated tests; a mocked response verifies the parsing and layout path.

## Open design question

Clean start versus saved state should be handled with a **workspace library**, not a single overwritten autosave slot:

- Store workspaces by ID with a name and timestamp.
- Keep a last-active workspace ID for a “Continue previous workspace” action.
- Cold start shows a small choice: continue, start clean, or open the library.
- “Start clean” creates a new workspace without deleting the old one.
- Chat remains ephemeral; only workspaces persist.

This is not implemented yet. It is the recommended next architectural step.

## Verification

- Extract the inline script and run `node --check`.
- Headless Chromium has covered desktop and mobile layout flows, chat docking, card minimization/tray behavior, undo/redo, autosave reload, and `.jory` round trips.
- Use a real browser and a valid OpenRouter key for final live API smoke testing.
