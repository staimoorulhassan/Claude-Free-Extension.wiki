# Architecture

## Layers

```
src/
├── background.ts          # MV3 service worker — routing, provider adapter, computer-use orchestration,
│                          #   tab grouping, task journal lifecycle
├── content.ts             # Content script — page interaction, screenshot capture
├── visual-indicator.ts    # Glow border + phantom cursor (blue; red in Boss mode) during automation
├── accessibility-tree.js  # Injected into MAIN world for native-quality DOM interaction
├── sidepanel/             # React side panel UI (chat, settings, history, recordings)
├── options/               # Extension options page
└── lib/                   # Provider adapters + domain logic (see below)
```

## The provider adapter (`src/lib/`)

The built-in **Anthropic ↔ OpenAI adapter** is what makes all 16 provider presets work transparently — the rest of the codebase only speaks Anthropic message format.

- `openai-compat.ts` — the `PROVIDERS` map (base URL, default model, model mapping, vision/tools flags, context window), request/SSE translation, extra-header merge, and the parsed-header validation
- `types.ts` — shared types, `AppSettings`, `DEFAULT_SETTINGS`
- `tools.ts` / `computer-use.ts` — the `computer` tool schema and execution
- `storage.ts` — settings / conversation / vault persistence (local storage, per-item quota safe)
- `webResearch.ts` — read-only research actions (`web_search`, `web_fetch`, `discover_site`, `sitemap_urls`) behind an injected `FetchFn` seam
- `models.ts` / `agentrouter.ts` — model listing and AgentRouter quota probes (also behind injected fetch seams)
- `journal.ts` — the task ledger behind an injected storage seam (unit-testable with in-memory fakes)

## Task ledger & terminal state

Each agent run is a **Task**: it owns the tab group and the tabs it opened, and carries a journal record (`journal:<taskId>`) with lifecycle status. `completeJournal` / `abortJournal` share a terminal-state guard — a late stop event can't flip an aborted task back to completed. Orphan verification checks the persisted `openedTabIds`, so state survives service-worker restarts.

## Reliability design

- **Injected seams** (`FetchFn` for research/model calls, storage for the journal) make the modules unit-testable with in-memory fakes — no stubbing at a level that tests nothing.
- **Fail-fast on 4xx:** the agent loop never retries non-transient HTTP 400/401/403/404 client errors (retrying identical requests can't succeed); 429/5xx/network/timeouts still retry with backoff. Actionable messages surface for bad keys, out-of-credits, and misconfigured models.
- **Committed dist:** `dist/` is committed and must rebuild byte-identically from a clean checkout. The CI **dist-sync guard** enforces this, and a **CRLF-in-dist check** rejects any committed file under `dist/` containing a CR byte (`.gitattributes` forces `*.html eol=lf`).

## CI gates (every PR)

1. `npm test` — **137 vitest + 52 node** spec-conformance checks
2. Full **e2e** suite (Playwright, 9 specs) loading `dist/` as an unpacked extension, under `xvfb`
3. **dist-sync guard** — committed `dist/` must rebuild byte-identically
4. **CRLF check** — no committed file under `dist/` may contain a CR byte
