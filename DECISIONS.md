# Jory — Decision Log

Durable, append-only memory of the material product, design, engineering, and security decisions made in this repository.

- **Current version:** `0.30.0`
- **Last updated:** 2026-12-12
- **Version log:** [CHANGELOG.md](CHANGELOG.md)
- **Maintenance rules:** [AGENTS.md](AGENTS.md)

## How this log works

1. Read this file before changing Jory.
2. Add a new `D-XXX` entry for every material decision during an iteration.
3. Do not delete or silently rewrite history. If a decision changes, add a new entry and mark the old one `Superseded` or `Amended`, referencing the replacement.
4. Update the index and `Last updated` date.
5. Every iteration must also update [CHANGELOG.md](CHANGELOG.md), `VERSION`, and this log before it is considered complete.

Statuses: **Accepted**, **Amended**, **Superseded**.

## Index

| ID | Decision | Status |
| --- | --- | --- |
| D-001 | Product premise: chat-first companion with an automatic visual workspace | Amended by D-062 |
| D-002 | Single-file vanilla HTML/CSS/JS deliverable | Amended by D-014 |
| D-003 | Dark-only premium visual direction | Amended by D-107 |
| D-004 | Two-pane responsive layout | Accepted |
| D-005 | Welcoming zero-state and suggested prompts | Accepted |
| D-006 | Five-panel content system with inline editing | Amended by D-034 |
| D-007 | AI decides when to materialize panels | Accepted |
| D-008 | Split content between conversation and workspace | Accepted |
| D-009 | Initial local simulation instead of an LLM | Superseded by D-012 |
| D-010 | Ephemeral chat and workspace data | Amended by D-019, D-036 |
| D-011 | Direct creative answers instead of guarded follow-up questions | Superseded by D-012 |
| D-012 | OpenRouter Chat Completions as the LLM layer, BYOK | Accepted |
| D-013 | Browser-to-OpenRouter requests with no backend proxy | Accepted |
| D-014 | Narrow network exception and strict CSP | Accepted |
| D-015 | LLM system prompt owns conversation/panel routing | Accepted |
| D-016 | Non-streaming completions with a thinking indicator | Accepted |
| D-017 | In-memory, capped conversation history | Accepted |
| D-018 | Remove the local demo and simulation path | Accepted |
| D-019 | Memory/session-first key storage with an encrypted opt-in vault | Accepted |
| D-020 | Encrypted vault cryptography and passphrase rules | Accepted |
| D-021 | Rendering and secret-handling hardening | Accepted |
| D-022 | Connection status, connect sheet, and pending prompts | Accepted |
| D-023 | Graceful OpenRouter error recovery | Accepted |
| D-024 | User-editable OpenRouter model selection | Accepted |
| D-025 | Accessibility and reduced-motion behavior | Accepted |
| D-026 | Persistent repository memory and semver-style versioning | Accepted |
| D-027 | Accepted prototype limitations and residual risks | Amended by D-039 |
| D-028 | Recursive split-pane workspace with cards as pane tabs | Accepted |
| D-029 | Workspace state, card registry, and DOM reuse | Accepted |
| D-030 | Five-zone tab drag-and-drop with keyboard Move parity | Accepted |
| D-031 | Five lossless workspace presets | Accepted |
| D-032 | Divider pointer, keyboard, and even controls | Accepted |
| D-033 | Unified junction anchors at split crossings | Accepted |
| D-034 | Pane tabs, menus, docking, and maximize behavior | Amended by D-042 |
| D-035 | Layout undo/redo with retained card records | Accepted |
| D-036 | IndexedDB autosave and `.jory` portability | Amended by D-047, D-063 |
| D-037 | Layout accessibility and focus management | Accepted |
| D-038 | Progressive-disclosure layout chrome | Accepted |
| D-039 | Layout-specific limitations and residual risks | Amended by D-065 |
| D-040 | Resizable chat/workspace shell boundary | Accepted |
| D-041 | Chat can dock into the workspace as a transient card | Accepted |
| D-042 | Per-card minimize controls and state | Amended by D-045 |
| D-043 | Shell and chat-docking limitations | Accepted |
| D-044 | Full-width workspace default with a contained option | Accepted |
| D-045 | Minimized cards leave panes for a bottom tray | Accepted |
| D-046 | Layout checkpoint and branch handoff baseline | Accepted |
| D-047 | Jory-native workspace file naming and storage migration | Amended by D-063, D-064 |
| D-048 | Multimodal chat attachments with client-side limits | Accepted |
| D-049 | Draft-first default prompts | Amended by D-053 |
| D-050 | Crafted card animation for generated panels | Amended by D-056 |
| D-051 | Structured-response card recovery and chat cleanup | Amended by D-053 |
| D-052 | Source-to-workspace card flight | Amended by D-057 |
| D-053 | Rich Markdown answers with multi-card extraction | Accepted |
| D-054 | Safe Markdown rendering in chat | Accepted |
| D-055 | Markdown extraction heuristics and card cap | Accepted |
| D-056 | Every chat-created card gets a landing pulse | Amended by D-057 |
| D-057 | Visible crafting status and refined animation timing | Accepted |
| D-058 | Deal new cards into an empty workspace layout | Accepted |
| D-059 | Distribute new cards across existing panes | Accepted |
| D-060 | Full-axis outer-edge drop panes | Accepted |
| D-061 | Drag-to-tray minimize and drag-to-trash shred | Accepted |
| D-062 | Rename workspaces to projects with tabbed project navigation | Accepted |
| D-063 | Project library storage, active project, and legacy migration | Accepted |
| D-064 | `jory.project` version 2 format and import-as-new-project | Accepted |
| D-065 | Project-model limitations and resolved clean-start question | Accepted |
| D-066 | Adaptive start/content chat width | Accepted |
| D-067 | Welcome heading and document title | Amended by D-082 |
| D-068 | Starter prompts always create a card | Accepted |
| D-069 | Animated start-to-project transition and card lift | Accepted |
| D-070 | Drag-down Minimize and Delete targets | Accepted |
| D-071 | Integrate feature/Projects with feature/Chat on main | Accepted |
| D-072 | Far-right drag action menu | Accepted |
| D-073 | Manual cards and explicit layout splits | Accepted |
| D-074 | Table filtering and sorting | Accepted |
| D-075 | @ card mentions and focused context | Accepted |
| D-076 | Assistant card updates, highlighting, and per-card revert | Amended by D-102 |
| D-077 | Meta commentary stays in chat as promotable card suggestions | Accepted |
| D-078 | Edge add controls for columns and rows | Accepted |
| D-079 | Guided create-card flow | Accepted |
| D-080 | Kristy rebrand and the crystallized spark mark | Superseded by D-082 |
| D-081 | Kristy-native storage with Jory compatibility | Accepted |
| D-082 | Hello hero and customizable Jory companion name | Accepted |
| D-083 | Three-pane shell with conversations, collapse, and docking | Accepted |
| D-084 | Local conversation summaries, transcript restore, and recent inputs | Accepted |
| D-085 | Clear workspace and Hello launcher modes | Accepted |
| D-086 | Pane handles, hover actions, and drag/snap docking | Accepted |
| D-087 | Search in chat, conversations, projects, and cards | Accepted |
| D-088 | Disk-linked projects and individual card downloads | Accepted |
| D-089 | Projects and Workspace as separate atomic panes | Accepted |
| D-090 | Menu stack and built-in assistant personalities | Accepted |
| D-091 | Launcher spacing, Work mode, and workspace Clear | Accepted |
| D-092 | Transactional disk import and project activation rollback | Accepted |
| D-093 | Durable empty panes in autosave and project files | Accepted |
| D-094 | Per-type import sanitization and defensive panel normalization | Accepted |
| D-095 | Mention boundaries and off-pane update visibility | Accepted |
| D-096 | Recursive Spaces shell with relative anchoring | Accepted |
| D-097 | Drop Menu and Tray remain contextual overlays | Accepted |
| D-098 | Hello launcher hierarchy and New chat | Accepted |
| D-099 | Two-second ghost flight with microsecond multi-card stagger | Amended by D-102 |
| D-100 | Radial mode starters; seven mode pills | Amended by D-101 |
| D-101 | Ellipsis primer seeds and a fixed composer placeholder | Accepted |
| D-102 | Deal timing, workspace reveal, and persistent review highlights | Accepted |
| D-103 | Table grid normalization and plain-text tag cards | Accepted |
| D-104 | Scroll stability across shell renders and adaptive ratios | Accepted |
| D-105 | Token-conservative agent output | Accepted |
| D-106 | Product and documentation repository roles | Accepted |
| D-107 | Soft-tone global themes and per-card tones | Amended by D-112 |
| D-108 | Four-space shell junction handles | Accepted |
| D-109 | Chat modes and the plan rail | Amended by D-114 |
| D-110 | Collaboration content-building ranges | Superseded by D-114 |
| D-111 | Side chats with save and history import | Amended by D-115 |
| D-112 | Live appearance preview, intensity, and light/dark variants | Amended by D-116 |
| D-113 | Complete workspace T-junction coverage | Accepted |
| D-114 | Harvest replaces collaboration ranges | Accepted |
| D-115 | Always-present collapsible side bar | Accepted |
| D-116 | Saturation-driven palette variation | Accepted |
| D-117 | Harvest None level and shade-matched card titles | Accepted |
| D-118 | Far-left menu rail, Settings hub, and Assistant name | Accepted |
| D-119 | Theme-aware radial, outer-ring dismissal, and project drag-delete | Accepted |
| D-120 | Conversation-linked workspaces and empty New chat | Superseded by D-121 |
| D-121 | Conversation-owned workspaces and explicit projects | Accepted |

---

## D-001 — Product premise: chat-first companion with an automatic visual workspace

- **Date:** 2026-12-05
- **Status:** Amended by D-062
- **Decision:** Jory is a conversation-first AI companion. Conversation is the primary interface; structured workspace panels are materialized from the conversation. Authentication, databases, collaboration, multi-workspace, agents, RAG, memory systems, plugins, kanban, and infinite canvases are out of scope.
- **Amendment:** D-062 renames the user-facing concept to “projects” and adds a small local project library. Collaboration, accounts, agents, RAG, and other server-backed management features remain out of scope.
- **Why:** The product brief defines the defining moment as “a conversation that becomes visible structure.” Scope discipline keeps the prototype focused on that moment.
- **Consequences:** The chat is always the entry point. Workspace panels are derivative artifacts, not a second authoring surface. Product management features must not be added by default.

## D-002 — Single-file vanilla HTML/CSS/JS deliverable

- **Date:** 2026-12-05
- **Status:** Amended by D-014
- **Decision:** Ship Jory as one `index.html` file using vanilla HTML, CSS, and JavaScript. No frameworks, build step, package manager, CDN libraries, or external UI dependencies. The original brief also prohibited network dependence.
- **Why:** Maximum portability and a self-contained artifact that can be opened directly or hosted statically.
- **Consequences:** All markup, styling, icons, and behavior live inline. Avoid dependencies that would require a build or remote fetch. The later OpenRouter integration is the only approved network exception.

## D-003 — Dark-only premium visual direction

- **Date:** 2026-12-05
- **Status:** Amended by D-107
- **Decision:** Use a dark-only interface with a warm sand accent, warm off-white text, serif display typography, system sans-serif body text, large radii, soft shadows, restrained borders, subtle gradients, and calm motion. Avoid enterprise dashboards, Bootstrap patterns, developer-tool density, and clutter.
- **Amendment:** D-107 keeps the dark-first premium language but replaces dark-only with twelve soft-tone palettes and a shared token system; Ember remains the default.
- **Why:** The requested emotional target was elegant, modern, premium, welcoming, calm, and focused, inspired by Claude, Notion, Arc, Linear, and Apple.
- **Consequences:** No light mode. Typography, spacing, and motion are part of the product quality bar. New UI must follow the established visual language.

## D-004 — Two-pane responsive layout

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Desktop uses a chat pane on the left and a workspace pane on the right, with independently scrolling content. Mobile stacks chat above workspace. The composer remains reachable at the bottom of the chat.
- **Why:** The side-by-side layout makes the conversation-to-workspace transformation visible without navigation.
- **Consequences:** The workspace must feel alive while chat updates. Responsive behavior cannot collapse the product into a generic single feed.

## D-005 — Welcoming zero-state and suggested prompts

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** First load shows the Jory mark, the word “Jory,” the headline “Start here.,” the product description, a chat composer, and suggested prompts: Plan my week, Organize a project, Take meeting notes, Plan a camping trip, and Brainstorm ideas. The empty workspace uses an inviting orbit/spark illustration and explanatory copy rather than a blank panel area.
- **Why:** The first screen must explain the product immediately and invite the first thought.
- **Consequences:** The zero-state is part of the brand experience. Once the conversation begins, the hero collapses out of the way.

## D-006 — Five-panel content system with inline editing

- **Date:** 2026-12-05
- **Status:** Amended by D-034
- **Decision:** Support five panel types: Note, Checklist, Tasks, Table, and Image. Panels support editable titles/fields, collapse/expand, delete, and smooth entry/removal animation. Checklists support nesting, adding root and child items, editing, deleting, checkboxes, and collapsing parents. Tasks support editable Task/Status/Priority/Due Date rows, adding/deleting rows, and status/priority styling. Tables support editable headers and cells, adding rows/columns, and deleting rows/columns. Images support preview, title, description, and notes with a graceful fallback when the image fails.
- **Why:** These types cover notes, packing plans, meeting notes, comparisons, and mood/reference images without becoming a project-management suite.
- **Consequences:** Panel interactions are inline rather than modal. The card types and content renderers remain, but D-028 and D-034 replace the original vertical stack with tabs inside recursive panes. Rich text for notes is limited to a lightweight bold/italic/list toolbar.

## D-007 — AI decides when to materialize panels

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Jory, not the user, decides whether a thought should become a note, checklist, tasks panel, table, or image. There is no primary “new panel” UI. The model emits structured tags; the client parses and renders them.
- **Why:** The requested defining behavior is that users never have to ask themselves whether to make a note, checklist, or table.
- **Consequences:** The tag contract and system prompt are product-critical. Any change to panel output must be reflected in both the prompt and the parser.

## D-008 — Split content between conversation and workspace

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Questions, discussion, brainstorming, explanations, advice, casual conversation, and creative writing stay in the chat. Notes, plans, checklists, comparisons, and task tracking become workspace panels. The workspace is for structured content, not a duplicate transcript.
- **Why:** Automatic organization is only trustworthy if it does not over-organize.
- **Consequences:** The LLM prompt explicitly forbids forcing structure onto simple or creative requests. Prose and panel content should not duplicate each other.

## D-009 — Initial local simulation instead of an LLM

- **Date:** 2026-12-05
- **Status:** Superseded by D-012
- **Decision:** The first prototype used a deterministic local parser and canned demo responses rather than an API. Specific prompts produced curated panels, and `<note>`, `<checklist>`, `<tasks>`, `<table>`, and `<image>` tags were parsed from user text.
- **Why:** The original brief required simulated AI behavior with no real API calls, allowing the interaction and design to be validated offline.
- **Consequences:** The initial build was fully network-independent. This was temporary and did not satisfy arbitrary user requests; it was replaced by the LLM layer in D-012.

## D-010 — Ephemeral chat and workspace data

- **Date:** 2026-12-05
- **Status:** Amended by D-019, D-036
- **Decision:** Do not persist conversations or workspace panels. No database, account, server-side memory, or local chat history. Reloading the page resets the session.
- **Why:** Persistence, collaboration, and memory systems were explicit non-goals; the prototype should feel private and local.
- **Consequences:** Chat remains ephemeral. The key vault (D-019) and the local workspace autosave introduced by D-036 are deliberate, scoped exceptions. Workspace content now survives reload in browser storage; it is never sent to a Jory server.

## D-011 — Direct creative answers instead of guarded follow-up questions

- **Date:** 2026-12-05
- **Status:** Superseded by D-012
- **Decision:** Improve the local simulator so creative requests such as “write a poem about Jory” return the requested work rather than a generic request for more context. Add a poetry path and make generic replies less deflection-oriented.
- **Why:** User testing showed the companion felt too constrained when a prompt was not already a structured planning task. Jory should produce a result even when the input is not “ideal” structure.
- **Consequences:** Content routing must never be used as an excuse to refuse a reasonable request. This principle carried forward into the LLM prompt.

## D-012 — OpenRouter Chat Completions as the LLM layer, BYOK

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Replace the simulation with OpenRouter Chat Completions at `https://openrouter.ai/api/v1/chat/completions`. The user supplies their own OpenRouter API key (BYOK). The model defaults to `openai/gpt-4o-mini` and is configurable. There is no Jory backend or shared key.
- **Why:** The user requested a real LLM-backed companion with BYOK and OpenRouter support. Direct BYOK avoids operating a server-side secret store.
- **Consequences:** Jory now requires network access and a valid key. Model choice and credit availability belong to the user. Local demo responses are no longer the source of truth.

## D-013 — Browser-to-OpenRouter requests with no backend proxy

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Send `fetch` requests directly from the browser to OpenRouter with the user’s `Authorization: Bearer` header. Do not add a proxy or backend. OpenRouter’s CORS preflight was verified to allow this endpoint, `Authorization`, `Content-Type`, and `X-Title`.
- **Why:** The product is a single static file, and a proxy would require infrastructure that contradicts the deliverable. Direct calls keep the key between the browser and OpenRouter.
- **Consequences:** The key exists in browser memory during a session and is subject to browser/XSS trust boundaries. Security hardening in D-019 through D-021 is mandatory to keep this acceptable.

## D-014 — Narrow network exception and strict CSP

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Amend the original no-network rule to allow only OpenRouter calls. Add a Content Security Policy that disables default fetches, allows inline styles/scripts, limits connections to `https://openrouter.ai`, limits images to data/HTTPS/self, and blocks third-party scripts. Add `referrer: no-referrer`.
- **Why:** The LLM requires one network destination; the rest of the app should remain locked down.
- **Consequences:** New API hosts, external fonts, analytics, or CDN libraries require an explicit future decision and a CSP update. The CSP is part of the security model, not decoration.

## D-015 — LLM system prompt owns conversation/panel routing

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Put Jory’s voice, content routing, panel formats, and output constraints in a system prompt. The prompt defines the exact `note`, `checklist`, `tasks`, `table`, and `image` tags, requires plain text with no markdown or code fences, limits panel creation to genuinely structured content, caps panels at three per reply, and gives routing examples. The client parser remains responsible for rendering.
- **Why:** The LLM must decide when structure is useful, while the deterministic renderer keeps the workspace stable.
- **Consequences:** Structured output depends on model instruction-following. A malformed tag may fail to render. Parser tolerance for tabs, pipes, bullets, and indentation is part of the contract.

## D-016 — Non-streaming completions with a thinking indicator

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Use non-streaming chat completions. Show the animated typing indicator while waiting, then parse and render the complete response. Request profile: `temperature: 0.72`, `max_tokens: 1800`, `X-Title: Jory`, and a 65-second timeout.
- **Why:** Streaming raw tag markup into the chat would flicker and complicate reliable panel extraction. A complete response is safer for the core transformation.
- **Consequences:** Perceived latency is higher than streaming. Any future streaming work must preserve hidden tag parsing and avoid showing markup.

## D-017 — In-memory, capped conversation history

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Keep conversation history in memory only and send a system prompt plus the most recent messages, capped at roughly 22,000 characters. Do not persist history to storage or a server.
- **Why:** Continuity matters for natural conversation, but persistence and a memory system are out of scope. A cap bounds token cost.
- **Consequences:** Reload resets context. Very old turns are dropped from API context but may remain visible in the current chat DOM until reload.

## D-018 — Remove the local demo and simulation path

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Remove the local canned demos, tag-message simulation, poetry generator, and intent matcher from the project. The send path now calls OpenRouter exclusively.
- **Why:** Keeping two response engines would create ambiguous behavior, duplicate maintenance, and the false impression that Jory can answer arbitrary prompts without a key.
- **Consequences:** A key is required to receive a response. The panel renderer and parser remain because they interpret real model output.

## D-019 — Memory/session-first key storage with an encrypted opt-in vault

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** The API key is held in memory by default. The user may opt into tab-scoped `sessionStorage`; closing the tab forgets it. The user may separately opt into an encrypted persistent vault. Do not store the key in plaintext in `localStorage`. “Forget key” removes session and persistent copies.
- **Why:** The user required secure key storage in a purely client-side app. Memory plus session scope reduces exposure, while an encrypted vault supports continuity without plaintext at rest.
- **Consequences:** Default sessions require re-entry after reload. Persistent use requires a passphrase. There is no server-side recovery.

## D-020 — Encrypted vault cryptography and passphrase rules

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Encrypt the saved key with AES-GCM 256-bit using a PBKDF2-SHA256-derived key at 310,000 iterations, a random 16-byte salt, and a random 12-byte IV. Require a passphrase of at least 10 characters. Do not store the passphrase. A locked vault requires the passphrase after reload.
- **Why:** Provide meaningful at-rest protection if browser storage is inspected. PBKDF2 and AES-GCM are available through Web Crypto with no external dependency.
- **Consequences:** Passphrases are unrecoverable. The vault is only available in a secure context where `crypto.subtle` exists. Tampered ciphertext fails authentication and is rejected.

## D-021 — Rendering and secret-handling hardening

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Render user and model content with `textContent`, never as HTML. Use static inline SVG only for icons. Restrict image panel URLs to HTTP(S). Mask the key input, offer show/hide, clear it after saving/closing, and never log or include it in chat history. The key is only sent in the request authorization header. Use the CSP from D-014.
- **Why:** Model output and user input are untrusted. The key must not leak through rendering, logs, prompts, or errors.
- **Consequences:** Rich text is limited to DOM editing in notes and is not round-tripped through model output. Future features must preserve text-only rendering unless a reviewed sanitizer is added.

## D-022 — Connection status, connect sheet, and pending prompts

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Show connection state in the chat header and a connect hint in the hero. If a user sends without a key, open the connect sheet and hold the message; send it automatically after connecting or unlocking. The sheet includes key, model, optional session persistence, optional encrypted persistence, vault unlock, and forget-key actions.
- **Why:** A BYOK product must make the key requirement obvious without blocking exploration of the interface. A pending prompt prevents the first action from being lost.
- **Consequences:** Closing the sheet discards the pending prompt. The sheet must remain usable on mobile and with keyboard navigation.

## D-023 — Graceful OpenRouter error recovery

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Map common OpenRouter failures to calm, specific messages (401/403 key rejected, 402 credits, 404 model not found, 429 rate limit, timeout, network failure). Show an “Open connection settings” action. On failure, remove the failed user turn from API history so it cannot pollute a retry, while leaving the visible chat intact.
- **Why:** A production-feeling AI surface must fail without exposing raw stack traces or confusing the conversation.
- **Consequences:** The user may need to retype a failed message. Error text is truncated and never includes the key.

## D-024 — User-editable OpenRouter model selection

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Provide a free-text model field with a small datalist of common OpenRouter model IDs. Default to `openai/gpt-4o-mini`. Do not fetch the live model catalog in this iteration. Persist the selected model as a non-secret preference.
- **Why:** Model IDs and availability change; a free-text field avoids hard-coding an incomplete or stale catalog while still offering guidance.
- **Consequences:** The user is responsible for choosing a valid model ID. A 404 error directs them back to settings. A future iteration may add a live, searchable model picker.

## D-025 — Accessibility and reduced-motion behavior

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Provide ARIA labels for icon-only controls, dialog semantics, checkbox roles, keyboard submission, Escape-to-close, focus restoration, and a reduced-motion media query. Keep focus styles visible outside inline editing fields.
- **Why:** A premium interface must remain usable with a keyboard and assistive technology.
- **Consequences:** New controls need labels and focus behavior. Animation must degrade safely under `prefers-reduced-motion`.

## D-026 — Persistent repository memory and semver-style versioning

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Maintain this decision log, a `CHANGELOG.md` version log, a `VERSION` file, and `AGENTS.md` maintenance rules in the repository. Every iteration must add material decisions, add a dated version entry, and bump `VERSION`. Versions are semver-style: patch for fixes/docs, minor for user-facing capabilities, major for incompatible changes; `0.x` denotes the prototype.
- **Why:** Session context is otherwise lost between agents and humans. The repository should be the durable project memory.
- **Consequences:** A change is not complete until the logs and version are updated. Historical entries are preserved; superseded decisions are linked rather than deleted. Retroactive version assignments for the initial build session are recorded in CHANGELOG.

## D-027 — Accepted prototype limitations and residual risks

- **Date:** 2026-12-05
- **Status:** Amended by D-039
- **Decision:** Accept the following known limitations for this prototype: client-side BYOK remains vulnerable to compromised JavaScript/XSS despite CSP; responses are non-streaming; model instruction-following may produce malformed panels; chat/workspace data is not persistent; there is no live model catalog; and a full browser smoke test was not available in this environment because Chromium was not installed.
- **Why:** These limits are consistent with a single-file static prototype and are preferable to adding a backend or unverified complexity.
- **Consequences:** Revisit these limitations before calling the product production-ready. Any mitigation that adds infrastructure or dependencies requires a new decision and version entry. Workspace persistence and browser testing were subsequently added; see D-036 and D-039.

## D-028 — Recursive split-pane workspace with cards as pane tabs

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Replace the vertical panel stack with a recursive split-pane tree. Each split is horizontal or vertical; each leaf is a pane; each pane contains cards as tabs with one active card visible. A single pane is a valid tree. The outer chat/workspace shell and the five card types remain.
- **Why:** The requested layout capability is spatial, not a list. A recursive tree supports one pane, side-by-side panes, stacked panes, and nested layouts without a separate grid engine.
- **Consequences:** A workspace can hide cards behind tabs, so pane tabs must stay visible and keyboard accessible. The layout state, not the DOM, becomes the source of truth.

## D-029 — Workspace state, card registry, and DOM reuse

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Model the workspace as a root split tree, a pane map keyed by pane ID, a card registry keyed by card ID, a docked-pane list, a maximized-pane ID, and an active pane. Render panes and tabs from that state, but keep each card's existing DOM node in the registry and reattach it when it becomes active. New AI cards are appended to the active pane as tabs.
- **Why:** Rebuilding card content on every structural change would risk losing typed content, selection, and scroll state. Stable card IDs make moves, presets, undo, and persistence deterministic.
- **Consequences:** Structural rendering may rebuild panes and tab bars, but card bodies are reused. Card content edits update the card model in place.

## D-030 — Five-zone tab drag-and-drop with keyboard Move parity

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Tabs are pointer-draggable. Each target pane exposes five drop zones: left, right, top, bottom, and center. Center adds the card as a tab; an edge splits the target pane and moves the card to the new side. All five zones show a visual preview, with the active zone highlighted. The source pane's center is a no-op, and its edges are only available when it contains more than one card. A keyboard Move to… dialog provides the same destination/placement choices.
- **Why:** Dragging is fast for pointer users, while a structured Move dialog keeps the layout fully operable without a pointer.
- **Consequences:** Dragging a pane's last card to itself cannot split it. Dropping a card from an emptied pane collapses that pane without deleting content.

## D-031 — Five lossless workspace presets

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Provide five named presets: Focus, Duo, Studio, Quad, and Columns. Applying one collects every referenced card, including cards in docked panes, distributes them in stable order across the preset's panes, clears docking and maximize state, and creates a fresh split tree. The operation is undoable and must not lose any card.
- **Why:** Presets give users a confident way to restructure the workspace without manually rebuilding it.
- **Consequences:** Presets may produce fewer panes than their nominal shape when there are fewer cards. Card content is never rewritten by a preset.

## D-032 — Divider pointer, keyboard, and even controls

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Splits use a 10px divider with pointer dragging, a focusable separator role, ARIA value text, arrow-key adjustment, Shift for larger steps, Home/End for limits, and Enter or double-click to reset to an even split. Ratios are clamped against a minimum pane size of roughly 150px horizontally and 110px vertically.
- **Why:** The split must feel direct and must remain usable without a mouse.
- **Consequences:** Dragging updates grid ratios in place without rebuilding card DOM. Extremely small containers clamp to the most even feasible ratio.

## D-033 — Unified junction anchors at split crossings

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Perpendicular parent/child splits expose a junction handle where their dividers meet. A normal junction adjusts the parent and child ratios together; when both children of a split are perpendicular splits with matching ratios, a single unified handle is rendered at the four-pane crossing and adjusts the parent and both child ratios. Drag, arrow keys, Enter, and double-click are supported; even resets all involved ratios to 0.5.
- **Why:** Dragging one seam at a time is tedious at a crossing. A unified anchor matches the visual intersection and moves the whole crossing coherently.
- **Consequences:** When child ratios diverge, the unified handle is replaced by separate junction handles. Junction changes are undoable and autosaved.

## D-034 — Pane tabs, menus, docking, and maximize behavior

- **Date:** 2026-12-05
- **Status:** Amended by D-042
- **Amends:** D-006
- **Decision:** A tab click activates its card, a double-click maximizes or restores the pane, and a right-click opens a card/pane menu. To reduce chrome in narrow panes, each pane exposes a single overflow menu rather than separate minimize and maximize buttons. The menu contains Move to…, Rename card, Collapse/Expand card, Delete card, Minimize pane, and Maximize/Restore pane. Minimized panes become dock chips that preserve their cards; restoring a chip reinserts the pane into the layout. Maximized panes render alone while the tree remains intact.
- **Why:** Tabs and pane actions were competing for horizontal space, especially after splitting. One menu keeps the tab strip readable while retaining every action.
- **Consequences:** Minimize and maximize are discoverable through the menu (and maximize through double-click). Rename is available from the menu or F2. Card collapse is a per-card state; delete is undoable. D-042 later adds a direct active-card minimize control while keeping the overflow menu.

## D-035 — Layout undo/redo with retained card records

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Snapshot the layout tree, panes, docked panes, maximized pane, and active pane before structural layout actions. Keep up to 30 snapshots with redo support. Keep card records in memory even when they leave the visible layout so deleting, importing, or moving a card can be undone without reconstructing its content. Expose header buttons and Ctrl/Cmd+Z, Shift+Ctrl/Cmd+Z, and Ctrl/Cmd+Y.
- **Why:** Layout experimentation must feel safe. Deep-copying card DOM would break focus and content; snapshotting layout while retaining card records is lighter and preserves edited content.
- **Consequences:** Undo is layout-scoped and does not revert text edits or tab activation. Card content records for orphaned cards remain in memory for the session. Undo history is not persisted across reload.

## D-036 — IndexedDB autosave and `.jory` portability

- **Date:** 2026-12-05
- **Status:** Amended by D-047, D-063
- **Amends:** D-010
- **Decision:** Autosave the workspace to IndexedDB with a debounce, and expose Export `.jory` / Import `.jory` actions. The workspace includes the layout and referenced card data with a format/version envelope. Imports are validated, IDs are remapped to avoid collisions, and unreferenced cards in an imported file are preserved by attaching them to a new pane. Import replaces the current layout but is undoable. Chat history remains memory-only.
- **Why:** The requested layout feature needs recovery across reloads and a portable way to move a workspace.
- **Consequences:** Workspace content now persists locally. Imported files are untrusted; rendering remains text-only. Workspace content in IndexedDB and exported files is not encrypted, so users should not put secrets in cards.

## D-037 — Layout accessibility and focus management

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Use roving-tabindex tab lists, ARIA tab/tabpanel/region/separator/menu/dialog roles, labelled controls, keyboard-operable Move and layout dialogs with focus traps, focus restoration, visible focus rings, reduced-motion support, and explicit focus placement after structural actions. The tab context menu opens with Shift+F10 or the Context Menu key; F2 renames; arrows resize dividers and junctions.
- **Why:** The layout is only as good as its keyboard and assistive-technology behavior.
- **Consequences:** New controls need labels and focus behavior. Pointer-only gestures must retain a keyboard route.

## D-038 — Progressive-disclosure layout chrome

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Keep the first screen simple. Hide undo, redo, layout, and restore controls while the workspace is empty. Preserve the existing hero and inviting workspace empty state; add only a subtle “Import a saved workspace” link for restoring a workspace before any cards exist. New AI cards open in the active pane as tabs rather than automatically imposing a multi-pane layout.
- **Why:** The product should feel calm before content. The layout engine is power available when there is something to arrange, not permanent control-panel clutter.
- **Consequences:** Users discover presets after content exists. Auto-arranging new cards remains an explicit user choice through presets or drag.

## D-039 — Layout-specific limitations and residual risks

- **Date:** 2026-12-05
- **Status:** Amended by D-065
- **Amends:** D-027
- **Decision:** Accept these known layout limitations: narrow panes scroll internally and can make wide tables horizontal; cards cannot be reordered inside a tab strip (center-drop is a no-op for the same pane); restoring a docked pane appends it at the root rather than its original position; undo covers layout state, not text edits or tab activation; workspace autosave is unencrypted local storage; the model is not given the restored workspace as context; `.jory` is version 1 only; and browser testing was automated at desktop and mobile widths without a live OpenRouter API key.
- **Why:** These are acceptable tradeoffs for a single-file prototype and avoid adding a backend or a second persistence layer.
- **Consequences:** Revisit before production. Any encrypted workspace storage, server-backed sync, tab reorder, AI workspace awareness, or import migration requires a new decision and version entry.

## D-040 — Resizable chat/workspace shell boundary

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Add an 8px vertical separator between the chat shell and the workspace. It supports pointer drag, arrow keys (Shift for larger steps), Home/End, and Enter/double-click for an even 50/50 split. Enforce minimum widths of roughly 340px for chat and 360px for workspace. Persist the non-secret split ratio in `localStorage`. The divider exposes separator ARIA values and is hidden when the shell stacks on mobile or when chat is docked.
- **Why:** The chat/workspace balance is a core reading preference, and a fixed 46/54 split cannot serve every screen or task.
- **Consequences:** The app shell uses a three-column grid on desktop. The workspace no longer owns the boundary border. The ratio survives reload but is not included in `.jory` exports.

## D-041 — Chat can dock into the workspace as a transient card

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Add a Dock/Undock chat control in the chat header and a matching Undock action in the chat card menu. Docking moves the live chat DOM into the active pane as a special “Chat” card, hides the left shell, and expands the workspace to full width. Undocking removes the chat card reference, prunes empty panes, and returns the live chat DOM to the shell. Docking is a layout action and is undoable within the session. If the destination pane already exists and is narrower than 360px, docking maximizes that pane.
- **Why:** Sometimes the chat and workspace need to share the same canvas; sometimes the user needs the full workspace. Reusing the live chat DOM preserves the conversation without duplicating message state.
- **Consequences:** The chat card counts as a card while docked. Chat history remains memory-only. The docked chat is excluded from workspace autosave and `.jory` exports; reloading or importing returns chat to the shell. A docked chat card can be moved, minimized, and maximized through normal card/pane actions.

## D-042 — Per-card minimize controls and state

- **Date:** 2026-12-05
- **Status:** Amended by D-045
- **Amends:** D-034
- **Decision:** Every card can be minimized independently of its pane. Expose a direct Minimize/Restore control in the pane actions for the active card, alongside the existing tab/right-click menu. A minimized card keeps its tab and shows a compact “Card minimized” placeholder with a Restore action. Store the state on the card record and persist it for normal cards. The docked Chat card supports the same state but its minimization is transient.
- **Why:** Collapsing a single card should be a first-class, discoverable action rather than a hidden menu-only behavior, and it must be distinct from minimizing the entire pane.
- **Consequences:** The pane header gains one compact control. The menu labels change from Collapse/Expand to Minimize/Restore. Card minimization is not part of layout undo history, and the docked Chat card never persists its minimized state. D-045 later moves minimized cards out of the pane into a bottom tray, so no minimized placeholder occupies a panel.

## D-043 — Shell and chat-docking limitations

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Accept these limitations: chat docking does not persist across reload and is intentionally excluded from IndexedDB autosave and `.jory` export; reloading or importing returns chat to the shell. Docking auto-maximizes only when an existing target pane is narrower than 360px. The chat/workspace ratio is stored in local browser storage rather than the workspace. The docked Chat card counts toward the workspace card total. Chat content and the docked chat card never enter exports, and chat remains ephemeral.
- **Why:** Chat history is deliberately memory-only, and exporting a live chat card would leak conversation content or restore an empty, confusing card.
- **Consequences:** Users who dock the chat will find it back on the left after a reload. The rest of the workspace layout persists without the Chat tab. Any future chat persistence or export support requires a new decision and security review.

## D-044 — Full-width workspace default with a contained option

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Default the workspace layout to full width, removing the previous 1240px centered cap. Add a “Full-width workspace” checkbox to the Layout popover; turning it off returns to the contained 1240px layout. Persist the non-secret preference in `localStorage`. The preference applies whenever the workspace is shown, but its effect is most visible when chat is docked and the workspace spans the screen.
- **Why:** When chat is docked as a card, the workspace has the entire screen available; an arbitrary centered cap left large unused margins and made the layout feel bounded. A full-width default serves the layout, while the contained mode preserves the original centered composition for users who prefer it.
- **Consequences:** The workspace width is a local UI preference and is not included in `.jory` exports. On narrow screens the layout already consumes the available width. Any change to the full-width behavior must preserve the contained alternative.

## D-045 — Minimized cards leave panes for a bottom tray

- **Date:** 2026-12-05
- **Status:** Accepted
- **Amends:** D-042
- **Decision:** Minimizing a card removes it from its pane entirely and places it in a dedicated bottom card tray. A pane is pruned if minimizing its last card leaves it empty. Tray chips show the card type and title; activating a chip restores the card to the active pane (or creates a pane if none exists) and activates its tab. The minimized-card list (`workspace.minimizedCards`) is the source of truth and is part of layout undo snapshots, IndexedDB autosave, and `.jory` export/import. Legacy cards saved with `collapsed: true` are migrated out of panes into the tray at load. Presets collect minimized cards along with pane and docked cards, redistribute them, and clear the tray.
- **Why:** A minimized card should free its panel for other content instead of leaving an empty placeholder. The tray keeps every card recoverable while preserving the "cards do not occupy panels" promise.
- **Consequences:** Minimized cards are not editable, renameable, or deletable until restored. Restoration goes to the active pane rather than the original pane. The tray is separate from the minimized-pane dock rail and is visible at the bottom of the workspace. The docked Chat card can also be minimized; it remains transient and is filtered from workspace persistence and export. Toasts are offset above visible trays.

## D-046 — Layout checkpoint and branch handoff baseline

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Checkpoint the current layout, shell, chat docking, and card-tray work on `feature/layout` with a clean working tree. Add `README.md` and the repository-state section in `AGENTS.md` as the onboarding summary. Base the parked `feature/Chat`, `feature/Projects`, and `features/Global` branches on this checkpoint so future capabilities start from the same implementation. Do not push without an explicit request.
- **Why:** A fresh chat/dev session should start from a reproducible commit, not an ambiguous working tree or branches based on the pre-layout code. The README and AGENTS state make the handoff legible.
- **Consequences:** `main` remains the pre-layout checkpoint until an explicit merge is requested. The parked feature branches contain no feature work but share the layout baseline. The workspace-library/clean-start question remains the next architectural decision; see `README.md` and `AGENTS.md`.

## D-047 — Jory-native workspace file naming and storage migration

- **Date:** 2026-12-05
- **Status:** Amended by D-063, D-064
- **Amends:** D-036
- **Decision:** Remove the borrowed external project’s naming from Jory’s workspace file, storage, and documentation. The workspace format is now `jory.workspace` with format version 1, and the export extension is `.jory`. UI actions are “Export workspace” and “Import”. The IndexedDB database version is 2 with the `workspaces` store. On upgrade, all legacy stores are enumerated and copied into `workspaces`, so the prior local workspace is preserved. The local loader tolerates the legacy stored payload shape, then autosaves it in the current format. Imported files must use the Jory format; older exported workspace files are not supported. Current code, UI, README, decisions, and changelog use Jory-native terminology.
- **Why:** The workspace export and persistence belong to Jory, not a previous project. Removing the borrowed extension, format string, and terminology prevents product and maintenance confusion.
- **Consequences:** This is a breaking file-format change in the 0.x series. Local workspaces migrate automatically, but previously exported files must be replaced by a current `.jory` export. The legacy IndexedDB stores may remain unused in the browser; new writes go only to `workspaces`. Any future format change needs a new version and migration decision.

## D-048 — Multimodal chat attachments with client-side limits

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Support images and text-based files as chat attachments. Users can choose files, paste images, or drag files onto the composer. Up to four attachments are allowed per message. Images are limited to 8 MB each and 12 MB total, and are sent to OpenRouter as `image_url` content parts containing client-side data URLs. Text files are limited to 1 MB each, 16,000 characters each, and 24,000 characters total, and are inlined into the text content part with a labeled filename. SVG and unsupported file types are rejected. Attachment previews are session-only; they are never written to IndexedDB, imported/exported, or logged. Pending prompts and attachments survive the connect sheet so an attachment-only first message can be sent after connecting.
- **Why:** Multi-modal input is the next meaningful chat capability after text and card output. Doing it client-side keeps Jory backend-free, preserves BYOK, and works with any vision-capable OpenRouter model. Deferring multi-model routing keeps scope focused on one model.
- **Consequences:** The selected model must accept image content parts; non-vision models fail with an OpenRouter error. Large payloads increase latency and request size. Audio, video, and PDF input remain unsupported. Attachments are not project content and disappear on reload. Text file contents and images are untrusted model input, so standard prompt-injection and data-handling cautions apply.

## D-049 — Draft-first default prompts

- **Date:** 2026-12-05
- **Status:** Amended by D-053
- **Decision:** Treat short, broad, or suggested-prompt requests as requests for a complete general first draft. The system prompt instructs the model to create the cards first with sensible defaults, make reasonable assumptions, and ask at most one refinement question after the cards. It must not reply with only a clarifying question when a useful general draft is possible. Attached images and text files are context for the reply; cards are still created only when they add value.
- **Why:** The first interaction should feel productive and self-starting rather than like an intake form. Producing general cards first softens the empty-state transition and gives the user something concrete to edit or refine.
- **Consequences:** The model may make assumptions that the user needs to correct. The existing three-panel cap still applies. The suggested prompt buttons remain unchanged user text; the behavior lives in the system prompt so it applies consistently to any short broad request. Structured brainstorming such as the “Brainstorm ideas” suggestion may now become cards, so the chat-only routing guidance excludes open discussion and creative work rather than all brainstorming.

## D-050 — Crafted card animation for generated panels

- **Date:** 2026-12-05
- **Status:** Amended by D-056
- **Decision:** Mark cards created by a model response as fresh and give them a short, staggered entrance. New tabs fade and rise with an 85 ms stagger; the visible card materializes with a subtle scale, blur, and accent sweep; the active pane gets a brief inset glow. The sequence lasts about 1.6 seconds and applies only to model-generated panels, not to imports, undo/redo, project/workspace switches, or restored content. Existing reduced-motion rules disable the sequence.
- **Why:** The transition between the conversation and the workspace is the product’s core moment. A restrained animation shows that cards are being crafted and placed without adding a loading modal or making the interface feel slow.
- **Consequences:** The animation depends only on CSS and a small in-memory fresh-card set; it does not alter layout state, persistence, or imported content. If the user interacts during the sequence, some animations may replay on the next render within the 1.6-second window. The effect is intentionally subtle and should not be lengthened without a new decision.

## D-051 — Structured-response card recovery and chat cleanup

- **Date:** 2026-12-05
- **Status:** Amended by D-053
- **Decision:** Strengthen the system prompt so travel searches, flight and hotel options, itineraries, schedules, budgets, comparisons, plans, tables, and similar structured requests always create cards, even without an explicit "add to workspace" instruction. Add a client-side recovery pass for the case where the model ignores that rule: if the user's request looks structured and the response contains Markdown structure but no tags, recover up to three panels. Markdown tables become table cards; other structured content becomes a note card. Keep the chat reply to the lead-in paragraph and remove Markdown heading and bold markers from chat display. The fallback requires both a structured-looking request and a structured-looking response, so ordinary conversation and creative writing stay in chat.
- **Why:** A model can omit tags even with explicit routing instructions. Leaving the result in chat only breaks the core promise that structured work appears in the workspace and forces the user to ask again. A bounded local recovery is faster and cheaper than a second model call and works offline from the model's perspective.
- **Consequences:** Fallback cards are less polished than model-authored tags; a flight list may become a note rather than a comparison table unless the response contains a Markdown table. Recovery is capped at three panels and never replaces an existing card. Chat display may lose Markdown emphasis, which is acceptable because Jory's chat format intentionally excludes Markdown. The live model path still needs prompt-level compliance; the fallback is a safety net, not a parser for arbitrary prose.

## D-052 — Source-to-workspace card flight

- **Date:** 2026-12-05
- **Status:** Amended by D-057
- **Decision:** When new cards are created from an assistant response on a wide screen, show a short source-to-destination flight for each card. A temporary fixed-position ghost with the card type icon and title starts at the assistant message's "cards added" link, arcs across the shell, shrinks toward the target pane tab, and fades out. Multiple cards are staggered by 90 ms. The ghost is removed on animation completion or by a timeout. The flight is skipped on narrow screens and whenever `prefers-reduced-motion: reduce` is active. It runs alongside the existing crafted-card entrance.
- **Why:** The transition from conversation to workspace is the product's defining moment. A directional flight makes the origin and destination of each card legible and softens the placement instead of having cards appear teleported.
- **Consequences:** The effect is purely presentational and does not alter layout, persistence, or accessibility. It can overlap the interface briefly, so it is pointer-transparent and short. It depends on the target tab being rendered before the flight starts; if a target cannot be found, that card is skipped silently.

## D-053 — Rich Markdown answers with multi-card extraction

- **Date:** 2026-12-05
- **Status:** Accepted
- **Amends:** D-015, D-049, D-051
- **Decision:** Stop constraining the assistant to a short reply plus a few tagged panels. Ask for the complete, specific answer a high-quality assistant would normally give, and make Markdown the primary response format. The chat remains the full answer. The client extracts multiple cards from ordinary Markdown: headings and paragraphs become note cards, Markdown tables become table cards, action or packing lists become checklists, and general lists become note cards with bullets. Panel tags remain supported as an optional precise override; tagged content also appears in chat. Extraction is capped at 12 cards. Creative writing prompts are excluded from extraction.
- **Why:** Forcing tags and short chat replies produced thin answers for broad requests and made the app feel more restrictive than the underlying model. A detailed answer with automatic structure extraction preserves model quality while still populating the workspace.
- **Consequences:** Chat and cards may contain some of the same material. Extraction is heuristic; it can split one section into several cards or choose a note where a different card would be ideal. The model may still choose to use tags, which are honored. The live model still needs prompt-level guidance to produce a genuinely complete answer.

## D-054 — Safe Markdown rendering in chat

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Render assistant Markdown in chat with a small in-house renderer: headings, paragraphs, inline emphasis, links, images, bullet and numbered lists, task-list markers, tables, blockquotes, horizontal rules, and fenced code. Build DOM nodes with `textContent`; never inject model HTML. Accept only HTTP(S) links and HTTP(S) or base64 image sources. Keep user messages as plain text.
- **Why:** A standard assistant response is Markdown-shaped. Showing raw `###`, `**`, and pipe tables looks broken and undermines the quality of the answer. The renderer makes the richer response legible without adding a Markdown library or weakening the CSP.
- **Consequences:** The renderer is intentionally small and does not implement every Markdown extension. Code blocks and tables are supported, but raw HTML is displayed as text by design. Links open in a new tab with `noopener noreferrer`; external images are subject to the existing CSP and no-referrer policy.

## D-055 — Markdown extraction heuristics and card cap

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Use heading boundaries as the primary section split, with Markdown tables and lists as structure signals. Tables become table cards; sections with task, packing, to-do, shopping, or step-oriented lists become checklists; other lists and prose become note cards. Skip an untitled intro section when other headed sections exist. Create no fallback cards for creative requests. Cap the extracted result at 12 cards and apply the same cap after tag panels are added.
- **Why:** This produces a useful set of cards for a rich trip or project plan without turning every paragraph into a card. Twelve accommodates a detailed multi-section answer while keeping the tab row scannable.
- **Consequences:** The choice between note and checklist is heuristic and may need manual correction. Headings are the strongest extraction signal, so a long answer without headings may produce one note card. The cap is a safety bound, not a claim that the workspace supports unlimited cards.

## D-056 — Every chat-created card gets a landing pulse

- **Date:** 2026-12-05
- **Status:** Amended by D-057
- **Amends:** D-050
- **Decision:** Give every card tab created by a chat response its own staggered landing pulse, regardless of which card is active. Schedule the pulses after rendering at roughly 430 ms plus 85 ms per card, and hold each accent wash for about 520 ms. The pulse runs on both desktop and mobile, including where the source-to-workspace ghost flight is skipped. Reduced motion disables the sequence. The pulse changes only color, background, border, and box shadow; it does not move or resize the tab row.
- **Why:** The earlier sequence visibly animated the active card and the incoming tabs, but the clarification was to soften the creation of *all* cards from the chat. A per-tab landing pulse makes every extracted card read as crafted and placed, without turning the workspace into a distracting slideshow.
- **Consequences:** A response with many cards produces a longer, staggered sequence of subtle pulses; this is intentional and bounded by the extraction cap. The pulse is purely presentational and does not affect layout, persistence, undo, or card data.

## D-057 — Visible crafting status and refined animation timing

- **Date:** 2026-12-05
- **Status:** Accepted
- **Amends:** D-052, D-056
- **Decision:** Make the card-creation sequence legible rather than a quick flash. Delay the flight long enough for the empty-state hero to collapse and the assistant message to settle, then measure the origin from the assistant avatar. Lengthen the ghost flight to 820ms, enlarge the ghost into a mini card with skeleton lines, raise its arc, and stagger it by 90ms per card. Pulse the assistant's “cards added” link to mark the origin. Slow the active-card materialization and shimmer, extend the landing-pulse hold, and show a temporary “Crafting N cards” status in the workspace header while cards are being placed. The status is absolutely positioned so it does not shift layout controls, reports the real card count, and fades out when the sequence ends. Timers scale with card count. Skip the flight only when the target tab is not visible or reduced motion is preferred; mobile keeps the status and landing pulses.
- **Why:** The earlier timings completed in under a second, and the ghost was small enough that the user perceived only a brief flash on the target tabs. A clearer, slightly longer sequence communicates that every card is being crafted and placed without becoming a slideshow.
- **Consequences:** A multi-card response now has a visible ~1.5-2.5 second creation sequence. The status pill is transient workspace chrome and should not become a permanent indicator. The animation remains presentational; card creation, persistence, and accessibility do not depend on it.

## D-058 — Deal new cards into an empty workspace layout

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** When a chat response creates cards and the workspace has no referenced cards, build a fresh layout from the card count: Focus for one card, Duo for two, Studio for three, and Quad for four or more. Create the panes from the matching preset tree, deal cards round-robin into them, set each pane’s active card to its newest card, and activate the pane that received the final card. This replaces the old behavior of putting every new card into one pane.
- **Why:** The first response is the workspace’s first impression. Dealing cards into an appropriate composition makes the workspace feel intentional and uses the existing layout language immediately.
- **Consequences:** The first response can create up to four panes. The card flight and landing pulses target tabs across all of them. Stale empty panes are discarded because the workspace was empty. A single card still uses the Focus layout.

## D-059 — Distribute new cards across existing panes

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** When the workspace already has multiple visible panes and a response creates multiple cards, distribute the new cards round-robin across those panes. Set each affected pane’s active card to the newly dealt card and activate the pane that received the last card. If there is only one visible pane, or only one new card, keep the existing behavior of adding to the active pane. Never create additional panes just to hold chat-created cards.
- **Why:** Reusing the visible panes keeps the workspace stable while still “dealing” a multi-card response across the current composition. It avoids dumping several new tabs into one pane when the user already has a useful layout.
- **Consequences:** New cards may appear in several panes at once, and each pane’s previous active card becomes a background tab. The operation remains a single undoable history step and is autosaved.

## D-060 — Full-axis outer-edge drop panes

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** When a tab is dragged into the workspace background rather than over a pane, show a preview band along the nearest layout edge. Dropping there splits the root along the matching axis and creates a pane spanning the full width (top or bottom) or full height (left or right) of the workspace. The new edge pane receives roughly one-third of the axis. This also applies when the pointer is between pane borders rather than inside a pane.
- **Why:** A drop outside a pane’s boundary should feel like adding a new full-length layer to the board, not like splitting one local pane. The preview makes the destination legible before the drop.
- **Consequences:** A gap drop chooses the nearest outer edge rather than inserting at the exact gap position. The source pane is pruned if it becomes empty. The operation is undoable and autosaved.

## D-061 — Drag-to-tray minimize and drag-to-trash shred

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** While a card tab is being dragged, show a bottom-center Minimize target and a lower-right Delete target over the workspace. Dropping on Minimize sends the card to the card tray through the existing minimize path. Dropping on Delete plays a short shred animation on the drag ghost, then deletes the card through the existing delete path, preserving its undo snapshot and toast. Drop targets are pointer-only visuals; keyboard users continue to use the card menu and Move dialog.
- **Why:** The tray and trash are natural drop destinations, and a shred animation gives deletion a clear, satisfying but restrained consequence. Reusing the existing minimize/delete paths preserves undo, autosave, and accessibility behavior.
- **Consequences:** Deletion is delayed by the shred animation; reduced motion deletes immediately. The drop targets are transient chrome and do not affect layout. Dragging the docked chat tab to Delete undocks it through the existing chat rule rather than deleting chat content.

## D-062 — Rename workspaces to projects with tabbed project navigation

- **Date:** 2026-12-05
- **Status:** Accepted
- **Amends:** D-001
- **Decision:** Rename the user-facing “workspace” concept to “project.” Multiple projects are shown as tabs in a persistent project bar in the workspace header. Each project tab supports click-to-activate, double-click or F2 rename, and a close control. A new-project button creates an empty project without overwriting the current one. A project actions menu exposes Save project, Rename project, Export project, Import project, and Delete project. Explicit save is available with `Ctrl/Cmd+S`; debounced autosave remains. Project names are unique: duplicate new, imported, or renamed names receive a numeric suffix. The last remaining project cannot be deleted. The internal layout state and renderer keep `workspace` naming for continuity; all user-facing copy, the system prompt, and the project bar use “project.”
- **Why:** A single overwritten autosave slot made starting clean destructive and made multiple projects impossible. Tabs are the lightest way to switch between independent layouts while keeping the chat-first shell. This resolves the clean-start architectural question without adding accounts or a server.
- **Consequences:** The workspace header gains one persistent row of chrome, including on first load. Project switching flushes the current project, resets layout undo/redo, and returns a docked chat to the shell because chat remains transient. Project tabs are not draggable or reorderable yet. Chat history is global to the session rather than per project.

## D-063 — Project library storage, active project, and legacy migration

- **Date:** 2026-12-05
- **Status:** Accepted
- **Amends:** D-036
- **Decision:** Store projects in IndexedDB database `jory-projects` version 1, with a `projects` object store keyed by project ID and a `meta` store holding the active project ID. Project IDs use `crypto.randomUUID()` with a timestamp/random fallback so a page reload that resets the layout ID counter cannot reuse an existing project key. Each project record contains `id`, `name`, `createdAt`, `updatedAt`, and its serialized project data. Saves are debounced at roughly 450ms, flushed when switching projects, and attempted on page hide. On first load, if no project exists, read the legacy `jory-workspace` version 2 `workspaces`/`current` record once and migrate it into a project named “My project”; leave the legacy database intact.
- **Why:** Multiple projects require independent records and a remembered active project. Random project IDs eliminate a collision class discovered when `uid` reset on reload and a new project reused an existing key. Reading the old autosave in place preserves prior work without a destructive migration.
- **Consequences:** The previous single workspace becomes one project on first run after upgrade. New writes go only to `jory-projects`; the old database remains unused but untouched. If IndexedDB is unavailable, the app still works in memory, but creating additional projects can fail. The active project is a local preference, not part of an exported project.

## D-064 — `jory.project` version 2 format and import-as-new-project

- **Date:** 2026-12-05
- **Status:** Accepted
- **Amends:** D-047
- **Decision:** Project exports use `format: "jory.project"`, `version: 2`, the project `name`, `exportedAt`, `layout`, and `cards`. The export extension remains `.jory`. Import validates the document, treats it as untrusted, remaps card/pane/split IDs, and creates a new project rather than replacing the active one. Legacy Jory `jory.workspace` version 1 files remain importable and are normalized to the current format; unknown formats and versions are rejected. Imported names come from the file’s `name` or file name and are deduplicated. Empty projects export a valid file.
- **Why:** Importing into a tabbed library should add a project and preserve the current work. Keeping `.jory` avoids breaking the established extension while making the format name match the product vocabulary.
- **Consequences:** Jory 0.7 `.jory` workspace exports remain usable. Imported project content is unencrypted local data and must not contain secrets. Any future format change requires a new version and validation path.

## D-065 — Project-model limitations and resolved clean-start question

- **Date:** 2026-12-05
- **Status:** Accepted
- **Amends:** D-039
- **Decision:** Accept these project-model limitations: chat history and chat docking remain global and session-only, so switching projects does not branch or clear the conversation; the model is not given the active project or its cards as context; project tabs cannot be reordered or dragged; deletion is confirmed with a short-lived toast action rather than a modal; project content remains unencrypted local storage; and IndexedDB-unavailable environments may not support creating additional projects. The former “workspace library / clean start” open question is resolved by D-062 and D-063.
- **Why:** These choices keep a single-file, serverless prototype with predictable local persistence and avoid introducing per-project chat memory, a second backend, or unnecessary UI complexity.
- **Consequences:** Revisit per-project chat, tab reordering, encrypted projects, or a confirmation modal only with a new decision and version entry. The repository memory and README no longer describe the clean-start question as open.

## D-066 — Adaptive start/content chat width

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** Make the chat/project split depend on whether the active project has structured cards. While a project is empty (including the welcome/start screen), the chat pane takes the majority of the shell at a default 68% with the project pane narrowed but above its 360px minimum. Once the active project has at least one card, the chat pane settles to roughly one-third (default 0.34) and the project gets the larger area. Both modes keep the existing 340px chat and 360px project minimums, the keyboard-accessible divider, and window-bounds clamping. Divider drags persist per mode under `jory.chat.startRatio.v1` and `jory.chat.ratio.v2`; the previous `jory.chat.ratio.v1` key is retired so the new one-third content default applies. Double-click resets the current mode to its default. The content-state transition runs on every workspace update, so switching projects or adding/removing the last card changes the split automatically.
- **Why:** The welcome experience should fill the screen, while structured project content should become the primary surface once it exists. A content-aware split avoids a manual step and keeps chat as a companion column during project work.
- **Consequences:** A manual resize in one mode does not change the other. Narrow desktop widths clamp the start pane toward a simple majority, and the stacked layout below 860px is unchanged. The retired v1 ratio preference is not migrated.

## D-067 — Welcome heading and document title

- **Date:** 2026-12-06
- **Status:** Amended by D-082
- **Decision:** Replace the start-screen heading “Start here.” with “Welcome” and change the document title to `Jory — Welcome`. Keep the existing hero copy, icon, and suggested prompts.
- **Why:** The requested wording is warmer and pairs with the chat pane taking the majority of the start screen.
- **Consequences:** Only copy changes; there is no functional or storage impact.

## D-068 — Starter prompts always create a card

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** Treat the five start-screen prompts — “Plan my week”, “Organize a project”, “Take meeting notes”, “Plan a camping trip”, and “Brainstorm ideas” — as guaranteed card-producing prompts. Add an explicit system-prompt rule that they must produce at least one panel and must not answer with only a question or a request for details. Add a client-side fallback in the reply path: if a successful model reply yields zero parsed panels and the user text matches a starter prompt, add a deterministic default card (tasks for the week and project prompts, a meeting-notes template note, an empty camping checklist, and an empty ideas note). Matching is by trimmed, case-insensitive text so the fallback also applies to a prompt held while the user connects a key. The fallback does not run for non-starter prompts or failed API calls.
- **Why:** The model sometimes replied to a starter prompt with a clarifying question and created no structure, which contradicts the start-screen promise that prompts become cards.
- **Consequences:** A starter prompt can produce an empty or templated card when the model supplies no structure; the card is editable and autosaves normally. Ordinary chat prompts retain the existing conversation-versus-structure routing. The system prompt and client fallback must stay in sync if the starter prompt set changes.

## D-069 — Animated start-to-project transition and card lift

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** Animate the shell’s `grid-template-columns` between the empty-project (68% chat) and content (one-third chat) modes with a roughly 580ms ease-out transition. Divider drags and the initial project load remain immediate; a transition guard class is applied only when the content mode actually changes. Crossfade the workspace empty state into the project layout with a 320ms fade and overlay during the first-card transition. Newly created cards and their pane tabs use a staggered lift entrance with a short blur and a soft shimmer; the lift is applied only to cards created by `addPanels`, not to every workspace re-render. `prefers-reduced-motion` skips the crossfade, the card lift, and effectively removes the split transition.
- **Why:** The previous split change snapped from a wide chat pane to one-third in a single frame, and the empty state disappeared instantly, making the first card feel abrupt. The old card entrance was also subtle and replayed whenever the workspace re-rendered. A deliberate transition and a one-time lift make the moment read as structure being created rather than a layout jump.
- **Consequences:** Loading or switching to an existing project does not replay the card-lift entrance for every card; only newly created cards animate. Structural re-renders no longer restart card animations. The split transition uses CSS Grid track interpolation, which current Chromium supports; reduced-motion users get a near-instant layout. The initial load snaps to the saved mode to avoid a delayed layout shift.

## D-070 — Drag-down Minimize and Delete targets

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** Restore the drag-down actions from the feature/Chat line. When a pane-tab drag becomes active, show a centered Minimize target and a right-aligned Delete target at the bottom of the workspace pane, offset above any visible card tray. Hovering either target highlights it and makes it the drop action, taking precedence over the pane’s five drop zones. Dropping on Minimize sends the card to the card tray; dropping on Delete shreds the drag ghost toward the target and deletes the card with undo. Target visibility and active state are cleared on drop, cancel, or pointer release. Windows with `prefers-reduced-motion` skip the shred travel and delete immediately. The existing edge and center pane drops and the keyboard Move dialog remain unchanged.
- **Why:** The drag-down minimize and delete targets existed in the previous feature line but were missing from the project branch, leaving pointer users without the quickest way to minimize or remove a card.
- **Consequences:** The targets are pointer-only and are not focusable; keyboard users continue to use the card menu and Move dialog. The bottom-center and bottom-right regions of the workspace now belong to the Minimize and Delete targets while dragging, so the pane’s bottom drop zone is reachable elsewhere along the bottom edge. The delete flow keeps the tab ghost alive through the shred animation before removing the card.

## D-071 — Integrate feature/Projects with feature/Chat on main

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** Merge the `feature/Projects` line into `main`, combining the tabbed project library, project files, welcome-first start screen, adaptive shell, starter-prompt fallback, start-to-project motion, and drag-down targets with the multimodal chat, Markdown extraction, crafted-card animation, card dealing, distribution, and outer-edge drops from `feature/Chat`. Because the two lines independently used decision IDs D-048 through D-056 for different decisions, keep the chat line’s D-048–D-061 and renumber the project-line decisions to D-062–D-070. The merged app uses both Markdown extraction and optional panel tags, guarantees a card for the five starter prompts, and keeps the project library and per-project persistence. The integrated line is version 0.11.0; future work branches from `main`.
- **Why:** Both feature lines were needed in the mainline. Independent decision numbering after the shared D-047 baseline made a literal append collide; renumbering preserves the history and gives every decision a unique ID.
- **Consequences:** `main` is now the integrated line and `feature/Projects` and `feature/Chat` are merged into it. The merged memory files reference the renumbered project-line decisions. Project-only decisions retain their original content but use D-062–D-070 in the index, body, changelog, and README.

## D-072 — Far-right drag action menu

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** While a card tab is dragged, show a fixed vertical action menu on the far-right edge with three equal-height drop zones that fill the available vertical space: Maximize (top), Save (middle), and Delete (bottom). The menu is a narrow right-edge strip with padding so it only minimally overlaps outer-edge drops. It appears and hides with the existing drag targets and uses the same target styling. Hovering a zone highlights it and makes it the drop action, taking precedence over pane, outer-edge, tray, and trash targets. Dropping on Maximize activates the dragged card and maximizes its pane without toggling an already maximized pane. Dropping on Save calls the project save path and notifies. Dropping on Delete shreds the drag ghost toward the menu’s Delete zone and runs the normal undoable delete. The menu is pointer-only; keyboard users retain the card menu (Maximize pane and Delete card) and the project Save action.
- **Why:** The right-edge menu gives a large, predictable target set for the three most useful card actions without requiring precise pane-edge, tray, or trash drops.
- **Consequences:** The menu occupies a narrow full-height strip on the far-right edge during drag and has priority over existing targets where they overlap. It is transient drag chrome and does not affect layout, persistence, or keyboard flows. The Maximize target maximizes the containing pane, not an individual card beyond its pane.

## D-073 — Manual cards and explicit layout splits

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** Add manual card creation for note, checklist, tasks, and table from the workspace empty state, the Layout popover, and an empty pane. Manual cards use unique titles and skip the crafting sequence. Add Add column and Add row actions that split the active pane (or first leaf) into two equal panes and activate a new empty pane; the empty pane shows an Add a card action. Empty panes are valid layout state until a preset or prune removes them.
- **Why:** Some cards need to start empty, and users need direct control over adding panes instead of relying on card drops.
- **Consequences:** Empty panes may exist in the layout; the card count excludes them. Manual cards participate in undo, autosave, and export. The new pane is placed right/below and becomes active. The workspace remains chat-first, but manual construction is now possible.

## D-074 — Table filtering and sorting

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** Add a filter input and sortable headers to table cards. The filter is a case-insensitive any-cell substring and hides non-matching rows. Clicking a header’s sort button cycles ascending, descending, and unsorted orders using a numeric-aware locale comparison. The filter string and sort `{ column, direction }` are stored on the table panel, validated on normalization, and autosaved/exported. Sorting and filtering are a view over the stored rows; they do not reorder or delete row data. Row deletion maps to the underlying row object, and structural table edits schedule autosave.
- **Why:** Tables need basic inspection tools, and persisting the view preserves the user’s place.
- **Consequences:** Filtered rows are hidden from editing until cleared. A deleted sort column clears or shifts the sort. The table view state is part of project data and import/export but does not change the canonical row order.

## D-075 — @ card mentions and focused context

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** Typing @ in the composer opens an autocomplete of workspace cards (up to six); Enter, Tab, or click inserts `@Title`. On send, card titles are matched longest-first and non-overlapping, and a focused-card Markdown context block is appended to the API user message while the visible chat text stays unchanged. The context is stored in session history and counted in the history budget. The system prompt instructs the model to use focused cards and to update a focused card by returning a panel with the same title and type.
- **Why:** Users need a lightweight way to point the assistant at a specific card without copying content.
- **Consequences:** Duplicate card titles resolve to the first card; exact titles are required. Focus context is capped at roughly 6,000 characters and is session-only. Card content is sent to OpenRouter with the message; no server memory is added.

## D-076 — Assistant card updates, highlighting, and per-card revert

- **Date:** 2026-12-06
- **Status:** Amended by D-102
- **Decision:** When an assistant reply panel’s title matches a focused card, update that card in place while preserving its ID and snapshot the previous panel. Activate the card’s pane and card and highlight the updated tab and card for about 2.2 seconds. New assistant cards record a create change. The card menu exposes Revert assistant change for updates (restores the snapshot) and Remove assistant card for new cards (deletes with undo). Manual edits clear the pending assistant change. Assistant change snapshots are session-only and are not serialized.
- **Why:** Focused edits should not create duplicate cards, users should see what changed, and a single unwanted assistant change should be reversible without undoing everything.
- **Consequences:** Only the latest assistant change per card is retained. Updates require the model to return the same title and type. Highlights are transient and session-only. The jump label reports updates when no new cards are created.

## D-077 — Meta commentary stays in chat as promotable card suggestions

- **Date:** 2026-12-06
- **Status:** Accepted
- **Amends:** D-075, D-076
- **Decision:** When the user @mentions a card, only explicit assistant panels with the same title as a focused card update that card automatically. All other panels, including Markdown-extracted sections, become in-chat suggestions instead of project cards. Without a focused card, panels whose titles look like commentary (“Comment on …”, “Thoughts about …”, “Feedback for …”, and similar) also become suggestions. Suggestions render under the assistant message as chips that add one card when clicked or dragged onto the project; they are session-only and are not serialized until promoted. The system prompt tells the model to keep commentary, reactions, and discussion in chat, and to emit a panel for a focused card only when the user explicitly asks to change or extend it.
- **Why:** A request to comment on a referenced card was sometimes materialized as new “Comment on …” cards, polluting the project with meta commentary the user did not ask to save. Keeping meta content in chat by default preserves the conversation-first promise while retaining a deliberate one-step path into the project.
- **Consequences:** Focused-card Markdown responses no longer update cards automatically; explicit same-title panel tags still do. Suggested cards are not persisted or exported until promoted. Dragging uses native HTML drag-and-drop and does not replace the existing pointer-based tab drag. The meta-title heuristic can also hold back a legitimate commentary-shaped card, but the chip keeps it one click away.

## D-078 — Edge add controls for columns and rows

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** Show a plus control centered on the rightmost layout border and another on the bottom-most border while a project has cards. Clicking the right control splits the entire layout into a new right-hand column; clicking the bottom control splits it into a new bottom row. Both operations use the normal undoable layout history, autosave, clear any maximized pane, and activate the new empty pane. The guided card creator opens immediately for the new pane so the space can be filled without hunting for an Add a card control.
- **Why:** The existing Add column/Add row actions in the Layout popover were hidden behind a menu and split only the active pane. Visible edge controls make the layout’s outer boundaries feel directly editable.
- **Consequences:** The edge controls are overlay chrome inside the layout padding and are not part of the serialized layout. They create full-axis panes rather than local splits. Empty panes remain valid state until pruned by another layout action. Keyboard users can reach the controls by tabbing.

## D-079 — Guided create-card flow

- **Date:** 2026-12-06
- **Status:** Accepted
- **Amends:** D-073
- **Decision:** Replace immediate blank-card insertion with a two-step creator: choose Table, Note, List, or Tasks, then choose Blank card or type what the card is about. The typed topic becomes the card title; blank uses the existing unique default title. The creator is available from the empty state, the Layout popover, an empty pane, and the new edge add controls, and it opens directly on the topic step when a type is already chosen. Escape, outside click, or the close control dismisses it and returns focus when possible.
- **Why:** “Add a card” previously created a note with no chance to choose a type or name it, which made manual card creation feel accidental. A small type-then-topic flow mirrors how people sketch ideas before filling them in.
- **Consequences:** Manual cards still skip the crafting animation. The chosen type’s empty structure is created with the topic as its title; the user fills the body inline. The Layout popover keeps its Add column and Add row split actions alongside the new type shortcuts.

## D-080 — Kristy rebrand and the crystallized spark mark

- **Date:** 2026-12-06
- **Status:** Superseded by D-082
- **Decision:** Rename the product from Jory to Kristy across every user-facing surface: document title and favicon, header brand, hero name and copy, composer placeholder and hint, connect sheet, system prompt, thinking label, OpenRouter attribution, errors, and project import/export copy. Hero copy becomes “Kristy is an AI companion that turns conversation into clear, structured projects.” Replace the single four-point sparkle with a faceted spark: keep the same four-point silhouette so the identity remains continuous, cut it with a wide vertical and horizontal facet gap matching the project-pane axes, light the upper-right facet, add a thin rim light, and reuse the mark in the header, hero, project empty state, connect sheet, and assistant avatar. The favicon uses a simplified solid spark so it survives at tab size. The mark reads as a spark (conversation), a faceted crystal (clarity, from the name Kristy), and a four-pane project layout (structure).
- **Why:** The product’s promise is that conversation crystallizes into structure, and the name should carry that promise. The old sparkle was generic “AI magic”; the facet cut makes the logo specific to the pane model while preserving the recognizable spark.
- **Consequences:** The mark is one inline SVG symbol reused through `<use>`, with no external asset or CSP change. The warm accent, dark tile, and serif hero remain, so the rebrand reads as an evolution rather than a new product. The OpenRouter `X-Title` header now reports Kristy.

## D-081 — Kristy-native storage with Jory compatibility

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** New writes use the `kristy-projects` IndexedDB database, `kristy.*` local and session preference keys, the `kristy.project` format version 2, and the `.kristy` extension. On first load, copy the legacy `jory-projects` library into `kristy-projects` once, preserving project IDs and the active project, and leave the legacy library intact. Read legacy `jory.*` model, vault, session, and ratio values as fallbacks; clear legacy auth copies when saving or forgetting a key. Accept legacy `jory.project` version 2 and `jory.workspace` version 1 files on import and keep `.jory` in the import accept list. Export only the new format and extension. `jory-workspace` remains the last-resort autosave migration source.
- **Why:** A rebrand must not strand existing local projects, files, or saved settings. New-brand identifiers keep the product coherent going forward, while one-way migration preserves user data without continuing to write the old brand.
- **Consequences:** Legacy identifiers remain in the code only as read and migration paths. Two IndexedDB libraries can exist side by side during the transition. Exports written by Kristy are not readable by older Jory builds, which is expected for a forward rename. Migration runs before the project library loads and is guarded by a `meta` marker so copied records are not duplicated.

## D-082 — Hello hero and customizable Jory companion name

- **Date:** 2026-12-06
- **Status:** Accepted
- **Supersedes:** D-080
- **Decision:** Return the default user-facing brand to Jory and make the companion name configurable. Store the name as a non-secret local preference at `companion.name.v1`, normalized to 1–24 characters with control characters and repeated whitespace stripped; an empty value falls back to Jory. The Connect sheet exposes a Companion name field with Save name, and Save & connect also applies it. The configured name drives the document title (`Name — Hello`), header brand, hero name, chat aria label and composer placeholder, composer hint, settings title and server hint, thinking label, OpenRouter `X-Title`, system-prompt identity and name example, and the empty-response error. Change the hero heading from “Welcome” to “Hello” and the hero copy to “Are we exploring, creating, or focusing today?” Keep the crystallized spark mark, all `kristy.*` storage and preference keys, the `kristy-projects` database, the `kristy.project` format version 2, and the `.kristy` export extension unchanged as compatibility contracts.
- **Why:** The companion should read as Jory by default and let the user give it another name without editing code or moving data. “Welcome” plus a fixed descriptive sentence felt generic; a direct question better matches the conversation-first premise.
- **Consequences:** The name is visible locally and sent to OpenRouter as the model identity and `X-Title`; it is not a secret and is never encrypted. Renaming does not migrate projects or rename files, so exports still use `.kristy` and existing data keeps working. The hero copy is static and does not interpolate the name. The spark mark keeps its internal SVG IDs.

## D-083 — Three-pane shell with conversations, collapse, and docking

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** Add a Conversations pane between chat and projects, making the desktop shell three resizable panes. Each of Chat, Conversations, and Projects can collapse to a narrow vertical rail and expand again, and each can be moved to either end of the shell with Dock left or Dock right. Pane order, collapsed state, and conversation width persist as non-secret local preferences (`shell.order.v1`, `shell.collapsed.v1`, `shell.conversationWidth.v1`). The existing “Dock chat in project” card behavior remains a separate action; when the chat is docked as a card, the conversations pane is hidden and the project takes the full shell.
- **Why:** Conversation history deserves a persistent home rather than being buried inside a single chat scroll. Collapsible and reorderable panes let users give space to the surface they are using without losing the others.
- **Consequences:** Dividers resize adjacent panes; a divider between chat and projects adjusts the existing adaptive chat/project ratio, while a divider involving conversations adjusts the conversation width. A collapsed pane has no draggable divider next to it. At most one pane may remain open. The mobile shell stacks the panes vertically and keeps the same order and collapse state.

## D-084 — Local conversation summaries, transcript restore, and recent inputs

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** Persist a local conversation archive in `conversations.summaries.v1` with a title, short summary, update time, and text-only message transcript, capped at 40 conversations and 6,000 characters per message. The Conversations pane lists these records newest-first and filters by title or summary. Selecting a record restores its text messages into chat without changing the active project. Persist the last 20 user inputs in `recent.inputs.v1`; the chat header exposes them in a small popover, and clicking one puts it back in the composer. Attachments, focus context, and image data are never included in either store.
- **Why:** Users lose continuity when a chat is cleared or the page reloads. A searchable summary list and a lightweight recent-input history make past work easy to resume without adding a server or storing secrets.
- **Consequences:** The archive is local and unencrypted, like project content, so it must not contain secrets. Restoring a conversation does not recreate project cards; it only restores the chat transcript. Quota failures trim older records.

## D-085 — Clear workspace and Hello launcher modes

- **Date:** 2026-12-06
- **Status:** Accepted
- **Amends:** D-067, D-082
- **Decision:** Add Clear workspace to the project menu and as the Conversations pane’s new-conversation control. It archives the current conversation, saves the active project, creates a fresh empty project when the current workspace has cards, and reloads to the Hello screen so the start hero is rebuilt cleanly. The Hello screen places the spark mark beside the “Hello” heading, followed by the question, a Chat / Create / Learn / Project / Research mode row, and six starter prompts: Plan my week, Organize my project, Take meeting notes, Plan a trip, Brainstorm ideas, and Reflect. A selected mode filters the prompt row; selecting it again restores all prompts.
- **Why:** A reliable fresh start needs to preserve what was already made. Rebuilding the start screen through a reload avoids leaving stale card or hero DOM behind, and the mode row gives the launcher a clear entry vocabulary.
- **Consequences:** Clear workspace leaves the old project in the library as a separate tab; it does not delete content. The new project is empty and active. The starter fallback and system prompt include the new labels, including a reflection note for Reflect. Internal storage identifiers are unchanged.

## D-086 — Pane handles, hover actions, and drag/snap docking

- **Date:** 2026-12-06
- **Status:** Accepted
- **Amends:** D-083
- **Decision:** Each pane header exposes a small atomic-tile handle. Hovering or focusing the handle opens a compact menu with Collapse, Dock left, Dock right, Dock top, and Dock bottom. The handle also starts a drag: while dragging, four edge snap zones appear over the shell; dropping to left or right switches the shell to a column layout with the pane at that end, and dropping to top or bottom switches to a row layout with the pane at that end. Pane order and the chosen layout mode persist locally (`shell.order.v1`, `shell.mode.v1`). Atomic panes never overlap or nest; the shell is always a single row or column.
- **Why:** A hidden kebab menu made docking hard to discover and impossible to express spatially. A visible handle with hover actions, plus drag snapping, makes the atomic layout directly manipulable while keeping a keyboard/click path.
- **Consequences:** Dragging is pointer-only and is disabled on narrow viewports; the hover/click menu remains available everywhere. Row layout gives chat more height than conversations and projects, and hides the redundant hero connect hint. Collapsing while in row layout returns to the column layout so a collapsed rail cannot distort the row grid. Draggable dividers are available in column layout only.

## D-087 — Search in chat, conversations, projects, and cards

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** Add a chat search toggle that filters visible messages by text and reports the match count. Keep the existing Conversations summary search. Add a project-bar search that filters project tabs and card tabs by title. All searches clear or refresh without changing stored content.
- **Why:** Each atomic surface needs a way to find its own content without leaving the shell. Title filtering in Projects also gives a lightweight workspace-card search without introducing another persistent pane.
- **Consequences:** Chat search hides non-matching rendered messages only; it does not modify the transcript. Sending a message closes the search. Project search filters the active workspace’s tabs and the project tab list, not the contents of unopened project files.

## D-088 — Disk-linked projects and individual card downloads

- **Date:** 2026-12-06
- **Status:** Accepted
- **Amends:** D-081
- **Decision:** Add Open from disk and Save to disk to the project menu using the File System Access API where available. Opening imports the chosen file as a new project and links the file handle; saving uses a save picker when no handle is linked and requests read/write permission. A linked project writes the same project file to disk on each autosave when permission is already granted, while IndexedDB remains the local library and fallback. Add Download card to the card menu for a Markdown download of an individual non-chat card.
- **Why:** Projects are the durable artifacts and should be able to live in the host OS file system, not only in browser storage. Individual card downloads give chat-created structure a way out without committing the whole project.
- **Consequences:** Disk writing is Chromium-oriented and requires a user gesture; unsupported browsers fall back to Export/Import. Autosave cannot prompt for permission, so a linked file whose permission lapses stops receiving writes until the user saves again. File handles are stored per project in the IndexedDB meta store. Conversation-owned card storage and save-to-project promotion remain a future model change; current cards belong to the active project and can now be downloaded individually.

## D-089 — Projects and Workspace as separate atomic panes

- **Date:** 2026-12-06
- **Status:** Accepted
- **Amends:** D-083, D-086
- **Decision:** Split the former Projects/Workspace pane into two atomic panes. Projects is a narrow library pane with the project search, new-project action, project menu, and a vertical project list. Workspace is the card surface with its own header, card count, active-project label, undo/redo/restore, Layout, Clear, and pane handle. The shell therefore has four atomic panes: Chat, Conversations, Projects, and Workspace. The Workspace always renders the active project’s cards; the focus label identifies which project is active.
- **Why:** Projects are durable containers and the Workspace is the editable content surface. Treating them as separate spaces keeps the library stable while the workspace changes, and makes the atomic-space model explicit instead of hiding both in one pane.
- **Consequences:** The shell adds a third divider and a fourth pane. Projects and Conversations have fixed-width columns; Chat and Workspace share the remaining width by the adaptive chat/workspace ratio. Layout mode, order, collapse state, and both fixed widths persist locally. On narrow screens the panes stack vertically. Conversation-owned workspace content is still not separate from project content; the Workspace follows the active project.

## D-090 — Menu stack and built-in assistant personalities

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** Replace the brand-mark icon at the left of the Jory name with a menu-stack button. The menu contains the OpenRouter connection status and Connect/Settings action, plus a Personality selector. Built-in personalities are Balanced (default), Coach, Strategist, Muse, and Minimalist. Persist the choice as the non-secret local preference `companion.personality.v1` and append the selected personality instruction to the system prompt. Keep the previous connection controls and assistant naming intact.
- **Why:** The connect pill consumed header width and the product had one fixed voice. A menu stack centralizes identity and settings, and personalities let the user choose how the assistant thinks without changing the underlying safety or formatting rules.
- **Consequences:** The header no longer shows a separate Connect button; connection state lives in the menu status row. Personality affects model behavior only through the system prompt and does not change stored project content. The setting is local and unencrypted.

## D-091 — Launcher spacing, Work mode, and workspace Clear

- **Date:** 2026-12-06
- **Status:** Accepted
- **Amends:** D-085
- **Decision:** Increase the vertical spacing and visual weight of the Hello mode row, change the mode labels/order to Chat, Create, Learn, Research, Work, and add more space above the starter prompts. Add a visible Clear action to the Workspace header that saves and clears the current workspace and returns to the Hello screen through the existing clear-workspace flow. The Clear action is available when the workspace has content; the project menu and Conversations pane keep their clear controls.
- **Why:** The launcher modes are primary navigation and should read as deliberate choices rather than a faint filter row. Clear belongs on the surface being cleared, not only in a project menu or conversation control.
- **Consequences:** Work replaces the former Project mode label and filters the same project-oriented prompts. The Workspace Clear button shares Clear workspace behavior: archive the conversation, save the project, create a fresh empty project when needed, and reload to Hello. Starter prompts remain visible below the modes and filter when a mode is selected.

## D-092 — Transactional disk import and project activation rollback

- **Date:** 2026-12-06
- **Status:** Accepted
- **Amends:** D-088
- **Decision:** Make project creation and import report success explicitly. `createProject` returns the created record or null, and `importProjectFile` returns the imported record or null. Open from disk links the chosen file handle only after the imported project has committed and activated; a failed import or activation must not link or overwrite the chosen file. If activation of a newly written project fails, delete its stored record, remove its tab, and reactivate the previous project when one exists.
- **Why:** A failed import previously left the active project linked to the chosen file, so the next autosave could overwrite a valid user file with unrelated content. A failed activation could also leave a broken record in IndexedDB.
- **Consequences:** Disk autosave begins only for successfully imported projects. Callers must handle a null return. Restoring the previous project is best-effort; if that restore also fails, the workspace remains empty rather than adopting the broken project.

## D-093 — Durable empty panes in autosave and project files

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** Treat intentionally empty panes as durable layout state while a project has cards. Save/load pruning removes only panes that became empty because their cards were transient (the docked chat card) or minimized; panes that were already empty are retained in autosave, `.kristy` files, and reloads. Adding cards to a workspace with existing panes distributes into those panes rather than rebuilding the layout. Live layout operations that remove the last card from a pane may still prune that pane.
- **Why:** Add column and Add row create empty panes as part of a structural layout action. Dropping them on the next autosave made the action non-durable and contradicted the rule that structural layout actions are autosaved.
- **Consequences:** Project files can contain empty pane leaves. Empty panes remain hidden while the project has no cards. Restoring or moving cards may still collapse empty panes during the live session.

## D-094 — Per-type import sanitization and defensive panel normalization

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** Sanitize imported cards by type before they are stored or activated. Coerce titles and cell text to strings, require arrays for checklist items, headers, and rows, clamp table filters, and accept sort metadata only when the column and direction are valid. `normalizePanel` must tolerate missing or malformed fields instead of throwing, regenerating invalid checklist item IDs. Drop cards with unsupported types instead of failing the whole project.
- **Why:** Imported `.kristy` files are untrusted. A non-string title or non-array row previously passed shape validation and could throw during activation after the record had already been written to IndexedDB.
- **Consequences:** Malformed fields degrade to empty strings, empty arrays, or cleared sort/filter state rather than losing the project. Sanitization runs on both legacy and current project files and is repeated defensively by `normalizePanel`.

## D-095 — Mention boundaries and off-pane update visibility

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** Match `@` card mentions only when the `@` starts the message or follows whitespace and the matched title ends at a non-word character, so `@Plan` does not also match `@Planet`. When an assistant update targets a minimized card or a card in a docked pane, highlight the tray chip or dock chip; do not make a docked pane the active pane.
- **Why:** Substring matching could focus the wrong card, and updating a card with no visible surface made the update and its highlight invisible.
- **Consequences:** Titles followed immediately by letters, digits, or underscores are not matched. Tray and dock chips share the assistant-change highlight styling; the card content still updates in place for when the user restores it.

## D-096 — Recursive Spaces shell with relative anchoring

- **Date:** 2026-12-06
- **Status:** Accepted
- **Amends:** D-089
- **Decision:** The four shell spaces — Chat, Conversations, Projects, and Workspace — form a recursive binary split tree. Each split has an orientation (`row` for side-by-side or `column` for stacked) and a persisted ratio. A single click on a header or collapsed rail toggles that space. A click-hold drag on a header or rail anchors the space left, right, above, or below another space: left/right replaces the target with a full-height row split, and top/bottom replaces it with a column split spanning the target’s width. Collapsed spaces remain leaves in the tree, stay draggable, and reorder in either state. Every split gets a divider with pointer drag, keyboard arrows/Home/End/Enter, double-click reset, and ARIA values. Persist the tree, collapsed state, and split ratios under `shell.tree.v1`, migrating the legacy order/mode/width keys once. The adaptive chat ratio applies only when the root split separates Chat and Workspace; custom nested splits keep their own ratios. Mobile renders the spaces as a flat stack and disables drag anchoring.
- **Why:** The flat row/column shell could not anchor a space relative to another space, mix side-by-side and stacked groups, or reorder collapsed spaces. The requested behaviors require an actual layout tree.
- **Consequences:** The older “atomic panes never nest; the shell is a single column or row” invariant is retired. Nested layouts can become dense, so dividers, collapse, and minimum-size clamping are required. Legacy conversation/projects widths become initial ratio weights rather than fixed pixel widths. Drop Menu and Tray are not part of this tree (see D-097).

## D-097 — Drop Menu and Tray remain contextual overlays

- **Date:** 2026-12-06
- **Status:** Accepted
- **Decision:** Keep the far-right card-drag Drop Menu and the bottom minimized-card Tray as contextual overlays rather than shell Spaces. They do not participate in the shell split tree, collapse/expand behavior, or relative anchoring. Their existing card-drag and restore behavior is unchanged.
- **Why:** Both surfaces are transient and depend on an active card drag or minimized cards. Making them first-class Spaces would require persistent headers/rails and new activation rules, and the requested scope explicitly deferred those changes.
- **Consequences:** The Spaces tree contains only Chat, Conversations, Projects, and Workspace. Revisit this decision if persistent Drop Menu or Tray rails are requested.

## D-098 — Hello launcher hierarchy and New chat

- **Date:** 2026-12-06
- **Status:** Accepted
- **Amends:** D-091
- **Decision:** Restructure the Hello launcher into a top-third identity block (spark mark, “Hello,”, and the question), a centered middle region with six mode pills (Chat, Create, Learn, Research, Work, Discover) and a subordinate suggestion-chip row, and the composer at the bottom with a New chat control. The suggestion chips remain the six starter prompts and filter by mode tags; Discover maps to existing prompts rather than adding new starter prompts. Suggestion chips are smaller and lower-contrast than the pills. New chat archives the current conversation, clears the session transcript, composer text, attachments, mode filter, and pending prompt, then restores the Hello launcher without changing project cards, the active project, or the shell layout. Keep the hero element in the DOM while hidden so New chat can restore it, and cancel or clear its hide animation on restore.
- **Why:** The previous launcher stacked the heading, modes, chips, and connect hint inside one hero, which blurred the hierarchy. There was also no New chat action near the composer.
- **Consequences:** The mode row has six entries. Discover is a filter, not a separate prompt set. New chat is chat-only and leaves workspace content and shell state untouched. Mobile wraps the mode and suggestion rows; the desktop chat pane keeps both on one line. Restoring a conversation or sending the first message hides the retained hero immediately or with the existing collapse animation.

## D-099 — Two-second ghost flight with microsecond multi-card stagger

- **Date:** 2026-12-06
- **Status:** Amended by D-102
- **Amends:** D-057
- **Decision:** Set the source-to-workspace ghost flight duration to 2000ms. Multiple ghosts start in creation order with a 250-microsecond (0.25ms) stagger. Schedule tab landing pulses after the two-second flight, extend the “Crafting N cards” status to cover it, and scroll the workspace after the flight. Clean up ghosts at 2400ms. Reduced motion skips the flight and its timing.
- **Why:** The requested motion was a slower ghost rise with multiple cards following in sequence at microsecond intervals.
- **Consequences:** The start-to-project sequence is visibly longer, and the crafting status and tab landing pulses wait for it. The stagger is ordered but effectively simultaneous because it is below a millisecond. Do not block card creation or layout rendering on the longer animation.

## D-100 — Radial mode starters; seven mode pills

- **Date:** 2026-12-06
- **Status:** Amended by D-101
- **Amends:** D-098
- **Decision:** Replace the visible Chat pill and the suggestion-chip row with seven mode pills: Create, Learn, Research, Work, Discover, Shop, and Services. Hovering a pill on desktop or clicking/tapping it opens a modal radial starter wheel centered on that pill. The wheel is a soft segmented donut with translucent wedges, a soft amber hover/focus, a dimmed interface backdrop, and a transparent hub that keeps the selected pill in place. For a pill too close to a viewport edge, clamp the center inward just enough to keep the whole wheel visible. Clicking a prompt primer sends it to chat. Create exposes Table, Note, List, and Tasks and opens the guided card creator; Work exposes Open my projects and Start a new project as app actions. Click or Enter opens the wheel and focuses the first wedge; arrow keys and Home/End navigate; Escape and outside click close; Tab closes. The six legacy starter prompts remain in the system prompt and fallback for typed use but are no longer displayed. Shop and Services join the mode set.
- **Why:** The requested interaction was a radial menu of primers around the mode pills, with Create card types, Shop and Services, no Chat pill, no suggestion-chip row, hover reveal, click-to-send, translucent soft wedges, a softer hover, and the wheel centered on the pill that opened it.
- **Consequences:** The launcher has no generic suggestion row. The wheel is modal and dims the interface while open; hover reveals it on desktop and tap opens it on touch. Prompt primers are sent as-is, including their ellipses; Create and Work options open client flows or project actions instead of sending text. The wheel centers on the selected pill; when that pill is near a viewport edge, the center shifts inward so no wedge or label is clipped, and the pill remains in place in the mode row. The transparent hub keeps the selected pill visible for centered wheels.

## D-101 — Ellipsis primer seeds and a fixed composer placeholder

- **Date:** 2026-12-06
- **Status:** Accepted
- **Amends:** D-082, D-100
- **Decision:** When a radial prompt primer contains an ellipsis (`…` or `...`), remove the ellipsis, insert the remaining seed into the composer, focus the input, place the caret where the ellipsis was, and do not submit. Complete primers without an ellipsis still send immediately. The composer placeholder is always “Start a conversation…” and no longer follows the companion name; the name still drives the other branded surfaces. The seeded composer leaves the Hello screen and hero visible until the user sends.
- **Why:** The user asked that ellipsis seeds land in the composer with the caret at the completion point so the sentence can be finished without corrective typing, and that the placeholder read “Start a conversation…”.
- **Consequences:** Ellipsis seeds are editable and are not sent until the user presses Enter; the send button enables as soon as the seed is present. The placeholder remains fixed after renaming the companion. Complete primers and the Create and Work client actions are unchanged.

## D-102 — Deal timing, workspace reveal, and persistent review highlights

- **Date:** 2026-12-06
- **Status:** Accepted
- **Amends:** D-076, D-099
- **Decision:** Keep the source-to-workspace ghost flight at two seconds for the first card of every deal. Start the first ghost immediately; each subsequent card follows 100 ms after the previous one. Schedule tab landing pulses, the “Crafting N cards” status, and the workspace scroll after the flight; clean up ghosts after arrival. When an assistant response adds or updates workspace cards, expand the Workspace space if it is collapsed so the deal is visible. Give new and updated assistant cards a persistent soft review highlight on the card, tab, tray chip, or dock chip. The highlight remains until the card is accepted: another assistant response that modifies the workspace auto-accepts all previous highlights before applying new ones, and a manual edit, revert, or removal accepts that card. Do not highlight manual cards, suggestion-chip promotions, imports, undo/redo, reloads, or project switches. Review state is session-only and is not serialized.
- **Why:** The ghost sequence was too fast and the later cards effectively launched together, a collapsed Workspace could hide a deal, and the previous 2.2-second highlight disappeared before the user could review the changes.
- **Consequences:** The first card takes two seconds and each subsequent card adds 100 ms to the sequence. A collapsed Workspace expands before the deal finishes. Review highlights persist across layout interactions until accepted, but not across reloads or project switches. The next assistant workspace modification accepts prior highlights automatically; manual editing, reverting, or removing a card accepts it individually.

## D-103 — Table grid normalization and plain-text tag cards

- **Date:** 2026-12-08
- **Status:** Accepted
- **Decision:** When a `<table>` or `<tasks>` tag body starts with a single-cell title or heading line and the next line has more cells, treat that first line as a title and drop it instead of promoting it to the header row. Strip inline Markdown from decoded table/task cells, checklist item text, note bodies, and image descriptions as model tags are ingested. Extend the chat renderer and the card text strippers to handle nested emphasis (`**bold with *italic* inside**`) and triple-asterisk emphasis without leaving literal markers, while preserving unpaired asterisks as text. Keep Markdown formatting in ordinary chat paragraphs.
- **Why:** Chat updates were turning the real column names into row 1 whenever the model opened a table tag with a title line. Models also occasionally wrap table, checklist, and note content in Markdown even though workspace cards are plain text, which showed literal `**`, `#`, and backtick markers in cards.
- **Consequences:** Real column headers survive chat updates; a malformed table whose header row is a lone cell followed by wider rows is interpreted as having a dropped title line. Tag-authored cards are plain text, so emphasis that exists only inside a tag body is not shown as rich text in the card or the tag-derived chat section; the complete Markdown answer outside the tag still renders fully.

## D-104 — Scroll stability across shell renders and adaptive ratios

- **Date:** 2026-12-08
- **Status:** Accepted
- **Decision:** Rebuild the four-space shell tree only when the chat dock state actually changes, and preserve the scroll offsets of Chat, Workspace, Conversations, and Projects across any required rebuild. For responses that add or update cards, defer the assistant auto-scroll until after the adaptive chat/workspace ratio transition, pinning immediately and again after 720 ms. Use `block: 'end'` for mobile auto-scroll. Keep explicit layout actions free to re-render without losing pane scroll.
- **Why:** The shell was rebuilt on every workspace render, detaching and re-appending the chat pane and resetting its scroll to the top. Card responses also narrowed the chat pane, reflowing messages taller while a smooth scroll was in flight, so the view stopped short of the newest message and visibly jumped.
- **Consequences:** Automatic card-response scrolling is not smooth and lands in two steps: an immediate pin and a final pin after the 620 ms shell transition. Pane scroll positions survive collapse, anchoring, reordering, and other layout changes. A manual scroll during the 720 ms window may be corrected once. The chat scrolls to the top only on explicit user action.

## D-105 — Token-conservative agent output

- **Date:** 2026-12-08
- **Status:** Accepted
- **Decision:** Require agents to minimize output tokens and agentic meta feedback. Do not narrate routine tool use, restate requests, or repeat tool output. Use a short start line for multi-step work and a compact final summary, with summary bullets per stage rather than prose. Expand only for material findings, blockers, security issues, or explicit user requests for detail, and prefer file:line references and terse lists.
- **Why:** The user wants lower token use and less verbose agentic feedback.
- **Consequences:** Routine work stays quiet and ends with compact stage bullets. Detailed explanations remain available when requested or when a finding warrants them.

## D-106 — Product and documentation repository roles

- **Date:** 2026-12-08
- **Status:** Accepted
- **Decision:** Treat `index.html` as the product and the entire runtime application: markup, styles, and behavior all live there. Treat `AGENTS.md`, `README.md`, `DECISIONS.md`, `CHANGELOG.md`, and `VERSION` as developer-facing documentation and project memory. The memory files explain how to develop, decide, version, and hand off; they are not runtime assets and are never loaded by the app.
- **Why:** Agents and developers must edit the product in `index.html` and use the memory files only for guidance, decisions, and history, without mistaking them for runtime dependencies.
- **Consequences:** Product changes belong in `index.html` unless a new decision changes the single-file structure. Documentation-only changes still follow the memory and versioning rules.

## D-107 — Soft-tone global themes and per-card tones

- **Date:** 2026-12-08
- **Status:** Amended by D-112
- **Amends:** D-003
- **Decision:** Replace the dark-only palette with twelve soft-tone app themes applied through shared color tokens on the document root and persisted as `appearance.theme.v1`; Ember stays the default. Every card may carry `panel.tone` from the same palette list; the empty value inherits the app theme. Tones are sanitized on import, serialized in project files, and changed from the card menu. Changing a theme or tone never changes content, requests, storage keys, or review state.
- **Amendment:** D-112 adds light variants, an intensity control, and save-gated live preview while keeping the twelve-palette token system.
- **Why:** Users asked for global color choice and per-card differentiation without leaving the premium soft-tone visual language.
- **Consequences:** All palettes must keep readable contrast. Themes change surfaces, accent, and ambient glows only. Card tones tint only that card’s accent surface. The dark-first default remains.

## D-108 — Four-space shell junction handles

- **Date:** 2026-12-08
- **Status:** Accepted
- **Decision:** Render junction handles at every perpendicular T-intersection in the four-space shell and one unified handle when both children of a split are perpendicular splits with matching ratios. Handles support pointer drag, keyboard arrows, Enter/double-click even, and persisted ratios, and follow the split ratios live. They are hidden when either side is fully collapsed and disabled while chat is docked or on mobile.
- **Why:** The shell had individually draggable dividers but no shared anchors at intersections, so resizing a T or a matched crossing required moving each divider separately.
- **Consequences:** Shell T and cross intersections now resize coherently and persist with `shell.tree.v1`. Workspace card junctions retain their existing behavior. Collapsed or mobile layouts fall back to the divider controls.

## D-109 — Chat modes and the plan rail

- **Date:** 2026-12-08
- **Status:** Amended by D-114
- **Decision:** Add Chat, Plan, and Collaborate modes persisted as `chat.mode.v1`, with the active mode instruction appended to the system prompt. Chat holds assistant structure as suggestion chips with an Add to workspace action; explicit focused-card updates and the legacy starter-prompt guarantee still apply. Plan uses a `<plan>` block rendered in a sticky, collapsible, bottom-resizable rail at the top of the chat; the plan can be added to the project or dragged into it, stays out of the workspace automatically, and is session-only. Other panels remain suggestions in Plan mode.
- **Why:** Users need distinct conversation, planning, and structured-population behaviors instead of one routing policy.
- **Consequences:** Chat and Plan modes no longer auto-add ordinary assistant structure. Plans are not persisted, and a `<plan>` block received outside Plan mode is retained for the next Plan view instead of becoming a card.

## D-110 — Collaboration content-building ranges

- **Date:** 2026-12-08
- **Status:** Superseded by D-114
- **Decision:** In Collaborate mode, `chat.collabRange.v1` selects None, Low, Medium, or High. None keeps everything as suggestions; Low applies structured cards and holds prose as suggestions; Medium applies structured and prose cards; High also adds the remaining prose as a summary note. Explicit focused-card updates apply in every mode and range.
- **Why:** Users who know what structured content they want need a direct population mode with a controllable amount of automatic filing.
- **Consequences:** The range is a non-secret persisted preference and is appended to the system prompt only in Collaborate mode. Suggestion cards still use the normal click/drag or bulk Add to workspace path.

## D-111 — Side chats with save and history import

- **Date:** 2026-12-08
- **Status:** Amended by D-115
- **Decision:** Add side chats with an independent system prompt and history, opened in a modal overlay and never merged into the main transcript. Side chats minimize to a right-edge rail of chips, can be closed or saved as an atomic Conversation, and can be opened from a historical conversation. Side chats are session-only and use the active key, model, and token limit.
- **Why:** Users need quick, fresh-context conversations without disturbing the main thread or project workspace.
- **Consequences:** Saved side chats enter the existing text-only Conversation archive and are subject to its retention and quota behavior. Side chats do not create cards or persist across reload. The overlay is a simple modal without attachments or a full focus trap in this iteration.

## D-112 — Live appearance preview, intensity, and light/dark variants

- **Date:** 2026-12-09
- **Status:** Amended by D-116
- **Amends:** D-107
- **Decision:** Add dark and light variants for all twelve palettes, persisted as `appearance.mode.v1`, and a 0–100 intensity persisted as `appearance.intensity.v1`. Theme, mode, and intensity changes preview live in Settings but persist only when the sheet is saved; closing without saving restores the saved appearance. Intensity scales surface tint, ambient glows, accent-soft alpha, and the thickness/tint of every card tone. Light mode swaps the shared ink token to dark ink so borders, hovers, and overlays remain legible, and computes mode-aware card-tone accents.
- **Why:** Users asked for light and dark variants, a preview-before-save appearance flow, and an intensity control that also governs card tones.
- **Consequences:** Light and dark surfaces derive their shades from the theme hue. Theme preview is intentionally discarded on close unless saved. Card tones remain per-card accents and follow the global intensity. The dark-first default remains.
- **Amendment:** D-116 replaces the neutral surface base with hue-derived shades and makes intensity a true saturation control across backgrounds, panels, accents, glows, and card tones.

## D-113 — Complete workspace T-junction coverage

- **Date:** 2026-12-09
- **Status:** Accepted
- **Decision:** Render workspace junctions from a geometric post-pass over the rendered split tree. Every divider endpoint that meets a perpendicular divider gets a handle, including nested splits meeting an ancestor boundary; matched four-pane crossings get one unified handle. Handles are positioned from the parent/child divider geometry, recomputed on ratio changes and resize, and support pointer drag, keyboard arrows, Enter/double-click even, and persisted ratios.
- **Why:** The previous parent/child-only junction logic omitted T-intersections where a nested divider met a higher boundary, leaving the red-circled intersections without a resize handle.
- **Consequences:** Workspace handles may sit at deeply nested T points, not only direct parent/child crossings. Dragging adjusts the two involved split ratios. The four-space shell junction pass remains separate.

## D-114 — Harvest replaces collaboration ranges

- **Date:** 2026-12-09
- **Status:** Accepted
- **Supersedes:** D-110
- **Amends:** D-109
- **Decision:** Remove the Collaborate mode and its None/Low/Medium/High range. Chat and Plan remain, and both use a Harvest setting persisted as `chat.harvest.v1`: Minimal applies only structured cards and offers prose as suggestions, Balanced applies structured and prose cards, and Everything also adds the remaining prose as a summary note. Legacy `chat.collabRange.v1` and a stored `collaborate` mode migrate once (none/low → minimal, medium → balanced, high → everything, collaborate → chat). Explicit focused-card updates and the starter-prompt guarantee still apply.
- **Why:** Users wanted one content-building control applied to the active Chat or Plan mode instead of a separate Collaborate mode and an overlapping range picker.
- **Consequences:** Chat mode can auto-create cards according to Harvest. The Harvest control is always visible with hover descriptions. Prose held back by Minimal remains a suggestion chip with Add to workspace. The plan rail remains separate from Harvest cards.

## D-115 — Always-present collapsible side bar

- **Date:** 2026-12-09
- **Status:** Accepted
- **Amends:** D-111
- **Decision:** Move side chats into an always-present collapsible side bar inside the Chat pane. The bar sits beside the chat column, starts collapsed, and expands or collapses from its title. It lists every side chat; minimizing returns a chat to the bar and expands it; Save carries a tooltip explaining that it creates a Conversation; Minimize carries a tooltip explaining that the chat stays in the bar; Close removes it. Historical conversations open a side chat in the same bar.
- **Why:** Users wanted the side bar to behave like the Conversations, Projects, and Workspace bars and remain available instead of appearing only when a chat was minimized.
- **Consequences:** The collapsed bar reserves about 38px of chat width; expanded it reserves about 220px (178px on mobile) and hides secondary chat header actions. Expanded state is session-only. Side chats remain session-only and the saved copies use the text-only Conversation archive.

## D-116 — Saturation-driven palette variation

- **Date:** 2026-12-09
- **Status:** Accepted
- **Amends:** D-112
- **Decision:** Derive each palette’s background, soft background, panel, raised panel, gradient endpoints, accent, strong accent, glow, and card-tone shades from the theme accent’s hue in HSL. The shared Color intensity value scales saturation across all of those shades: 0 approaches neutral, 60 gives a soft tint, and 100 makes the hue clearly visible. Surface lightness stays anchored per mode for contrast, and a theme chroma factor keeps low-chroma palettes such as Graphite near-neutral.
- **Why:** The first theme implementation kept surfaces near-neutral and changed mostly the accent, so the twelve themes looked too similar and the intensity slider barely changed the perceived saturation.
- **Consequences:** Every theme now visibly tints its surfaces in both dark and light modes. Intensity changes multiple shades together rather than only an overlay alpha. Text and accent contrast remain tuned per mode, and the preview/save behavior from D-112 is unchanged.

## D-117 — Harvest None level and shade-matched card titles

- **Date:** 2026-12-09
- **Status:** Accepted
- **Amends:** D-114
- **Decision:** Add a fourth Harvest level, None, persisted as `chat.harvest.v1`. None routes every extracted or tagged panel to suggestion chips and applies nothing to the workspace automatically; the starter-prompt fallback is also suppressed under None. Legacy `chat.collabRange.v1` `none` now migrates to None instead of Minimal. The Harvest tooltips use the four user-facing descriptions: None adds nothing automatically, Minimal adds organized content, Balanced adds organized content plus notes/explanations/key insights, and Everything adds the whole response. Separately, the pane tab strip no longer paints its own ink overlay, so card title bars share the pane/card background shade.
- **Why:** Users asked for an explicit off level and for the card title strip to read as the same surface as the card body rather than a slightly lighter band.
- **Consequences:** None still preserves suggestion chips and manual Add to workspace, and explicit focused-card updates still apply. The selected tab keeps its own selection chip, and hover/selection states remain distinguishable without tinting the whole strip. The card surface gradient and tab strip now share one background.

## D-118 — Far-left menu rail, Settings hub, and Assistant name

- **Date:** 2026-12-09
- **Status:** Accepted
- **Decision:** Move the menu stack into a fixed far-left rail containing the hamburger, OpenRouter status/connect, Settings, Layout, Projects, and New chat. The hamburger opens the menu stack beside the rail; the other rail shortcuts jump directly to their destination. Split non-OpenRouter preferences into a Settings hub with Assistant, Appearance, Chat, Layout, and Projects sub-items. The Connect sheet becomes OpenRouter-only. Move the assistant name and personality selector into Settings → Assistant, move theme/mode/intensity into Settings → Appearance, and surface chat mode and Harvest, layout presets/full-width/add column/row/tools/add card, and all project actions in the corresponding Settings sections. Rename the user-facing “Companion name” to “Assistant name” and display the chat header as “<Name> - Chat Assistant”. The storage key `companion.name.v1` and internal companion naming remain compatibility contracts.
- **Why:** Users wanted one place for all non-OpenRouter settings with clear sub-items, a persistent far-left menu, and a chat header that names the assistant rather than only the product.
- **Consequences:** The rail reduces the shell’s usable width by 56px (48px on narrow screens). Settings previews appearance until Save; Cancel restores the saved theme/mode/intensity. Personality, chat mode, Harvest, layout, and project actions still apply immediately, consistent with their existing controls. The Connect sheet retains only key, model, storage, unlock, and forget behavior.

## D-119 — Theme-aware radial, outer-ring dismissal, and project drag-delete

- **Date:** 2026-12-09
- **Status:** Accepted
- **Decision:** Derive the Hello radial wheel’s wedge fill from the active theme’s panel tokens, its active wedge from the theme accent, and its backdrop from a mode-aware scrim token, so the wheel follows dark and light appearance settings. Increase radial label text to 12.5px (11.5px compact). Close the wheel when the pointer travels beyond the outer ring, in addition to outside click and Escape. Change the start-screen question to “Are we exploring, creating, or focusing today?” Make project tabs pointer-draggable to the workspace delete bin; the bin labels itself “Delete project”, and the drop uses the existing project-delete confirmation. Project drags suppress the click-to-switch that would otherwise follow the pointer.
- **Why:** The radial previously used hard-coded dark colors, small labels, and stayed open while the pointer moved across the dimmed backdrop. Project tabs could not be removed by drag even though cards could.
- **Consequences:** The radial is legible and mode-correct in light and dark themes, and moving away from it feels direct. Project deletion remains confirmed and the last project remains protected. Project tabs still cannot be reordered; only the delete-bin drop is supported.

## D-120 — Conversation-linked workspaces and empty New chat

- **Date:** 2026-12-12
- **Status:** Superseded by D-121
- **Amends:** D-118
- **Decision:** Persist the active project ID on every archived conversation. Restoring a conversation activates its linked project so the workspace shows the cards related to that conversation; if the project was deleted, create a fresh empty project named after the conversation and relink the record. Legacy conversations without a project ID adopt the currently active project on first restore. New chat now presents an empty workspace: it archives the current conversation while preserving its existing project link, then creates and activates a fresh empty project when the current project has cards or is linked to an archived conversation, and reuses an unused empty project otherwise. The conversation list metadata shows the linked project name.
- **Why:** The workspace previously stayed on whatever project was active when a conversation was restored, so the visible cards could be unrelated to the selected conversation. New chat also left the previous project’s cards visible.
- **Consequences:** Selecting a project still shows that project’s workspace, and selecting a conversation now switches to its project. New chat may add a project tab when the current workspace is in use, but it never overwrites the old project’s cards. Chat history remains session-global; the conversation record is the link between chat and workspace.

## D-121 — Conversation-owned workspaces and explicit projects

- **Date:** 2026-12-12
- **Status:** Accepted
- **Supersedes:** D-120
- **Decision:** Conversations own their messages and workspace cards/layout and stand on their own. Store conversations in a dedicated IndexedDB `conversations` store and projects in the existing `projects` store. New chat creates or reuses an empty conversation and never creates a project. Projects are explicit saves: “New project” creates an empty project, and “Save as project” snapshots the active conversation’s workspace into a project that records the conversation ID in `conversationIds`. Project tabs represent saved projects; when a conversation is active no project tab is active. Opening a project loads its saved cards and filters the Conversations pane to its `conversationIds`. Deleting the last project falls back to the active conversation. The active owner type and ID persist so reload restores either the conversation or the project. Legacy localStorage conversation summaries and the legacy single-workspace autosave migrate into the conversations store; legacy project libraries remain projects.
- **Why:** The previous model made conversations generate projects and linked each conversation to a project, which contradicted the intended separation: conversations are independent workspaces, while projects are deliberate saves that can contain conversations and other content.
- **Consequences:** Conversation content now persists with the conversation, not with a project. Projects can be created, opened, and deleted without affecting conversation workspaces. The project library can be empty. The last project is deletable. Save as project is the promotion path from conversation content to a project. The backend keeps conversations and projects in separate object stores.
