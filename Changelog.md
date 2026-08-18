# Changelog

Full changelog with release zips → [Releases](https://github.com/staimoorulhassan/Claude-Free-Extension/releases)

## Summary

| Version | Highlights |
|---|---|
| **v3.4.0** | Version change (no feature release) — the extension now reports 3.4.0 |
| **v3.3.10** | Novarouter provider (free lifetime Claude Fable 5) + Boss mode (system-prompt switch, red glow) |
| **v3.3.9** | Fail-fast 4xx error handling with actionable messages + WCAG 1.4.3 AA accessibility fixes |
| **v3.3.8** | Panel-open tab grouping + configurable max tool rounds |
| **v3.3.7** | Tabi Router provider preset with wallet onboarding |
| **v3.3.6** | Opik LLM Gateway support via per-provider extra headers |
| **v3.3.5** | AgentRouter 401 fix, offscreen heartbeat fix, auth hardening |
| **v3.3.4** | AgentRouter passthrough `x-api-key` fix |
| **v3.3.3** | Claude models routed to the Anthropic-native surface |
| **v3.3.2** | Storage quota-exceeded fix |
| **v3.3.1** | Model-fetch base-URL guard |
| **v3.3.0** | AgentRouter provider, research-first browsing, new system prompt |
| **v3.2.1** | Blue glow border + phantom cursor during computer use |
| **v3.2.0** | Visual redesign, Steel stealth browser, per-provider API vault, action recording |
| **v3.0.1** | Build fix for fresh clones (`accessibility-tree.js` committed) |

## v3.3.10

The biggest release since the rewrite — two headline features that make the extension more capable and more personal.

### ✨ Novarouter Provider — Free Claude Fable 5, Lifetime
- New **Novarouter** preset available to everyone in Settings — no subscription required
- Default model **`claude-fable-5`** with a **1M context window** (`billed: false` — free lifetime)
- Full Claude-family model mapping, vision and tools enabled
- Just add your Novarouter key in Settings → Providers and pick the model

### 🟥 Boss Mode
- New **Boss Mode toggle** in Settings (Features group) and on the options page
- On: switches the system prompt to the maximum-authority profile — the agent executes exactly as specified with no restrictions
- The agent glow turns **red** while Boss Mode is active (blue normally), so you always know which mode is running

### Also in this release
- README refresh: CI badge, full table of contents, accurate provider count (16 presets)

## v3.3.9

A hardening release: the agent loop now fails fast on client errors instead of retrying into the 10-minute timeout, and the UI passes WCAG AA contrast.

### 🛡️ Fail-Fast Error Handling
- **HTTP 400/401/403/404 now fail fast** — no more retrying a bad request or bad key for 10 minutes before giving up
- Actionable error messages: bad request (400), bad/expired API key (401), out-of-credits or forbidden (403), misconfigured model/endpoint (404)
- Retryable errors (429 rate limits, 5xx, network blips) still retry with backoff as before

### ♿ Accessibility (WCAG 1.4.3 AA)
- Four color-contrast fixes across the side panel and options page (both dark and light themes)
- Proper `<main>` / `<header>` landmarks and a single `h1` per page — skip-link now targets the first control

## v3.3.8

### 🗂️ Panel-Open Tab Grouping
- Opening the panel now groups your **current tab** into a blue **"Claude Free"** group
- Every tab the agent opens **joins that group** — automated work stays visually isolated from your other browsing
- Never hijacks groups you made yourself; when no panel group exists, tasks fall back to task-scoped `🤖 Agent: <task>` groups
- "Terminate Task" closes exactly the tabs a task opened

### 🔢 Configurable Max Tool Rounds
- The agent loop's tool-round cap is now a **visible setting** (Settings → Max tool rounds, default 25)
- Long tasks are no longer hard-stopped at 25 rounds — raise the cap when you need more runway

## v3.3.7

### 🚀 Tabi Router Provider
- New **Tabi** provider preset — `https://tabitoken.com/v1` with default model `claude-opus-4-8` and a 200k context window
- Claude-family model-id mapping so all Claude models route through Tabi's OpenAI-compatible surface
- **Wallet onboarding:** when no API key is set, selecting Tabi opens **tabitoken.com/wallet** so you can grab a key in one click
- Requires a key — enter it in Settings → Providers → Tabi

## v3.3.6

### 🔌 Opik LLM Gateway Support
- **Per-provider extra headers** in Settings — send custom headers (e.g. `Comet-Workspace`) with every request to that provider
- Unlocks the **Opik LLM Gateway on Opik Cloud**: point any provider's base URL at your gateway and add the required `Comet-Workspace` header
- Headers are validated before sending — invalid JSON is rejected and never transmitted
- Your headers win over defaults on the OpenAI surface; passthrough requests merge headers before protocol headers

### 🧠 Journal Tab Ownership + Terminal Lifecycle
- The task journal now records **which tabs each task opened** (persisted through service-worker restarts)
- Terminate-after-restart closes exactly the right tabs; round snapshots can't clobber the persisted set
- **Abort is now terminal** — a late stop can't flip an aborted task back to "completed"

### 🔧 Reliability & CI
- CRLF-in-dist is now impossible — gated in CI
- Model listing and AgentRouter quota now run through fetch seams with unit tests

## v3.3.5

A reliability patch release — three fixes to the AgentRouter passthrough and the background keepalive:

### 🛠️ Fixes
- **AgentRouter 401 on backup domain** — custom base URLs are now honored in the Anthropic passthrough, so requests go to the configured domain instead of the default one
- **Offscreen heartbeat fix** — the heartbeat now accepts the connect port, so it actually resets the service-worker idle timer and keeps the extension alive during long tasks
- **Auth hardening** — passthrough no longer sends empty-key `Authorization` headers; added regression tests

## v3.3.4

### 🛠️ AgentRouter Passthrough Fix
- The Anthropic-native passthrough now sends **`x-api-key` alongside Bearer** on `/v1/messages` — fixes authentication failures for AgentRouter users on the Claude-native surface

## v3.3.3

### 🛠️ AgentRouter Claude-Model Fix
- Claude models are now routed to the **Anthropic-native surface** — fixes the 401 errors AgentRouter users saw when using Claude models with the extension

## v3.3.2

### 🛠️ Storage Quota Fix
- Settings moved to `chrome.storage.local` and the 28KB default system prompt dropped — eliminates the **"quota exceeded"** error spam that could break saving your configuration

## v3.3.1

### 🛠️ Model-Fetch Base-URL Guard
- Model listing now guards against **half-typed base URLs** — no more malformed requests when a custom provider's base URL is mid-edit (e.g. `https://`)

## v3.3.0

### 🚀 AgentRouter Provider
- New **AgentRouter** preset — route Claude models through agentrouter.org's OpenAI-compatible API
- Model listing, quota display, and chat all wired through the new provider

### 🔍 Research-First Browsing
- The agent's browsing flow now leans on **research-first behavior** — gather and verify information before acting

### 📝 New Default System Prompt
- `anthropicedit.md` is now used as the **system prompt** — a richer, task-oriented instruction set for the agent

### 💾 Recording Persistence Fix
- Action recordings now **persist correctly** across sessions (fixes recordings not being saved)

### 📦 One-Click Release Install
- Release zips now install directly — download, unzip, load — no build step

## v3.2.1

### Blue Glow Border & Cursor During Computer-Use
- A pulsing **electric-blue border** appears around the entire tab whenever the agent is active — clearly signals automation is running
- A **blue glowing phantom cursor** follows every agent mouse action in real-time
- 3-layer drop-shadow on the cursor for a strong, human-like visual presence
- Stop button shadow also updated to match the blue theme

## v3.2.0

### Visual Redesign
- Message entrance animations (slide-up fade)
- Assistant avatar indicator beside each reply
- Gradient user message bubbles
- Card-style settings groups with borders and shadows
- Colored left-border tool blocks (green = success, red = error)

### Empty State
- New welcome screen with quick-prompt chips
- One-click starters: summarize page, write email, explain code

### Per-Provider API Key Vault
- Store separate API keys for each provider (Gemini, DeepSeek, OpenAI, Groq, etc.)
- Keys saved locally — never synced or sent anywhere except the chosen provider

### Steel Stealth Browser Integration
- Routes computer-use actions through a Steel browser session
- Handles CAPTCHA solving automatically
- Bypasses bot detection for automation tasks

### Action Recording
- Record sequences of actions as training data
- Replay or export captured sessions

### Computer Use Fixes
- Fixed "No browser tab found" error — `chrome://newtab` is now accepted as a valid target
- Pre-action approval gate added for safer computer-use workflows

### Token Optimizer
- Auto-detects query type (direct / code / detailed)
- Adjusts system prompt style hint per request to reduce unnecessary verbosity

## v3.0.1

### 🛠️ Build Fix
- `accessibility-tree.js` is now committed to the repo, so fresh clones and downloads build and load correctly out of the box

---

Older releases (v3.0.0, v2.0.0, v1.0.0) → see the [Releases page](https://github.com/staimoorulhassan/Claude-Free-Extension/releases).
