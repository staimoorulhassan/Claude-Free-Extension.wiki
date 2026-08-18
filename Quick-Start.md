# Quick Start

> **No build step needed.** The `dist/` folder is pre-compiled and committed.

## Install (60 seconds)

1. **Download** — grab **`claude-free-extension-vX.Y.Z.zip`** from the [latest release](https://github.com/staimoorulhassan/Claude-Free-Extension/releases/latest) and unzip it. (This zip is the pre-built extension — no source, no npm.)
2. **Open Chrome** → go to `chrome://extensions`
3. **Enable Developer Mode** (toggle in top-right)
4. **Click "Load unpacked"** → select the unzipped folder
5. **Click the puzzle icon** in the Chrome toolbar → pin "Claude Free"
6. **Open any webpage** → press `Ctrl+E` (or `Cmd+E` on Mac) to open the panel

**Zero API key required to start** — the default provider (Pollinations.ai) works immediately with no signup.

## Choose a provider

Open the panel → Settings → pick a provider from the dropdown:

- **Free / no key:** Pollinations.ai (default), Ollama, LM Studio (local)
- **Free tier / free models:** Gemini, DeepSeek, Qwen, Groq, Mistral, Kimi, OpenRouter, Fireworks, **Novarouter (free lifetime Claude Fable 5)**
- **Keyed Claude surfaces:** Tabi Router, AgentRouter, or any custom OpenAI-compatible endpoint

Each provider's API key is stored separately, encrypted locally, and never sent anywhere except the chosen provider.

## Optional: build from source

```bash
git clone https://github.com/staimoorulhassan/Claude-Free-Extension.git
cd Claude-Free-Extension
npm install
npm run build
# Then load the dist/ folder as described above
```

After any build, **reload the extension** in `chrome://extensions` (click the ↻ icon on the extension card).
