<p align="center">
  <a href="https://voight.xyz"><img src="https://raw.githubusercontent.com/Voightxyz/.github/main/profile/assets/banner-hands.png" alt="Voight: built for the agentic era" width="100%" /></a>
</p>

<h1 align="center">Voight</h1>

<p align="center">
  The Open Inference Market.<br />
  One API to access open models from independent providers at the best available prices, hosted agents, and observability for all of them.
</p>

<p align="center">
  <a href="https://voight.xyz">Website</a> ·
  <a href="https://voight.xyz/router">Models</a> ·
  <a href="https://voight.xyz/company">Company</a> ·
  <a href="https://docs.voight.xyz">Docs</a> ·
  <a href="https://www.npmjs.com/org/voightxyz">npm</a> ·
  <a href="https://pypi.org/project/voight-check/">PyPI</a> ·
  <a href="https://x.com/Voightxyz">X</a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@voightxyz/router"><img src="https://img.shields.io/npm/dm/%40voightxyz%2Frouter?label=%40voightxyz%2Frouter%20downloads&color=555" alt="@voightxyz/router monthly downloads" /></a>
  <a href="https://pypi.org/project/voight-check/"><img src="https://img.shields.io/pypi/v/voight-check?label=voight-check&color=555" alt="voight-check version" /></a>
  <a href="https://www.npmjs.com/package/@voightxyz/sdk"><img src="https://img.shields.io/npm/dm/%40voightxyz%2Fsdk?label=%40voightxyz%2Fsdk%20downloads&color=555" alt="@voightxyz/sdk monthly downloads" /></a>
  <a href="https://pypi.org/project/bitfrost/"><img src="https://img.shields.io/pypi/dm/bitfrost?label=bitfrost%20downloads&color=555" alt="bitfrost monthly downloads" /></a>
  <a href="https://www.npmjs.com/package/@voightxyz/agents-mcp"><img src="https://img.shields.io/npm/v/%40voightxyz%2Fagents-mcp?label=agents-mcp&color=555" alt="@voightxyz/agents-mcp version" /></a>
</p>

---

## Models: the open inference market

**[Voight Models](https://voight.xyz/router)** is the open inference market: independent providers serve open models and set their prices, and you access them through one OpenAI- and Anthropic-compatible API and one balance, at the best available prices. Each key can have its own monthly limit, and every call shows its model, tokens and exact cost. Run models? Bring your GPUs, serve models and set your prices: [voight.xyz/providers](https://voight.xyz/providers).

It runs on the open-source router below.

## Open-source router

An open-source LLM router and gateway: use any OpenAI-compatible model, from a hosted provider or your own vLLM, llama.cpp, Ollama or LM Studio, in any coding agent or app that speaks the OpenAI or Anthropic API.

- **Format translation, both ways.** Anthropic Messages or the OpenAI Responses API in, OpenAI Chat Completions to the model, the caller's format out, streaming and tool calls included.
- **OpenRouter compatible.** OpenRouter code switches by changing the base URL.
- **Tool call repair.** Broken tool-call arguments from open models are fixed before they reach the agent.
- **Fallback** across upstreams, **zero runtime dependencies**, and tested setups for 12 coding agents.

| Get it | What it is | Run |
| --- | --- | --- |
| [`router`](https://github.com/Voightxyz/router) | The router, as a command or a library | `npx @voightxyz/router` |
| Container image | The same router without Node (linux/amd64, linux/arm64) | `docker run ghcr.io/voightxyz/router` |
| [Binaries](https://github.com/Voightxyz/router/releases) | Single files for Linux, macOS and Windows, with checksums and build provenance | download and run |
| [`voight-check`](https://github.com/Voightxyz/router/tree/main/python) | Checks whether a model behind any OpenAI-compatible endpoint is ready for coding agents | `pip install voight-check` |

**[Voight Models](https://voight.xyz/router)** runs the same engine behind one Voight key, with pay-as-you-go billing and a dashboard for activity, logs and keys.

## Observability

Voight captures every prompt, tool call, model response, decision and error your agents and AI applications make, and turns that stream into three things:

- **Live traces.** A timeline for every run, grouped into traces, with token, cost and latency attribution down to the end user.
- **Root-cause debugging.** Failed runs land in an issue queue with an AI diagnosis of what went wrong, not just the stack trace.
- **An audit trail.** Every event is hashed and kept with its full context, so any run can be searched, replayed and reviewed later. Tamper-evident by architecture, not policy.

It works with the agents you already have: coding agents (Claude Code, Cursor, Codex), production LLM apps (OpenAI, Anthropic, the Vercel AI SDK, any Python stack) and custom runtimes over a plain HTTP API. The same event model is built to extend to robots, drones and other physical autonomous systems.

### Start here

| Package | For | Install |
| --- | --- | --- |
| [`@voightxyz/sdk`](https://github.com/Voightxyz/voight-sdk) | Coding agents (Claude Code, Cursor, Codex sessions) and any TypeScript agent | `npx -y @voightxyz/sdk setup` |
| [`@voightxyz/openai`](https://github.com/Voightxyz/voight-openai) | Production apps on the OpenAI Node SDK | `npm install @voightxyz/openai` |
| [`@voightxyz/anthropic`](https://github.com/Voightxyz/voight-anthropic) | Production apps on the Anthropic Node SDK | `npm install @voightxyz/anthropic` |
| [`@voightxyz/vercel-ai`](https://github.com/Voightxyz/voight-vercel-ai) | Apps on the Vercel AI SDK (OpenTelemetry span exporter) | `npm install @voightxyz/vercel-ai` |
| [`bitfrost`](https://github.com/Voightxyz/bitfrost) | Python LLM apps (OpenTelemetry, standalone or shipping to Voight) | `pip install bitfrost` |
| HTTP API | Any language | [`POST /v1/events`](https://docs.voight.xyz/api-reference/events) |

Events from every package land in the same dashboard, under the same agent. Three capture levels (Minimal, Standard, Full) decide how much content leaves your machine; tokens, cost and latency always flow.

## Voight Agents

**[Voight Agents](https://agent.voight.xyz)** is a separate product: autonomous agents that Voight hosts and runs for you, live in about a minute on cloud or GPU, and observable with the platform from day one. It is built for the web3 market: each agent gets an on-chain identity and can run on decentralized GPU.

| Repository | What it is |
| --- | --- |
| [`agents-mcp`](https://github.com/Voightxyz/agents-mcp) | MCP server to deploy, operate, schedule and orchestrate Voight Agents from Claude Code, Cursor, Codex or any MCP client: `npx -y @voightxyz/agents-mcp` |
| [`nosana-agents`](https://github.com/Voightxyz/nosana-agents) | Agent container image, deploy tooling and job templates for Nosana GPUs |
| [`Nosana-SDK`](https://github.com/Voightxyz/Nosana-SDK) | Detect, verify and showcase agents running on Nosana GPU compute |

## Documentation

- Router: [README](https://github.com/Voightxyz/router#readme), [guides for 12 coding agents](https://github.com/Voightxyz/router/tree/main/docs/guides) and the [translation reference](https://github.com/Voightxyz/router/blob/main/docs/translation.md)
- Observability: [Introduction](https://docs.voight.xyz/introduction) and [Quickstart](https://docs.voight.xyz/quickstart)
- [Codex sessions as traces](https://docs.voight.xyz/sdk/codex) · [Library mode](https://docs.voight.xyz/sdk/library-mode) · [HTTP API](https://docs.voight.xyz/sdk/http-api)
- [Per-user cost attribution](https://docs.voight.xyz/concepts/per-user-spend)
- [Trust and security](https://docs.voight.xyz/trust/overview): GDPR, OWASP LLM Top 10, NIST AI RMF, SOC 2 readiness
- For AI assistants: [llms.txt](https://voight.xyz/llms.txt) and the [complete docs in one file](https://docs.voight.xyz/llms-full.txt)

## Company

Voight is built by Galaxyhub Labs Inc. (d/b/a Voight), a Delaware company founded in 2025 by [Dangel Rodriguez](https://www.linkedin.com/in/seenfinity/), a three-time hackathon winner, with a team of four across Spain and London. Voight is part of Xiaomi Orbit and Z.ai Startups and is supported by Nosana and Metaplex.

The full story, with dates, numbers and evidence: [voight.xyz/company](https://voight.xyz/company). Contact: team@voight.xyz. [Privacy and terms](https://docs.voight.xyz/legal/privacy).
