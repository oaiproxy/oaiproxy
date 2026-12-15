<div align="center">
  <a href="https://oaiproxy.com">
    <img src="./assets/banner.svg" alt="OAIProxy — Unified AI Model API Gateway" width="100%" />
  </a>

  <br />
  <br />

  <p>
    <a href="https://oaiproxy.com"><img src="https://img.shields.io/badge/Console-oaiproxy.com-2563EB?style=flat-square&logo=googlechrome&logoColor=white" alt="Website" /></a>
    <a href="https://api.oaiproxy.com/api/status"><img src="https://img.shields.io/badge/API_Gateway-api.oaiproxy.com-10B981?style=flat-square&logo=cloudflare&logoColor=white" alt="API Endpoint" /></a>
    <a href="https://oaiproxy.com/pricing"><img src="https://img.shields.io/badge/Models-39%2B_Frontier_LLMs-8B5CF6?style=flat-square" alt="39+ Models" /></a>
    <a href="https://oaiproxy.com"><img src="https://img.shields.io/badge/Billing-USD_Pay--As--You--Go-0EA5E9?style=flat-square&logo=stripe&logoColor=white" alt="USD Billing" /></a>
  </p>

  <p>
    <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a> · <a href="https://oaiproxy.com">Dashboard</a> · <a href="https://oaiproxy.com/pricing">Live Pricing</a> · <a href="https://github.com/oaiproxy/quickstart">Integration Guides</a> · <a href="https://github.com/oaiproxy/oaiproxy-cli">CLI Tool</a> · <a href="mailto:contact@oaiproxy.com">contact@oaiproxy.com</a>
  </p>
</div>

---

## Why OAIProxy?

**OAIProxy** ([oaiproxy.com](https://oaiproxy.com)) is a unified, developer-first AI API gateway built for AI coding agents, production apps, and multi-model workflows. One API key unlocks **39+ frontier models** across **OpenAI**, **Anthropic Claude**, **Google Gemini**, **DeepSeek**, and **GLM** via a single global endpoint: `https://api.oaiproxy.com`.

- **Native Multi-Protocol Compatibility** — No lossy translation layers. Call `/v1/chat/completions` & `/v1/responses` (OpenAI), `/v1/messages` (native Anthropic protocol for **Claude Code**), or `/v1beta/models` (native Google Gemini SDK).
- **Built for AI Coding Agents** — Drop-in support for **Claude Code**, **OpenAI Codex CLI**, **Cursor**, **Cline**, **Roo Code**, **Cherry Studio**, **CC Switch**, **LobeChat**, and **Dify**.
- **First-Class Prompt Caching** — Up to **90%–97.5% discount** on `cache_read` tokens for long-context agentic loops, tool calls, and extended thinking.
- **Transparent USD Pay-As-You-Go** — Instant sign-in with Email or Google OAuth, Stripe USD top-ups, per-request token & cache-hit cost breakdown, and zero monthly seat lock-in.

---

## 30-Second Quickstart

### 1. Claude Code (Native Anthropic Protocol)

```bash
export ANTHROPIC_BASE_URL="https://api.oaiproxy.com"
export ANTHROPIC_AUTH_TOKEN="sk-your-oaiproxy-key"
claude
```

### 2. OpenAI Codex CLI (`~/.codex/config.toml`)

```toml
model = "gpt-6.3-astra"
model_provider = "oaiproxy"

[model_providers.oaiproxy]
name = "OAIProxy"
base_url = "https://api.oaiproxy.com/v1"
env_key = "OAIPROXY_API_KEY"
wire_api = "responses"
```

### 3. OpenAI Python / TypeScript SDK & cURL

```bash
curl https://api.oaiproxy.com/v1/chat/completions \
  -H "Authorization: Bearer $OAIPROXY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-sonnet-5-5",
    "messages": [{"role": "user", "content": "Hello from OAIProxy!"}]
  }'
```

---

## Frontier Model Lineup (Sample USD Rates / 1M Tokens)

> Live machine-readable catalog & real-time pricing: [`https://api.oaiproxy.com/api/pricing`](https://api.oaiproxy.com/api/pricing) · Visual table: [`oaiproxy.com/pricing`](https://oaiproxy.com/pricing)

| Ecosystem | Featured Models | Input / Output (per 1M) | Cache Read | Native Protocols |
| :--- | :--- | :--- | :--- | :--- |
| **OpenAI GPT-6** | `gpt-6.3-astra`, `gpt-6.2-astra`<br/>`gpt-6.2-sol`, `gpt-6.1-sol`<br/>`gpt-6-luna` | `$8.00` / `$40.00`<br/>`$2.00` / `$10.00`<br/>`$0.10` / `$0.50` | `$0.40`<br/>`$0.10`<br/>`$0.01` | OpenAI Chat, Responses, Images (`gpt-image-2`) |
| **Anthropic Claude** | `claude-fable-5-2`<br/>`claude-opus-5-5`, `claude-opus-4-8`<br/>`claude-sonnet-5-5`, `claude-haiku-5-5` | `$8.00` / `$40.00`<br/>`$4.00–$5.00` / `$20–$25`<br/>`$2.00` / `$10.00` (`$0.10`/`$0.50`) | `$0.20`<br/>`$0.20–$0.50`<br/>`$0.10` (`$0.01`) | Native Anthropic `/v1/messages` & OpenAI `/v1` |
| **Google Gemini** | `gemini-4-carbon`, `gemini-4-neon`<br/>`gemini-4-hydrogen`<br/>`gemini-3-flash`, `gemini-3.1-flash-lite` | `$3.00–$4.00` / `$15–$20`<br/>`$1.50` / `$7.50`<br/>`$0.25–$0.50` / `$1.50–$3.00` | `$0.15–$0.20`<br/>`$0.075`<br/>`$0.025–$0.05` | Native Gemini `/v1beta` & OpenAI `/v1` |
| **DeepSeek & GLM** | `deepseek-v4-pro`, `deepseek-flash`<br/>`glm-5.3`, `glm-5.3-flash` | Official USD pay-as-you-go<br/>`$0.11–$1.10` / `$0.38–$3.84` | Supported | OpenAI, Responses & Anthropic |

---

## Official Open-Source Repositories

| Repository | Description |
| :--- | :--- |
| [**oaiproxy/quickstart**](https://github.com/oaiproxy/quickstart) | Copy-paste setup guides & config templates for Claude Code, Codex CLI, Cursor, Cline, Roo Code, Cherry Studio, Dify, Python, Node.js & Go. |
| [**oaiproxy/oaiproxy-cli**](https://github.com/oaiproxy/oaiproxy-cli) | Zero-dependency CLI tool to configure AI coding agents, inspect live model pricing, and benchmark streaming TTFT latency against `api.oaiproxy.com`. |

<div align="center">
  <br />
  <a href="https://oaiproxy.com"><strong>Get Your API Key at oaiproxy.com →</strong></a>
  <br />
  <sub>Support &amp; Enterprise Inquiries: <a href="mailto:contact@oaiproxy.com">contact@oaiproxy.com</a></sub>
</div>
