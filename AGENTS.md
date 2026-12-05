# AGENTS.md — Jory project memory and working rules

## Project

Jory is a single-file, dark-mode AI companion prototype. It begins as a conversation and automatically materializes structured workspace panels from the conversation.

- **Entry point:** `index.html` (vanilla HTML/CSS/JS; no build step).
- **AI layer:** OpenRouter Chat Completions with a user-supplied API key (BYOK).
- **Default model:** `openai/gpt-4o-mini`; any OpenRouter model ID can be entered in the connect sheet.
- **Current version:** see `VERSION`.
- **Runtime data:** chat/workspace are ephemeral. Only the optional encrypted API-key vault and non-secret model preference may persist.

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
- Chat is for questions, discussion, brainstorming, explanations, advice, and creative work.
- Workspace panels are for genuinely structured content: notes, checklists, tasks, comparisons, and images.
- The model outputs panel tags; the client parser/renderer (`parseTags`, panel renderers in `index.html`) remains the only path that creates panels.
- Supported panel tags: `<note>`, `<checklist>`, `<tasks>`, `<table>`, `<image>`. Keep the system prompt and parser in sync.
- Panels must remain inline-editable, collapsible, expandable, deletable, animated, and vertically stacked.
- Preserve the dark-only premium visual language, responsive two-pane layout, and accessible keyboard behavior.

## AI and request rules

- The system prompt in `index.html` defines voice, content routing, panel formats, and output constraints. Read it before changing model behavior.
- Do not show raw panel markup in chat; parse it before rendering.
- Do not use stored canned responses as a silent fallback for a failed LLM call. Surface the error and offer connection settings.
- Keep conversation history in memory and bounded; do not add server-side memory or a database without a new decision.
- Prefer non-streaming responses while tags drive workspace creation. A future streaming implementation must hide tag syntax and preserve reliable parsing.

## Security invariants

- Never commit, log, echo, or send an API key to the model. The key belongs only in the OpenRouter `Authorization` header.
- API key storage options:
  - memory by default;
  - optional tab-scoped `sessionStorage`;
  - optional encrypted `localStorage` vault using AES-GCM 256, PBKDF2-SHA256 (310,000 iterations), random salt/IV.
- Never store the passphrase or a plaintext key in persistent storage.
- Keep the CSP restrictive: connections only to OpenRouter, no third-party scripts, no external assets.
- Render untrusted content with `textContent`; do not introduce HTML injection. Image URLs must be HTTP(S).
- The connect sheet must keep the key masked by default and clear the input after saving or closing.
- Accept and document the residual client-side BYOK risk: compromised same-origin JavaScript can access the key. CSP and no-third-party-code reduce, but do not eliminate, this risk.

## Verification

- Extract and syntax-check the inline script with Node before finishing:
  - extract between `<script>` and `</script>`;
  - run `node --check` on the extracted JavaScript.
- Confirm `DECISIONS.md`, `CHANGELOG.md`, and `VERSION` agree with the current implementation.
- If a real browser is available, smoke-test: connect sheet, key save/unlock/forget, first-message pending flow, a chat-only prompt, a structured prompt that creates panels, and an API failure.
- If browser testing is unavailable, record that limitation in the changelog and decision log.
