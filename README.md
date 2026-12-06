# Jory

Jory is a single-file, dark-mode AI companion. It begins as a conversation and turns useful structure into visual workspace cards.

**Current version:** `0.10.0`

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
- Automatic workspace cards from model tags: note, checklist, tasks, table, and image.
- Rich, standard Markdown answers in chat, including headings, paragraphs, emphasis, lists, tables, blockquotes, links, images, and fenced code.
- Automatic extraction of Markdown sections into up to 12 workspace cards: headings and prose become notes, tables become table cards, action/packing lists become checklists, and general lists become notes with bullets. Panel tags remain an optional precise override.
- Broad and suggested prompts lead with a complete answer rather than a thin first draft or a clarifying question.
- Newly generated cards materialize with a restrained staggered animation (tabs, card reveal, and accent sweep); reduced-motion preferences disable it.
- Every card created by a chat response gets its own staggered tab landing pulse, so multi-card answers visibly craft and place all cards, not just the active one.
- A temporary “Crafting N cards” status appears in the workspace header during the sequence and fades when placement finishes.
- New cards lift from the assistant avatar after the chat layout settles and fly to their workspace tab on visible panes, making the source and destination clear; the flight is skipped when the target is offscreen or reduced motion is preferred.
- Recursive split-pane workspace with cards as pane tabs.
- Five-zone drag-and-drop plus a keyboard Move to… dialog.
- First-response card dealing into Focus, Duo, Studio, or Quad based on card count; later responses distribute across existing panes.
- Full-axis outer-edge drop previews and panes.
- Drag-to-tray minimization and drag-to-trash deletion with a shred animation and undo.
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
- Attachments are session-only. Images and text excerpts are sent only to OpenRouter with the request; they are not written to IndexedDB, included in `.jory`, or logged.
- Attachment limits: 4 per message; 8 MB per image and 12 MB total images; 1 MB, 16,000 characters per text file, and 24,000 characters of text files per message. SVG and unsupported types are rejected.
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

- `feature/Chat` — current branch for multimodal chat input and crafted-card animation, based on the layout checkpoint.
- `feature/Projects` — contains the tabbed project library and project-file work on its own branch; not merged into this chat line yet.
- `feature/layout` — layout checkpoint with the layout, shell, chat docking, card tray, and handoff documentation.
- `features/Global` — parked on the layout checkpoint. No feature work yet.
- `main` — pre-layout checkpoint.

## Known limitations

- Undo is layout-scoped, not text-edit-scoped.
- Minimized cards restore to the active pane rather than their original pane.
- Tabs cannot be reordered inside a pane.
- A drop between pane borders chooses the nearest outer edge rather than inserting at the exact gap position.
- The tray and trash drop targets are pointer interactions; keyboard users use the card menu for minimize/delete and the Move dialog for placement.
- The shred animation delays deletion briefly; reduced motion deletes immediately.
- Chat docking is not persisted; reload returns chat to the side.
- Workspace autosave is local and unencrypted.
- Attachments are not persisted across reloads and are not workspace content.
- Image input requires a vision-capable OpenRouter model; otherwise the request fails with an API error.
- Audio, video, and PDF attachments are not supported.
- Large image payloads increase request size and latency.
- Card extraction is heuristic. It uses headings, tables, and lists, may split or merge sections differently than expected, and maps general lists to note cards rather than a separate list type.
- Extraction is capped at 12 cards.
- The model is not given restored workspace content as context.
- `.jory` currently supports format version 1 only.
- Workspace files exported before 0.7 use a retired format and are not importable; local IndexedDB workspaces migrate automatically.
- The live OpenRouter path is not exercised by automated tests; a mocked response verifies the request payload, parsing, and card animation path.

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
- Headless Chromium with a mocked OpenRouter endpoint has covered image and text-file attachments, `text` plus `image_url` content parts, attachment-only pending sends after connecting, previews and removal, user-message thumbnails/file chips, and the fresh-card crafting classes.
- Headless Chromium has covered four-card and three-card first responses dealing into Quad and Studio, later cards distributing across existing panes, drag-to-tray minimization, drag-to-trash shredding with Undo, and full-axis edge-pane drops.
- Headless Chromium has covered rich NYC trip responses producing ten note/table/checklist cards while rendering the full Markdown answer in chat, Markdown-only flight responses producing cards, chat-only and poem responses not producing fallback cards, tagged responses rendering their content in chat, raw HTML remaining inert, code fences rendering, source-to-workspace flight ghosts, and landing pulses on every tab created from a six-card response.
- The crafting sequence was also checked for the visible status pill, the delayed avatar-anchored ghost flight, staggered pulses, mobile behavior, and reduced-motion suppression.
- Use a real browser and a valid OpenRouter key for final live API and vision smoke testing.
