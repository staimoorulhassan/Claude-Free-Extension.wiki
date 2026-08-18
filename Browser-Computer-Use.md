# Browser Computer Use

The extension ships with a **`computer` tool** that gives the model FULL, REAL control of the user's browser via the Chrome DevTools Protocol — it can see your screen, move the cursor, click buttons, fill forms, and navigate pages in real time.

## What the agent can do

- **Navigate** to URLs and read the resulting page state
- **Click / type / press keys** into real interactive elements (labelled via an injected accessibility tree)
- **Screenshot** the current page (used sparingly — text reads are cheaper)
- **Scroll, wait, find elements, manage tabs** (open/switch/close as part of the task)
- **Run JavaScript** for complex data extraction (always asks for approval first)
- **Research first** — web search, site discovery (sitemap/robots), and page fetches happen *without* opening tabs, so the agent prefers cheap reads over navigation

## Visual indicator

While the agent is working, a **blue glow border + phantom cursor** appears over the page so you always know it's operating. When **Boss mode** is enabled, the glow turns **red**.

## Tab grouping

- Opening the panel groups the **current tab** into a blue "Claude Free" tab group.
- Every tab the agent opens **joins that group**, so the task's tabs stay together and other tabs are unaffected.
- **Terminate Task** closes exactly the tabs the task opened (persisted through service-worker restarts).

## How it works (short version)

1. The side panel sends an Anthropic-format message with the `computer` tool.
2. The provider adapter translates it to the provider's API and streams the response.
3. Tool calls are dispatched by the background service worker, which drives the browser through the DevTools protocol.
4. Results stream back into the conversation loop until the task completes.

## Steel (optional)

A **Steel** stealth-browser adapter is available behind the same tool surface. Note: in the current build, most Steel actions remain stubbed ("not implemented") — the native computer tool is the fully working path.
