# Jack — Fully Local Autonomous AI Agent

> *"The future of productivity isn't working faster. It's delegating smarter."*

---

## What is Jack?

Jack is a fully autonomous AI agent that runs entirely on local hardware — no API keys, no cloud connection, no subscriptions. It accepts tasks via Telegram, plans the steps required, executes them against the local system, and reports back.

Jack is not a chat window. It has actual system access and acts on it.

---

## Stack

| Component | Details |
|-----------|---------|
| **Project name** | Jack |
| **Framework** | OpenClaw |
| **Model** | Gemma 4 E4B (Google open-source) |
| **Inference** | Local — 100% on-device, never leaves the machine |
| **OS** | Fedora Linux (dedicated physical install) |
| **Hardware** | NVIDIA RTX 4060, 16 GB DDR4 |
| **Interface** | Telegram bot |
| **Cost** | $0 — no API keys, no cloud, no subscription |

---

## What Jack Can Do

- Draft and edit text documents
- Manage files and directories
- Handle email management tasks
- Create and populate Excel spreadsheets
- Write functional code
- Plan and execute multi-step tasks autonomously

---

## How Jack Differs from ChatGPT

| | Jack | ChatGPT |
|---|---|---|
| Runs locally | Yes — RTX 4060 | No — OpenAI cloud |
| System access | Full — file system, email, code runner | None |
| Multi-step planning | Autonomous execution | Chat only |
| Data leaves machine | Never | Always |
| Ongoing cost | $0 | Subscription |
| Internet required | No | Yes |

Jack doesn't just answer questions. It plans steps, executes them against the local system, and reports outcomes.

---

## Why a Dedicated Fedora OS?

Jack runs on a **dedicated physical Fedora install** — not a VM, not a dual boot partition.

This is a deliberate security architecture decision. An AI agent with full system access running in a VM can still break out of the VM boundary, and a dual-boot setup shares physical storage with the primary OS. A physically separate OS means:

- The agent's blast radius is contained to its own OS instance
- The primary OS is never accessible from the agent's execution environment
- Compromised agent behavior cannot propagate to other systems on the machine

---

## Architecture

```
┌─────────────────────────────────────────┐
│           Telegram Bot Interface         │
│         (user sends task via chat)       │
└────────────────────┬────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────┐
│          OpenClaw Framework              │
│   (task parsing → step planning →        │
│    tool dispatch → result assembly)      │
└────────────────────┬────────────────────┘
                     │
          ┌──────────┴──────────┐
          ▼                     ▼
┌──────────────────┐   ┌────────────────────┐
│  Gemma 4 E4B     │   │  Tool Execution     │
│  (local inference│   │  Layer              │
│   RTX 4060)      │   │  - File system      │
│                  │   │  - Email client     │
│  16GB DDR4       │   │  - Code runner      │
└──────────────────┘   │  - Spreadsheets     │
                       └────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────┐
│         Reports back to user             │
│           via Telegram                   │
└─────────────────────────────────────────┘
```

---

## Setup

See [`docs/setup-guide.md`](docs/setup-guide.md) for full installation instructions.

---

## Related Project

[**Zatona**](https://github.com/EliaAmir/zatona-ai-agent-system) is a separate multi-agent system for research, coding, and automation tasks. It uses a different framework (Hermes Agent), runs a 4-model chain via OpenRouter, and adds real-time web search via local SearXNG. Jack and Zatona serve different use cases and are not the same system.