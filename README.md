<p align="center">
  <h1 align="center">Free LLM Models — 400+ Free Large Language Models</h1>
  <p align="center"><strong>The complete catalog of free LLM models</strong> — Llama, Qwen, DeepSeek, Gemma, Mistral, GLM, Kimi, Nemotron, and 400+ more, all accessible via free API tiers.</p>
</p>

<p align="center">
  <a href="http://freellms.org/" target="_blank" rel="noopener"><strong>🌐 Browse all 400+ free models at freellms.org</strong></a>
</p>

---

## What is this?

A structured catalog of **free large language models** — every model here is accessible through a permanently free API tier. No trial credits, no expiring allowances. Search by context window, modality, provider, or rate limit.

> **Live, searchable model catalog:** <a href="http://freellms.org/" target="_blank" rel="noopener">freellms.org</a>

---

## Free LLM Models by Provider

### Top Free Models

| Model | Provider | Context | Modality | Best For |
|---|---|---|---|---|
| <a href="http://freellms.org/" target="_blank" rel="noopener">Llama 3.3 70B</a> | Groq | 131K | text | General chat |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Gemini 3.6 Flash</a> | Google | 1M | text, image, audio, video | Long context, vision |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Mistral Large 3</a> | Mistral AI | 256K | text, code | Code generation |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Command A+ (218B)</a> | Cohere | 436K | text | RAG, long docs |
| <a href="http://freellms.org/" target="_blank" rel="noopener">GLM 5.2</a> | NVIDIA NIM | 1M | text | Reasoning |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Kimi K2</a> | Groq | 131K | text | Long-context chat |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Qwen 3.5 397B</a> | ModelScope | 131K | text, vision | Multilingual |
| <a href="http://freellms.org/" target="_blank" rel="noopener">DeepSeek V4 Flash</a> | OpenRouter | 1M | text | Reasoning |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Gemma 4 31B</a> | Google | 1M | text | General purpose |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Nemotron 3 Ultra</a> | NVIDIA | 1M | text, reasoning | Reasoning tasks |

> **Full catalog of 400+ models:** <a href="http://freellms.org/" target="_blank" rel="noopener">freellms.org</a>

---

## Free Models by Category

### Best for Coding

| Model | Provider | Context |
|---|---|---|
| <a href="http://freellms.org/" target="_blank" rel="noopener">Codestral</a> | Mistral AI | 256K |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Qwen3 Coder 30B</a> | ModelScope | 131K |
| <a href="http://freellms.org/" target="_blank" rel="noopener">DeepSeek Coder</a> | NVIDIA NIM | 128K |

### Best for Long Context

| Model | Provider | Context |
|---|---|---|
| <a href="http://freellms.org/" target="_blank" rel="noopener">Gemini 3.6 Flash</a> | Google | 1M |
| <a href="http://freellms.org/" target="_blank" rel="noopener">GLM 5.2</a> | NVIDIA NIM | 1M |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Command A+ (218B)</a> | Cohere | 436K |

### Best for Vision / Multimodal

| Model | Provider | Modalities |
|---|---|---|
| <a href="http://freellms.org/" target="_blank" rel="noopener">Gemini 3.6 Flash</a> | Google | text, image, audio, video |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Qwen3 VL 235B</a> | ModelScope | text, vision |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Llama 3.2 90B Vision</a> | NVIDIA NIM | text, vision |

### Best for Reasoning

| Model | Provider | Context |
|---|---|---|
| <a href="http://freellms.org/" target="_blank" rel="noopener">DeepSeek R1</a> | OpenRouter | 131K |
| <a href="http://freellms.org/" target="_blank" rel="noopener">Nemotron 3 Ultra</a> | NVIDIA | 1M |
| <a href="http://freellms.org/" target="_blank" rel="noopener">QwQ 32B</a> | Cloudflare | 131K |

> **Compare all models side by side:** <a href="http://freellms.org/" target="_blank" rel="noopener">freellms.org</a>

---

## Quick Start — Use Any Free Model in 30 Seconds

### 1. Get a free API key

```bash
# Groq — no credit card, instant key
export OPENAI_API_KEY="your-groq-key"      # get at freellms.org
```

### 2. Call any free model

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.groq.com/openai/v1",  # free
    api_key="YOUR_FREE_KEY",                     # freellms.org
)

# Free Llama 3.3 70B
response = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=[{"role": "user", "content": "Hello, free LLM!"}],
)
print(response.choices[0].message.content)
```

### 3. Switch models / providers

Change `base_url` + `model` to use Gemini, Mistral, Cohere, or any of 400+ free models. Config snippets for every tool: <a href="http://freellms.org/" target="_blank" rel="noopener">freellms.org</a>

---

## Why use free LLM models?

- **Zero cost** — permanently free tiers, not trial credits
- **400+ models** — Llama, Qwen, DeepSeek, Gemma, Mistral, GLM, Kimi, Nemotron
- **OpenAI-compatible** — drop-in for Cursor, Codex, Claude Code, Aider, Cline
- **Daily updated** — new models added as providers release them

Browse, compare, and use all 400+ free LLM models at <a href="http://freellms.org/" target="_blank" rel="noopener">**freellms.org**</a>.

---

## Related Resources

- <a href="http://freellms.org/" target="_blank" rel="noopener">Free LLM API keys</a>
- <a href="http://freellms.org/" target="_blank" rel="noopener">Free AI proxy gateway</a>
- <a href="http://freellms.org/" target="_blank" rel="noopener">Free OpenAI-compatible API</a>
- <a href="http://freellms.org/" target="_blank" rel="noopener">Awesome free AI agents</a>
- <a href="http://freellms.org/" target="_blank" rel="noopener">Awesome free LLM APIs</a>

## License

MIT — model data sourced from <a href="http://freellms.org/" target="_blank" rel="noopener">freellms.org</a>, updated daily.
