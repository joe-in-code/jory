# Jory — Decision Log

Durable, append-only memory of the material product, design, engineering, and security decisions made in this repository.

- **Current version:** `0.2.1`
- **Last updated:** 2026-12-05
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
| D-001 | Product premise: chat-first companion with an automatic visual workspace | Accepted |
| D-002 | Single-file vanilla HTML/CSS/JS deliverable | Amended by D-014 |
| D-003 | Dark-only premium visual direction | Accepted |
| D-004 | Two-pane responsive layout | Accepted |
| D-005 | Welcoming zero-state and suggested prompts | Accepted |
| D-006 | Five-panel content system with inline editing | Accepted |
| D-007 | AI decides when to materialize panels | Accepted |
| D-008 | Split content between conversation and workspace | Accepted |
| D-009 | Initial local simulation instead of an LLM | Superseded by D-012 |
| D-010 | Ephemeral chat and workspace data | Amended by D-019 |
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
| D-027 | Accepted prototype limitations and residual risks | Accepted |

---

## D-001 — Product premise: chat-first companion with an automatic visual workspace

- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Jory is a conversation-first AI companion. Conversation is the primary interface; structured workspace panels are materialized from the conversation. Authentication, databases, collaboration, multi-workspace, agents, RAG, memory systems, plugins, kanban, and infinite canvases are out of scope.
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
- **Status:** Accepted
- **Decision:** Use a dark-only interface with a warm sand accent, warm off-white text, serif display typography, system sans-serif body text, large radii, soft shadows, restrained borders, subtle gradients, and calm motion. Avoid enterprise dashboards, Bootstrap patterns, developer-tool density, and clutter.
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
- **Status:** Accepted
- **Decision:** Support five panel types: Note, Checklist, Tasks, Table, and Image. Panels support editable titles/fields, collapse/expand, delete, and smooth entry/removal animation. Checklists support nesting, adding root and child items, editing, deleting, checkboxes, and collapsing parents. Tasks support editable Task/Status/Priority/Due Date rows, adding/deleting rows, and status/priority styling. Tables support editable headers and cells, adding rows/columns, and deleting rows/columns. Images support preview, title, description, and notes with a graceful fallback when the image fails.
- **Why:** These types cover notes, packing plans, meeting notes, comparisons, and mood/reference images without becoming a project-management suite.
- **Consequences:** Panel interactions are inline rather than modal. The workspace remains a vertical stack that grows naturally. Rich text for notes is limited to a lightweight bold/italic/list toolbar.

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
- **Status:** Amended by D-019
- **Decision:** Do not persist conversations or workspace panels. No database, account, server-side memory, or local chat history. Reloading the page resets the session.
- **Why:** Persistence, collaboration, and memory systems were explicit non-goals; the prototype should feel private and local.
- **Consequences:** Users cannot recover a conversation after reload. The later key vault is the only deliberately persisted user data and is strictly opt-in and secret-specific.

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
- **Status:** Accepted
- **Decision:** Accept the following known limitations for this prototype: client-side BYOK remains vulnerable to compromised JavaScript/XSS despite CSP; responses are non-streaming; model instruction-following may produce malformed panels; chat/workspace data is not persistent; there is no live model catalog; and a full browser smoke test was not available in this environment because Chromium was not installed.
- **Why:** These limits are consistent with a single-file static prototype and are preferable to adding a backend or unverified complexity.
- **Consequences:** Revisit these limitations before calling the product production-ready. Any mitigation that adds infrastructure or dependencies requires a new decision and version entry.
