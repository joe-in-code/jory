# Version Log

Jory uses semver-style versioning for a single-file prototype:

- **Patch** — fixes, copy changes, documentation, security hardening without new product capability.
- **Minor** — new user-facing capability or a meaningful architecture change before 1.0.
- **Major** — incompatible product, contract, or data changes; reserve for a production-ready reset.
- **0.x** — prototype series.

The newest entry appears first. Every iteration must add a dated entry and update `VERSION`. Version numbers 0.1.0 through 0.2.0 were assigned retroactively when the log was introduced; the work itself happened in the same build session on 2026-12-05.

**Current version:** `0.2.1`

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
