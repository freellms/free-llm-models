<p align="center">
  <h1 align="center">Free LLM Models — 350 Free Large Language Models</h1>
  <p align="center"><strong>The complete catalog of free LLM models</strong> — Llama, Qwen, DeepSeek, Gemma, Mistral, GLM, Kimi, Nemotron, and 340 more, all accessible via free API tiers.</p>
</p>

<p align="center">
  <a href="https://freellms.org/models" target="_blank" rel="noopener"><strong>🌐 Browse all 350 free models at freellms.org</strong></a>
</p>

---

## What is this?

A structured catalog of **free large language models** — every model here is accessible through a permanently free API tier. No trial credits, no expiring allowances. Search by context window, modality, provider, or rate limit.

> **Live, searchable model catalog:** <a href="https://freellms.org/models" target="_blank" rel="noopener">freellms.org/models</a>

---

## Free LLM Models by Provider

### Top Free Models

| Model | Provider | Context | Modality | Best For |
|---|---|---|---|---|
| <a href="https://freellms.org/models/groq/llama-3-3-70b-versatile" target="_blank" rel="noopener">Llama 3.3 70B</a> | Groq | 131K | text | General chat |
| <a href="https://freellms.org/models/google-gemini/gemini-3-6-flash" target="_blank" rel="noopener">Gemini 3.6 Flash</a> | Google | 1M | text, image, audio, video | Long context, vision |
| <a href="https://freellms.org/models/mistral-ai/mistral-large-3" target="_blank" rel="noopener">Mistral Large 3</a> | Mistral AI | 256K | text | Code generation |
| <a href="https://freellms.org/models/cohere/command-a-218b" target="_blank" rel="noopener">Command A+ (218B)</a> | Cohere | 436K | text | RAG, long docs |
| <a href="https://freellms.org/models/nvidia-nim/z-ai-glm-5-2" target="_blank" rel="noopener">GLM 5.2</a> | NVIDIA NIM | 1M | text | Reasoning |
| <a href="https://freellms.org/models/groq/moonshotai-kimi-k2-instruct" target="_blank" rel="noopener">Kimi K2</a> | Groq | 131K | text | Long-context chat |
| <a href="https://freellms.org/models/ovhcloud-ai-endpoints/qwen3-5-397b-a17b" target="_blank" rel="noopener">Qwen 3.5 397B</a> | OVHcloud AI Endpoints | 131K | text, vision | Multilingual |
| <a href="https://freellms.org/models/openrouter/deepseek-deepseek-v4-flash" target="_blank" rel="noopener">DeepSeek V4 Flash</a> | OpenRouter | 1M | text | Reasoning |
| <a href="https://freellms.org/models/google-gemini/gemma-4-31b-it" target="_blank" rel="noopener">Gemma 4 31B</a> | Google | 262K | vision, reasoning | General purpose |
| <a href="https://freellms.org/models/openrouter/nvidia-nemotron-3-ultra-550b-a55b" target="_blank" rel="noopener">Nemotron 3 Ultra</a> | OpenRouter | 1M | text, reasoning | Reasoning tasks |

> **Full catalog of 350 models:** <a href="https://freellms.org/models" target="_blank" rel="noopener">freellms.org/models</a>

---

## Free Models by Category

### Best for Coding

| Model | Provider | Context |
|---|---|---|
| <a href="https://freellms.org/models/mistral-ai/codestral" target="_blank" rel="noopener">Codestral</a> | Mistral AI | 256K |
| <a href="https://freellms.org/models/openrouter/qwen-qwen3-coder-30b-a3b-instruct" target="_blank" rel="noopener">Qwen3 Coder 30B</a> | OpenRouter | 262K |
| <a href="https://freellms.org/models/nvidia-nim/deepseek-ai-deepseek-coder-6-7b-instruct" target="_blank" rel="noopener">DeepSeek Coder</a> | NVIDIA NIM | 131K |

### Best for Long Context

| Model | Provider | Context |
|---|---|---|
| <a href="https://freellms.org/models/google-gemini/gemini-3-6-flash" target="_blank" rel="noopener">Gemini 3.6 Flash</a> | Google | 1M |
| <a href="https://freellms.org/models/nvidia-nim/z-ai-glm-5-2" target="_blank" rel="noopener">GLM 5.2</a> | NVIDIA NIM | 1M |
| <a href="https://freellms.org/models/cohere/command-a-218b" target="_blank" rel="noopener">Command A+ (218B)</a> | Cohere | 436K |

### Best for Vision / Multimodal

| Model | Provider | Modalities |
|---|---|---|
| <a href="https://freellms.org/models/google-gemini/gemini-3-6-flash" target="_blank" rel="noopener">Gemini 3.6 Flash</a> | Google | text, image, audio, video |
| <a href="https://freellms.org/models/openrouter/qwen-qwen3-vl-235b-a22b-instruct" target="_blank" rel="noopener">Qwen3 VL 235B</a> | OpenRouter | text, vision |
| <a href="https://freellms.org/models/nvidia-nim/meta-llama-3-2-90b-vision-instruct" target="_blank" rel="noopener">Llama 3.2 90B Vision</a> | NVIDIA NIM | text, vision |

### Best for Reasoning

| Model | Provider | Context |
|---|---|---|
| <a href="https://freellms.org/models/chutes-ai/deepseek-ai-deepseek-r1" target="_blank" rel="noopener">DeepSeek R1</a> | Chutes.ai | 131K |
| <a href="https://freellms.org/models/openrouter/nvidia-nemotron-3-ultra-550b-a55b" target="_blank" rel="noopener">Nemotron 3 Ultra</a> | OpenRouter | 1M |
| <a href="https://freellms.org/models/cloudflare-workers-ai/cf-qwen-qwq-32b" target="_blank" rel="noopener">QwQ 32B</a> | Cloudflare Workers AI | 8K |

> **Compare all models side by side:** <a href="https://freellms.org/compare" target="_blank" rel="noopener">freellms.org/compare</a>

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

Change `base_url` + `model` to use Gemini, Mistral, Cohere, or any of 350 free models. Config snippets for every tool: <a href="https://freellms.org/config" target="_blank" rel="noopener">freellms.org/config</a>

---

## Why use free LLM models?

- **Zero cost** — permanently free tiers, not trial credits
- **350 models** — Llama, Qwen, DeepSeek, Gemma, Mistral, GLM, Kimi, Nemotron
- **OpenAI-compatible** — drop-in for Cursor, Codex, Claude Code, Aider, Cline
- **Regularly refreshed** — new models added as providers release them

Browse, compare, and use all 350 free LLM models at <a href="https://freellms.org/models" target="_blank" rel="noopener">**freellms.org/models**</a>.

---

## Related Resources

- <a href="https://github.com/freellms/free-llm-api-keys" target="_blank" rel="noopener">Free LLM API keys</a>
- <a href="https://github.com/freellms/free-ai-proxy-gateway" target="_blank" rel="noopener">Free AI proxy gateway</a>
- <a href="https://github.com/freellms/free-openai-compatible-api" target="_blank" rel="noopener">Free OpenAI-compatible API</a>
- <a href="https://github.com/freellms/awesome-free-ai-agents" target="_blank" rel="noopener">Awesome free AI agents</a>
- <a href="https://github.com/freellms/awesome-freellm-apis" target="_blank" rel="noopener">Awesome free LLM APIs</a>

## License

MIT — model data sourced from <a href="https://freellms.org/" target="_blank" rel="noopener">freellms.org</a>. See [LICENSE](LICENSE).
