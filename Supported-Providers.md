# Supported Providers

Swap AI providers anytime in Settings — each provider's API key is stored separately, encrypted locally, and never sent anywhere except the chosen provider.

| Provider | Free Tier | Vision | Tools | Notes |
|---|---|---|---|---|
| **Pollinations.ai** | ✅ No key needed | ✅ | ✅ | **Default — zero setup** |
| **Google Gemini** | ✅ Generous free quota | ✅ | ✅ | [aistudio.google.com](https://aistudio.google.com) |
| **DeepSeek** | ✅ Very cheap | ❌ | ✅ | [platform.deepseek.com](https://platform.deepseek.com) |
| **Alibaba Qwen** | ✅ Free tier | ✅ | ✅ | dashscope-intl.aliyuncs.com |
| **OpenAI** | ❌ Paid | ✅ | ✅ | [platform.openai.com](https://platform.openai.com) |
| **OpenRouter** | ✅ Free models available | ✅ | ✅ | [openrouter.ai](https://openrouter.ai) |
| **Fireworks AI** | ✅ Free credits | ✅ | ✅ | [fireworks.ai](https://fireworks.ai) |
| **Groq** | ✅ Fast & free | ❌ | ✅ | [console.groq.com](https://console.groq.com) |
| **Mistral** | ✅ Free tier | ✅ | ✅ | [console.mistral.ai](https://console.mistral.ai) |
| **Kimi (Moonshot)** | ✅ Free credits | ✅ | ✅ | [platform.moonshot.cn](https://platform.moonshot.cn) |
| **Novarouter** | ✅ Free Claude Fable 5, lifetime | ✅ | ✅ | [novarouter.site](https://novarouter.site) — 1M context, no subscription |
| **Ollama** | ✅ Fully local | ✅ | ✅ | No key, runs on your machine |
| **LM Studio** | ✅ Fully local | ❌ | ✅ | No key, runs on your machine |

Plus additional built-in presets for Claude-family access: **Tabi Router** (`tabitoken.com/v1`, wallet onboarding), **AgentRouter** (both the Anthropic-native Claude Code surface and the OpenAI-compatible Codex surface), and **MiniMax / GLM**. You can also add any **custom OpenAI-compatible endpoint** with a base URL of your choice.

## How providers work

- **Context window:** each provider has an approximate context window used for automatic chat-history compression (Settings → Context window, overridable per-provider).
- **Tools:** providers with Tools: ❌ (or custom endpoints marked so) automatically fall back to a text-based `<tool_call>` protocol instead of native function calling, so browser automation still works.
- **Key vault:** switching providers automatically restores the saved key for that provider (✓ = key saved).
- **Extra headers:** per-provider extra headers (validated JSON) enable gateways like the **Opik LLM Gateway** — e.g. a `Comet-Workspace` header. Invalid JSON is rejected and never sent.
