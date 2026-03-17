<div align="center">

# AI Coding Skills

**23 modular skills for AI-powered software development**

Agent safety, coding tools, frameworks, and best practices -- all in one place.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/LeoLin990405/ai-coding-skills?style=social)](https://github.com/LeoLin990405/ai-coding-skills/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/LeoLin990405/ai-coding-skills)](https://github.com/LeoLin990405/ai-coding-skills/issues)
[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill%20Pack-blueviolet)](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/skills)

</div>

---

## Features

| Category | What You Get |
|----------|-------------|
| **Agent Safety & Alignment** | Guardrails, prompt injection defense, constitutional AI, system prompt design |
| **Claude / Anthropic Ecosystem** | Agent SDK, hooks system, CLAUDE.md authoring patterns |
| **OpenAI Ecosystem** | Agents SDK, Codex CLI, Responses API, sandbox modes |
| **Model Context Protocol** | MCP spec, server development (Python & TS), 100+ ecosystem servers |
| **AI Coding Tools** | Copilot, Cursor, Windsurf, Aider, Cline -- deep mastery guides |
| **Multi-Agent Frameworks** | LangChain/LangGraph, CrewAI, AutoGen, Mastra, Vercel AI SDK |
| **Code Quality & DevOps** | AI code review, testing, security scanning, refactoring & debugging |

Each skill is a self-contained `SKILL.md` file following the [Claude Code skill format](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/skills), compatible with Claude Code and usable as reference documentation for any AI coding workflow.

## Quick Start

```bash
# Install all skills into your Claude Code skills directory
git clone https://github.com/LeoLin990405/ai-coding-skills.git ~/.claude/skills/ai-coding-skills

# Or shallow clone for faster download
git clone --depth 1 https://github.com/LeoLin990405/ai-coding-skills.git ~/.claude/skills/ai-coding-skills
```

Once cloned, Claude Code automatically discovers skills from `~/.claude/skills/`.

## Skills Overview

### Agent Safety & Alignment (3)

| Skill | Description |
|-------|-------------|
| [agent-safety](skills/agent-safety/) | Guardrails, permission models, prompt injection defense, defense-in-depth |
| [constitutional-ai](skills/constitutional-ai/) | Anthropic's CAI training -- RLAIF, self-critique, character training |
| [coding-prompts](skills/coding-prompts/) | System prompt design, project instructions, CoT for code, few-shot patterns |

### Claude / Anthropic Ecosystem (3)

| Skill | Description |
|-------|-------------|
| [claude-agent-sdk](skills/claude-agent-sdk/) | Agent SDK, custom tools, extended thinking, tool use API, sub-agents |
| [claude-code-hooks](skills/claude-code-hooks/) | Hooks system -- PreToolUse, PostToolUse, Stop, SessionStart, automation |
| [coding-prompts](skills/coding-prompts/) | CLAUDE.md, .cursorrules, copilot-instructions.md formats |

### OpenAI Ecosystem (2)

| Skill | Description |
|-------|-------------|
| [openai-agents-sdk](skills/openai-agents-sdk/) | Agents SDK -- Agent, Runner, handoffs, guardrails, tracing, MCP |
| [openai-codex](skills/openai-codex/) | Codex CLI, Responses API, sandbox modes, guardrails library |

### Model Context Protocol (3)

| Skill | Description |
|-------|-------------|
| [mcp-protocol](skills/mcp-protocol/) | MCP spec -- architecture, JSON-RPC, transports, capabilities, sampling |
| [mcp-server-dev](skills/mcp-server-dev/) | Build MCP servers in Python (FastMCP) and TypeScript |
| [mcp-ecosystem](skills/mcp-ecosystem/) | 100+ servers, client config (Claude/Cursor/Copilot/Gemini) |

### AI Coding Tools (5)

| Skill | Description |
|-------|-------------|
| [copilot-mastery](skills/copilot-mastery/) | GitHub Copilot -- agent mode, instructions, MCP, prompt files |
| [cursor-mastery](skills/cursor-mastery/) | Cursor AI -- rules (.mdc), @-mentions, Tab, Composer, Agent |
| [windsurf-mastery](skills/windsurf-mastery/) | Windsurf -- Cascade, Flows, Memories, Supercomplete |
| [aider-mastery](skills/aider-mastery/) | Aider CLI -- architect mode, git integration, repo map |
| [cline-mastery](skills/cline-mastery/) | Cline -- autonomous agent, MCP, checkpoints, browser automation |

### Multi-Agent Frameworks (4)

| Skill | Description |
|-------|-------------|
| [langchain-langgraph](skills/langchain-langgraph/) | LangChain LCEL + LangGraph state machines |
| [crewai](skills/crewai/) | CrewAI -- role-based multi-agent, sequential/hierarchical |
| [autogen-mastra](skills/autogen-mastra/) | AutoGen GroupChat + Mastra TypeScript workflows |
| [vercel-ai-sdk](skills/vercel-ai-sdk/) | Vercel AI SDK -- useChat, streamText, React/Next.js |

### Code Quality & DevOps (3)

| Skill | Description |
|-------|-------------|
| [ai-code-review](skills/ai-code-review/) | PR-Agent, CodeRabbit, Copilot review, CI integration |
| [ai-testing](skills/ai-testing/) | Qodo Cover, coverage-driven generation, test automation |
| [ai-security-scan](skills/ai-security-scan/) | Semgrep, Snyk, CodeQL, SonarQube AI features |
| [ai-refactoring-debug](skills/ai-refactoring-debug/) | OpenRewrite, AI debugging, error tracking, documentation |

## Cross-Tool Comparison

### AI Coding Assistants

| Tool | Type | Agent Mode | MCP | Rules File | Open Source |
|------|------|-----------|-----|------------|-------------|
| GitHub Copilot | IDE plugin | Yes | Yes | `.github/copilot-instructions.md` | No |
| Cursor | IDE (VS Code fork) | Yes | Yes | `.cursor/rules/*.mdc` | No |
| Windsurf | IDE (VS Code fork) | Yes (Cascade) | No | `.windsurfrules` | No |
| Aider | CLI | Architect mode | No | `CONVENTIONS.md` | Yes |
| Cline | VS Code ext | Yes | Yes | `.clinerules` | Yes |
| Claude Code | CLI | Yes | Yes | `CLAUDE.md` | No |
| Gemini CLI | CLI | Yes | Yes | `GEMINI.md` | Yes |
| OpenAI Codex | CLI | Yes | Yes | `AGENTS.md` | No |

### Multi-Agent Frameworks

| Framework | Language | Best For |
|-----------|----------|---------|
| LangChain/LangGraph | Python | Stateful workflows, RAG |
| CrewAI | Python | Role-based team orchestration |
| AutoGen | Python | Multi-agent conversations |
| Mastra | TypeScript | Workflow automation, RAG |
| Vercel AI SDK | TypeScript | React/Next.js AI apps |
| OpenAI Agents SDK | Python | OpenAI ecosystem agents |
| Claude Agent SDK | Python/TS | Claude ecosystem agents |

## Project Structure

```
ai-coding-skills/
├── LICENSE
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.yml
│   │   ├── feature_request.yml
│   │   └── config.yml
│   └── PULL_REQUEST_TEMPLATE.md
└── skills/
    ├── agent-safety/
    ├── ai-code-review/
    ├── ai-refactoring-debug/
    ├── ai-security-scan/
    ├── ai-testing/
    ├── aider-mastery/
    ├── autogen-mastra/
    ├── claude-agent-sdk/
    ├── claude-code-hooks/
    ├── cline-mastery/
    ├── coding-prompts/
    ├── constitutional-ai/
    ├── copilot-mastery/
    ├── crewai/
    ├── cursor-mastery/
    ├── langchain-langgraph/
    ├── mcp-ecosystem/
    ├── mcp-protocol/
    ├── mcp-server-dev/
    ├── openai-agents-sdk/
    ├── openai-codex/
    ├── vercel-ai-sdk/
    └── windsurf-mastery/
```

## Contributing

Contributions are welcome! Please read our [Contributing Guide](CONTRIBUTING.md) for details on the process for submitting pull requests, the skill format, and coding standards.

## License

This project is licensed under the [MIT License](LICENSE).
