<div align="center">
  <a href="https://oaiproxy.com">
    <img src="./assets/banner.svg" alt="OAIProxy — 统一 AI 模型 API 网关" width="100%" />
  </a>

  <br />
  <br />

  <p>
    <a href="./README.md">English</a> · <strong>简体中文</strong> · <a href="https://oaiproxy.com">控制台主页</a> · <a href="https://oaiproxy.com/pricing">实时模型价格</a> · <a href="https://github.com/oaiproxy/quickstart">客户端接入指南</a> · <a href="https://github.com/oaiproxy/oaiproxy-cli">CLI 测速与配置工具</a> · <a href="mailto:contact@oaiproxy.com">contact@oaiproxy.com</a>
  </p>
</div>

---

## 关于 OAIProxy

**OAIProxy**（[oaiproxy.com](https://oaiproxy.com)）是面向开发者与 AI 编程智能体（AI Coding Agents）打造的高可用统一模型 API 网关。只需一个 API Key，即可通过独立网关域名 `https://api.oaiproxy.com` 原生调用 **OpenAI GPT-6**、**Anthropic Claude**、**Google Gemini**、**DeepSeek** 与 **GLM** 等 **39+ 前沿模型**。

- **三大原生协议直通**：同时支持 OpenAI（`/v1/chat/completions`、`/v1/responses`）、Anthropic 原生 `/v1/messages`（完美适配 **Claude Code**）以及 Google Gemini 原生 `/v1beta` 协议。
- **主流 AI 编程与对话工具开箱即用**：无缝接入 **Claude Code**、**Codex CLI**、**Cursor**、**Cline**、**Roo Code**、**Cherry Studio**、**CC Switch**、**LobeChat** 与 **Dify**。
- **原生上下文缓存（Prompt Caching）计费**：长上下文编码任务命中 `cache_read` 可享最高 **90%～97.5%** Token 成本直降。
- **美元（USD）透明按量计费**：支持邮箱与 Google OAuth 一键登录，Stripe 在线充值，逐笔调用 Token 与缓存命中明细实时可查，无包月席位捆绑。

---

## 30 秒快速接入

### 1. Claude Code（Anthropic 原生协议）

```bash
export ANTHROPIC_BASE_URL="https://api.oaiproxy.com"
export ANTHROPIC_AUTH_TOKEN="sk-your-oaiproxy-key"
claude
```

### 2. OpenAI Codex CLI（`~/.codex/config.toml`）

```toml
model = "gpt-6.3-astra"
model_provider = "oaiproxy"

[model_providers.oaiproxy]
name = "OAIProxy"
base_url = "https://api.oaiproxy.com/v1"
env_key = "OAIPROXY_API_KEY"
wire_api = "responses"
```

### 3. 标准 OpenAI 接口调用

```bash
curl https://api.oaiproxy.com/v1/chat/completions \
  -H "Authorization: Bearer $OAIPROXY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-sonnet-5-5",
    "messages": [{"role": "user", "content": "你好，OAIProxy！"}]
  }'
```

---

## 开源文档与工具仓库

- [**oaiproxy/quickstart**](https://github.com/oaiproxy/quickstart)：Claude Code、Codex CLI、Cursor、Cline、Cherry Studio、Dify 及 Python / Node.js / Go 完整接入示例集。
- [**oaiproxy/oaiproxy-cli**](https://github.com/oaiproxy/oaiproxy-cli)：零依赖命令行配置切换、实时模型价格查询与流式首字延迟（TTFT）测速工具。

<div align="center">
  <br />
  <a href="https://oaiproxy.com"><strong>立即前往 oaiproxy.com 获取 API Key →</strong></a>
  <br />
  <sub>商务合作与技术支持：<a href="mailto:contact@oaiproxy.com">contact@oaiproxy.com</a></sub>
</div>
