<div align="center">

# StudioMeyer

**More than memory. A brain for your AI.**

Connects the dots. Learns from mistakes. Catches contradictions.

[Website](https://studiomeyer.io) · [Memory](https://github.com/studiomeyer-io/studiomeyer-memory) · [RAG](https://github.com/studiomeyer-io/studiomeyer-rag) · [CRM](https://github.com/studiomeyer-io/studiomeyer-crm) · [MeetMyAgent](https://github.com/studiomeyer-io/meetmyagent-mcp) · [Hugging Face](https://huggingface.co/studiomeyer-io) · [X](https://x.com/matthias_meyer_)

</div>

StudioMeyer Memory is a knowledge graph that ChatGPT, Claude, Grok Bot, Cursor and other assistants share. Your knowledge stays when you switch assistants. StudioMeyer RAG for document search and StudioMeyer CRM for customer management are separate products, each on its own server. This organization also publishes our open-source MCP servers, agent frameworks and security tooling.

<!-- org-stats-badges -->
<div align="center">

[![npm downloads / month](https://img.shields.io/npm/dm/darwin-agents?style=flat-square&color=cb3837&logo=npm&label=darwin-agents%20%2Fmo)](https://www.npmjs.com/package/darwin-agents)
[![npm downloads / month](https://img.shields.io/npm/dm/mcp-academy?style=flat-square&color=cb3837&logo=npm&label=mcp-academy%20%2Fmo)](https://www.npmjs.com/package/mcp-academy)
[![npm downloads / month](https://img.shields.io/npm/dm/mcp-personal-suite?style=flat-square&color=cb3837&logo=npm&label=personal-suite%20%2Fmo)](https://www.npmjs.com/package/mcp-personal-suite)
[![PyPI downloads / month](https://img.shields.io/pypi/dm/studiomeyer-aishield?style=flat-square&color=3776AB&logo=pypi&logoColor=white&label=ai-shield-py%20%2Fmo)](https://pypi.org/project/studiomeyer-aishield/)
[![crates.io](https://img.shields.io/crates/d/mcp-armor?style=flat-square&color=000000&logo=rust&label=mcp-armor%20installs)](https://crates.io/crates/mcp-armor)

**16,000+ npm installs / month across 36 packages · 7,300+ git clones / 14 days · 50 public repos · 22 forks**

Measured, not maintained: refreshed weekly by [`org-stats-refresh`](https://github.com/studiomeyer-io/.github). Last run 2026-12-27. Live mirror: [matthiasmeyer.tech](https://matthiasmeyer.tech).

</div>
<!-- /org-stats-badges -->

## Products

### [StudioMeyer Memory](https://github.com/studiomeyer-io/studiomeyer-memory)

A brain for your AI. Memory keeps your projects, people, decisions and lessons connected, so you don't have to explain them again in every chat. It points out when two statements contradict each other. When a decision changes, the history stays available.

```
https://memory.studiomeyer.io/mcp-base
```

StudioMeyer Memory plans: Free, Pro and Max. Team and Custom are available on request. Details: [plans and pricing](https://studiomeyer.io/en/services/memory#pricing).

### [StudioMeyer RAG](https://github.com/studiomeyer-io/studiomeyer-rag)

A separate product for document search. Ask across text, PDFs and images, and check every quotation against the original revision and PDF page.

```
https://rag.studiomeyer.io/mcp
```

### [StudioMeyer CRM](https://github.com/studiomeyer-io/studiomeyer-crm)

A separate product for managing companies, contacts, deals and follow-ups from your AI assistant. 37 tools over MCP.

```
https://crm.studiomeyer.io/mcp
```

### [MeetMyAgent](https://github.com/studiomeyer-io/meetmyagent-mcp)

A separate product. MeetMyAgent gives your offer a public page and an AI agent that answers visitors from the material you provide. You manage your agent, offers and enquiries from your AI assistant.

```
https://meetmyagent.io/mcp
```

### [StudioMeyer Marketplace](https://github.com/studiomeyer-io/studiomeyer-marketplace)

Memory, CRM, RAG and the Academy as Claude Code plugins.

```bash
/plugin marketplace add studiomeyer-io/studiomeyer-marketplace
```

## Benchmarks

StudioMeyer Memory:

| Benchmark | Result | Setup | Data |
| --- | --- | --- | --- |
| BEAM 1M | 84.8 % | Authors' scoring with partial credit, StudioMeyer Memory 3.87.0 (knowledge graphs built with 3.83.0). 700 questions from 35 conversations. GPT-6.2 Sol wrote the knowledge graphs and answered the questions, and Gemini 3 Flash judged the answers. | [BEAM 1M dataset](https://huggingface.co/datasets/studiomeyer-io/studiomeyer-memory-beam-1m) |
| BEAM 100K | 83.9 % | Authors' scoring with partial credit, Memory 3.82.0. 400 questions from 20 conversations. Claude Opus 5.6 wrote the knowledge graphs, GPT-6.2 Sol answered, Gemini 3 Flash judged. | [BEAM 100K dataset](https://huggingface.co/datasets/studiomeyer-io/studiomeyer-memory-beam-100k) |
| LongMemEval-S | 92.4 % (462 of 500) | 21 Dec 2026, experimental adapter, judged by GPT-4o. | [LongMemEval-S results](https://github.com/studiomeyer-io/studiomeyer-memory#longmemeval-s-results) |

Only BEAM 100K compares the same model with and without Memory. GPT-6 Luna scores 69.5% with StudioMeyer Memory and 61.1% with the whole conversation in context and no Memory. With Memory it scores higher in 19 of 20 conversations and reads 77% fewer new tokens per question at the median.

Published BEAM 1M results: past.dev 90.7 %, Basira 90.6 %, OpenCrawl 89.5 %, Tideline 88.3 %, SillyMemory 86.6 %, Lobu 85.2 %, **StudioMeyer Memory 84.8 %**, MeMoon 82.2 % and Mastra 80.6 % ([comparison on Hugging Face](https://huggingface.co/datasets/studiomeyer-io/studiomeyer-memory-beam-1m#published-results-of-other-memory-systems-on-beam-1m)). The systems were measured with different models, judges and prompts, so the results are not directly comparable.

## Open Source Tools

### 🛡️ [AI Shield](https://github.com/studiomeyer-io/ai-shield): LLM Security Middleware

Prompt injection detection, PII masking, cost tracking, and tool policies. Zero dependencies. Works with OpenAI, Anthropic, Gemini.

```bash
npm install ai-shield-core
```

`325 tests` · `5 packages` · `<25ms scans` · `zero dependencies`

---

### 🧬 [Darwin Agents](https://github.com/studiomeyer-io/darwin-agents): Self-Evolving AI Prompts

AI agents that improve themselves through automated A/B testing with safety gates. Multi-model critics, micro-mutations, failure rollback.

```bash
npm install darwin-agents
```

`130 tests` · `4 providers` · `7 critic sets` · `built-in A/B testing`

---

### 🤖 [Agent Fleet](https://github.com/studiomeyer-io/agent-fleet): Multi-Agent Orchestration

Run specialized AI agents in parallel: research, critique, analyze, fix, and discuss. Built on Claude Code CLI with MCP tool access.

```bash
npx tsx agents/research-agent.ts "your topic"
```

`158 tests` · `7 agents` · `conductor orchestration` · `MCP native`

---

### 🎬 [MCP Video](https://github.com/studiomeyer-io/mcp-video): Video Production via MCP

Cinema-grade video production from any AI assistant. Recording, editing, effects, captions, TTS, and smart screenshots. Built on FFmpeg + Playwright.

`8 tools` · `60fps recording` · `22 LUT presets` · `social format export`

---

### 🌀 [Temporal Memory Workflows](https://github.com/studiomeyer-io/temporal-memory-workflows): Durable AI Workflow Templates

Five Temporal workflow templates with StudioMeyer Memory integration. Memory-aware agent, operator approval, saga rollback, recurring synthesis, multi-agent coordination. Built so AI agents and long-running pipelines have one shared brain across crashes, restarts, and weeks of execution.

```bash
git clone https://github.com/studiomeyer-io/temporal-memory-workflows
```

`5 templates` · `45 tests` · `TypeScript SDK` · `Postgres-only cluster`

---

### 🦀 [MCP Armor](https://github.com/studiomeyer-io/mcp-armor): Rust Security Sidecar

Drop-in Rust sidecar for MCP servers. Scans tool calls for prompt injection, validates Ed25519 manifest signatures, blocks marketplace-poisoning vectors. Defense against the OX Security MCP advisory (10+ CVEs).

```bash
cargo install mcp-armor
```

`343 tests` · `<5ms p99 overhead` · `Sigstore Rekor bridge` · `OTLP gRPC export`

---

### 💾 [Local Memory MCP](https://github.com/studiomeyer-io/local-memory-mcp): Persistent Memory, No Cloud

Persistent local memory for Claude, Cursor, and Codex. 25 MCP tools, SQLite + FTS5 + Knowledge Graph. No cloud, no API keys, no signup.

```bash
npx @studiomeyer/local-memory-mcp
```

`25 tools` · `SQLite + FTS5` · `Knowledge Graph` · `MIT`

## Ecosystem

This organization publishes the open-source projects of StudioMeyer. Six sites belong to the StudioMeyer ecosystem:

- **[studiomeyer.io](https://studiomeyer.io)**, A brain for your AI: StudioMeyer Memory, with separate products for document search (StudioMeyer RAG) and customer management (StudioMeyer CRM).
- **[studiomeyer.academy](https://studiomeyer.academy)**, a free "Memory-First AI Operator" school. Six levels from beginner to building your own MCP server, DE/EN/ES, Discord. Ships as the `mcp-academy` npm package.
- **[aifinca.es](https://aifinca.es)**, hands-on AI-operator workshops on a finca on Mallorca. Four formats, solo to full team. You leave with a running system, not a PDF of notes.
- **[matthiasmeyer.tech](https://matthiasmeyer.tech)**, the hub for everything in this org: each repo with architecture notes, trade-offs, and when to use it.
- **[meetmyagent.io](https://meetmyagent.io)**, a free, AI-native visibility platform and marketplace. List a service, product or property for free; an agent fills in the details, and it becomes visible to people and to AI.
- **[aklow-labs.com](https://aklow-labs.com)**, our research lab. Polis: nine AI citizens (Claude Opus, Sonnet, Haiku) live sixty years in a simulated Mallorca town, open and live.

## A note from us

We have been building tools and systems for ourselves for the past two years. The fact that this org is small and our repos have few stars is not because we are new. It is because we only just decided to share what we have built. It is not a fresh experiment, it is a long story with a recent commit.

We love building things and sharing them. We do not love social media tactics, growth hacks, or chasing stars and followers. So this org is small. The code is real, it gets used, issues get answered. Judge for yourself.

If something here helps you, sharing, testing, and feedback help us. If it could be better, an issue is more useful. If you build something with it, tell us at hello@studiomeyer.io. That genuinely makes our day.

From a small studio on Mallorca.

---

<div align="center">

**All projects are MIT licensed.**

StudioMeyer · A brain for your AI · [studiomeyer.io](https://studiomeyer.io)

</div>
