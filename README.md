<p align="center">
  <h1 align="center">Free LLM Models — 400+ Free Large Language Models</h1>
  <p align="center"><strong>The complete catalog of free LLM models</strong> — Llama, Qwen, DeepSeek, Gemma, Mistral, GLM, Kimi, Nemotron, and 400+ more, all accessible via free API tiers.</p>
</p>

<p align="center">
  <a href="https://freellms.org/models/" target="_blank" rel="noopener"><strong>🌐 Browse all 400+ free models at freellms.org</strong></a>
</p>

---

## What is this?

A structured catalog of **free large language models** — every model here is accessible through a permanently free API tier. No trial credits, no expiring allowances. Search by context window, modality, provider, or rate limit.

> **Live, searchable model catalog:** <a href="https://freellms.org/models/" target="_blank" rel="noopener">freellms.org/models</a>

---

## Free LLM Models by Provider

### Top Free Models

| Model | Provider | Context | Modality | Best For |
|---|---|---|---|---|
| <a href="https://freellms.org/models/groq/llama-3-3-70b-versatile/" target="_blank" rel="noopener">Llama 3.3 70B</a> | Groq | 131K | text | General chat |
| <a href="https://freellms.org/models/google-gemini/gemini-3-6-flash/" target="_blank" rel="noopener">Gemini 3.6 Flash</a> | Google | 1M | text, image, audio, video | Long context, vision |
| <a href="https://freellms.org/providers/mistral-ai/" target="_blank" rel="noopener">Mistral Large 3</a> | Mistral AI | 256K | text, code | Code generation |
| <a href="https://freellms.org/models/cohere/command-a-218b/" target="_blank" rel="noopener">Command A+ (218B)</a> | Cohere | 436K | text | RAG, long docs |
| <a href="https://freellms.org/models/nvidia-nim/z-ai-glm-5-2/" target="_blank" rel="noopener">GLM 5.2</a> | NVIDIA NIM | 1M | text | Reasoning |
| <a href="https://freellms.org/models/groq/moonshotai-kimi-k2-instruct/" target="_blank" rel="noopener">Kimi K2</a> | Groq | 131K | text | Long-context chat |
| <a href="https://freellms.org/providers/modelscope/" target="_blank" rel="noopener">Qwen 3.5 397B</a> | ModelScope | 131K | text, vision | Multilingual |
| <a href="https://freellms.org/providers/openrouter/" target="_blank" rel="noopener">DeepSeek V4 Flash</a> | OpenRouter | 1M | text | Reasoning |
| <a href="https://freellms.org/providers/google-gemini/" target="_blank" rel="noopener">Gemma 4 31B</a> | Google | 1M | text | General purpose |
| <a href="https://freellms.org/models/openrouter/nvidia-nemotron-3-ultra-550b-a55b/" target="_blank" rel="noopener">Nemotron 3 Ultra</a> | NVIDIA | 1M | text, reasoning | Reasoning tasks |

> **Full catalog of 400+ models:** <a href="https://freellms.org/models/" target="_blank" rel="noopener">freellms.org/models</a>

---

## Free Models by Category

### Best for Coding

| Model | Provider | Context |
|---|---|---|
| <a href="https://freellms.org/providers/mistral-ai/" target="_blank" rel="noopener">Codestral</a> | Mistral AI | 256K |
| <a href="https://freellms.org/providers/modelscope/" target="_blank" rel="noopener">Qwen3 Coder 30B</a> | ModelScope | 131K |
| <a href="https://freellms.org/providers/nvidia-nim/" target="_blank" rel="noopener">DeepSeek Coder</a> | NVIDIA NIM | 128K |

### Best for Long Context

| Model | Provider | Context |
|---|---|---|
| <a href="https://freellms.org/models/google-gemini/gemini-3-6-flash/" target="_blank" rel="noopener">Gemini 3.6 Flash</a> | Google | 1M |
| <a href="https://freellms.org/models/nvidia-nim/z-ai-glm-5-2/" target="_blank" rel="noopener">GLM 5.2</a> | NVIDIA NIM | 1M |
| <a href="https://freellms.org/models/cohere/command-a-218b/" target="_blank" rel="noopener">Command A+ (218B)</a> | Cohere | 436K |

### Best for Vision / Multimodal

| Model | Provider | Modalities |
|---|---|---|
| <a href="https://freellms.org/models/google-gemini/gemini-3-6-flash/" target="_blank" rel="noopener">Gemini 3.6 Flash</a> | Google | text, image, audio, video |
| <a href="https://freellms.org/providers/modelscope/" target="_blank" rel="noopener">Qwen3 VL 235B</a> | ModelScope | text, vision |
| <a href="https://freellms.org/providers/nvidia-nim/" target="_blank" rel="noopener">Llama 3.2 90B Vision</a> | NVIDIA NIM | text, vision |

### Best for Reasoning

| Model | Provider | Context |
|---|---|---|
| <a href="https://freellms.org/providers/openrouter/" target="_blank" rel="noopener">DeepSeek R1</a> | OpenRouter | 131K |
| <a href="https://freellms.org/models/openrouter/nvidia-nemotron-3-ultra-550b-a55b/" target="_blank" rel="noopener">Nemotron 3 Ultra</a> | NVIDIA | 1M |
| <a href="https://freellms.org/providers/cloudflare-workers-ai/" target="_blank" rel="noopener">QwQ 32B</a> | Cloudflare | 131K |

> **Compare all models side by side:** <a href="https://freellms.org/compare/" target="_blank" rel="noopener">freellms.org/compare</a>

---

## Quick Start — Use Any Free Model in 30 Seconds

### 1. Get a free API key

```bash
# Groq — no credit card, instant key
export OPENAI_API_KEY="your-groq-key"      # console.groq.com/keys
```

### 2. Call any free model

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.groq.com/openai/v1",  # free
    api_key="YOUR_FREE_KEY",                     # console.groq.com/keys
)

# Free Llama 3.3 70B
response = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=[{"role": "user", "content": "Hello, free LLM!"}],
)
print(response.choices[0].message.content)
```

### 3. Switch models / providers

Change `base_url` + `model` to use Gemini, Mistral, Cohere, or any of 400+ free models. Config snippets for every tool: <a href="https://freellms.org/config/" target="_blank" rel="noopener">freellms.org/config</a>

---

## Why use free LLM models?

- **Zero cost** — permanently free tiers, not trial credits
- **400+ models** — Llama, Qwen, DeepSeek, Gemma, Mistral, GLM, Kimi, Nemotron
- **OpenAI-compatible** — drop-in for Cursor, Codex, Claude Code, Aider, Cline
- **Daily updated** — new models added as providers release them

Browse, compare, and use all 400+ free LLM models at <a href="https://freellms.org/models/" target="_blank" rel="noopener">**freellms.org/models**</a>.

---

## Related Resources

- <a href="https://github.com/freellms/free-llm-api-keys" target="_blank" rel="noopener">Free LLM API keys</a>
- <a href="https://github.com/freellms/free-ai-proxy-gateway" target="_blank" rel="noopener">Free AI proxy gateway</a>
- <a href="https://github.com/freellms/free-openai-compatible-api" target="_blank" rel="noopener">Free OpenAI-compatible API</a>
- <a href="https://github.com/freellms/awesome-free-ai-agents" target="_blank" rel="noopener">Awesome free AI agents</a>
- <a href="https://github.com/freellms/awesome-freellm-apis" target="_blank" rel="noopener">Awesome free LLM APIs</a>

## License

MIT — model data sourced from <a href="https://freellms.org/" target="_blank" rel="noopener">freellms.org</a>, updated daily. See [LICENSE](LICENSE).