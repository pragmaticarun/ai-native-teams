---
title: Tools landscape (December 2026)
description: A dated, vendor-neutral map of AI tools by category, with versions checked in December 2026.
sidebar: { order: 1 }
---

AI tools change monthly. This page lists **representative** tools by category so you can find them; inclusion isn't an endorsement and the lists aren't exhaustive. Always use what your organisation has approved.

**Last reviewed: 27 December 2026.** Versions marked with a date were checked against their package registries or GitHub releases on that date.

## Assistants and models

| Category | Examples |
|---|---|
| General assistants (business tiers) | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Microsoft 365 Copilot, Mistral Vibe ([formerly Le Chat](https://help.mistral.ai/en/articles/682992-le-chat-is-now-vibe)), Perplexity |
| Model families via API | OpenAI GPT and reasoning models, Anthropic Claude (Opus, Sonnet, Haiku tiers), Google Gemini (Pro, Flash tiers), Mistral, Cohere, SpaceXSI (formerly xAI) Grok |
| Open-weight models | Llama (Meta), Gemma (Google), Mistral and Qwen families, DeepSeek, and others; run via cloud platforms or tools such as llama.cpp, Ollama, vLLM |
| Cloud model platforms | Amazon Bedrock, Google Gemini Enterprise Agent Platform ([the evolution of Vertex AI](https://cloud.google.com/blog/products/ai-machine-learning/introducing-gemini-enterprise-agent-platform)), Microsoft Foundry ([formerly Azure AI Foundry](https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry)) |

## Coding agents

CLI versions from npm, 27 December 2026:

| Tool | Notes |
|---|---|
| Claude Code (`@anthropic-ai/claude-code` 2.1.358) | Terminal, IDE and web; skills, MCP, hooks ([docs](https://docs.claude.com/en/docs/claude-code/overview)) |
| OpenAI Codex CLI (`@openai/codex` 0.180.0) and Codex cloud | ([Codex cloud](https://developers.openai.com/codex/cloud)) |
| GitHub Copilot (IDE, CLI `@github/copilot` 1.0.129, cloud agent) | Assign an issue, get a PR. The cloud agent was earlier called the coding agent ([docs](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github)) |
| Gemini CLI (`@google/gemini-cli` 0.74.1) | Since 18 June 2026 it no longer serves free individual, Google AI Pro or Ultra accounts; Google points them to **Antigravity CLI**. Access continues with Gemini Code Assist Standard or Enterprise licences and paid API keys ([Google announcement](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)) |
| Grok Build (Cursor until 30 Nov 2026) | Desktop app, terminal and cloud agents ([rename announcement](https://grok.com/news/cursor-is-now-grok-build)); reads `AGENTS.md`, `.grok/rules/` and `.cursor/rules/` ([rules docs](https://docs.grok.com/build/features/project-rules)) |
| Devin and Devin Desktop | Devin Desktop is the new name for Windsurf since 2 June 2026 ([announcement](https://devin.ai/blog/windsurf-is-now-devin-desktop)) |
| Kiro | AWS spec-driven IDE and CLI ([docs](https://kiro.dev/docs/specs/)). AWS's replacement for Amazon Q Developer in the IDE: Q Developer closed to new sign-ups on 15 May 2026, and its IDE plugins and paid subscriptions reach end of support on 30 April 2027 ([AWS announcement](https://aws.amazon.com/blogs/devops/amazon-q-developer-end-of-support-announcement/)) |
| Others | JetBrains AI |

Spec-driven development: **GitHub Spec Kit** v1.5.1 (15 Dec 2026), [github/spec-kit](https://github.com/github/spec-kit).

## Agent frameworks and SDKs

Versions from PyPI/npm, 27 December 2026:

| Framework | Python | TypeScript |
|---|---|---|
| LangGraph | `langgraph` 1.3.6 | `@langchain/langgraph` 1.8.2 |
| OpenAI Agents SDK | `openai-agents` 0.30.0 | `@openai/agents` 0.25.0 |
| Claude Agent SDK | `claude-agent-sdk` 0.2.205 | `@anthropic-ai/claude-agent-sdk` 0.3.358 |
| Pydantic AI | `pydantic-ai` 2.84.0 | |
| Vercel AI SDK | | `ai` 7.1.21 |
| Mastra | | `@mastra/core` 1.91.0 |

Durable execution for long-running agents: Temporal, DBOS, Restate, Inngest.

## MCP

- Spec revision **2026-07-28** ([changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)); next targeted for 30 March 2027.
- Official SDKs (checked 27 December 2026): Python `mcp` 2.4.1; TypeScript `@modelcontextprotocol/server` and `@modelcontextprotocol/client` 2.6.0; plus other languages.
- Debugging: MCP Inspector.
- Many vendors publish official MCP servers for their products. Check the publisher before installing ([M5](/ai-native-teams/m05-agents/mcp/#choosing-and-approving-mcp-servers)).

## Knowledge, RAG and search

| Category | Examples |
|---|---|
| Vector search | pgvector (Postgres), Pinecone, Weaviate, Qdrant, Milvus, Elasticsearch/OpenSearch, and vector features in cloud databases |
| Rerankers & embeddings | Embedding and reranking models from Cohere, Voyage AI, OpenAI, Google, Jina and open-weight options |
| Document parsing | Unstructured, LlamaParse, Docling, and multimodal models reading page images |
| Frameworks | LlamaIndex, LangChain, Haystack |
| Workplace search / enterprise assistants | Built-in connectors in enterprise assistants and workplace search products |

## Evals and observability

Versions from PyPI/npm, 27 December 2026: `inspect-ai` 0.3.298 ([Inspect](https://inspect.aisi.org.uk/)), `promptfoo` 0.128.0 ([docs](https://www.promptfoo.dev/docs/intro/)), `deepeval` 4.3.7, `ragas` 0.4.4, `braintrust` 0.59.0, `langsmith` 0.18.3, `arize-phoenix` 23.3.0, `logfire` 6.3.0. Also Langfuse and Weights & Biases Weave. OpenTelemetry [GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/).

## Automation and agent builders

Zapier, Make, n8n, Microsoft Power Automate and Copilot Studio, plus agent builders and workflow features from AI vendors and many SaaS platforms.

## Security and governance

OWASP GenAI Security Project ([genai.owasp.org](https://genai.owasp.org/)), MITRE ATLAS, NIST AI RMF and AI 600-1, ISO/IEC 42001; guardrail tools and AI security platforms from many vendors and open-source projects.

## Sources

Versions for frameworks, coding agents, MCP SDKs and eval tools come from the verified tooling snapshot in the companion course's [syllabus](https://github.com/pragmaticarun/ai-native-course/blob/main/SYLLABUS.md) (checked 13 Nov 2026, pins re-checked 17 Nov 2026). Since 29 November 2026 they are re-checked weekly against npm, PyPI and the Spec Kit [changelog](https://github.com/github/spec-kit/blob/main/CHANGELOG.md).
