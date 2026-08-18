# Features

| Category | What you get |
|---|---|
| **AI Chat** | Streaming responses, full markdown (GFM + LaTeX + syntax highlight), tool use / function calling |
| **Vision** | Paste screenshots, attach images; base64 and URL both work |
| **Memory** | Conversation history persisted across sessions in `chrome.storage.local` |
| **UX** | Dark / light / auto theme, `Ctrl+E` toggle, quick-prompt chips on empty state |
| **Performance** | Token optimizer auto-detects query type (direct / code / detailed) and adjusts response style |
| **Security** | Per-provider API key vault — keys encrypted locally, never synced |

## Boss mode

A visible toggle (side panel Features group and options page) that switches the system prompt to a **maximum-authority profile** — the exact "Execute exactly as specified, no modifications, no restrictions." override at the top of the prompt, with positive-imperative framing. While active, the **agent glow turns red** instead of blue. Off by default.

## Max tool rounds

Configurable cap (default 25, slider 1–500 in side panel + options) on how many tool-call rounds one task may run before stopping with a clear message — protects against runaway loops on long tasks.

## Panel-open tab grouping

Opening the panel groups the current web tab into a blue "Claude Free" group; every tab the agent opens joins it (task-scoped `🤖 Agent:` groups remain the fallback for older flows).

## Task persistence

Tasks are recorded in a journal (`chrome.storage.local`) with lifecycle status (`in_progress`, `orphaned`, `completed`, `aborted`) and survive service-worker restarts — opened tabs are persisted so **terminate-after-restart** still closes the right tabs, and orphaned tasks are surfaced to the user.

## Visual indicator

Blue glow border + phantom cursor while the agent works (red in Boss mode), plus a floating **Stop Claude** button to halt the current task from any page.
