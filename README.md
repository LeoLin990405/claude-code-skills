# AI Coding Skills

> 23 modular skills for AI-powered software development — agent safety, coding tools, frameworks, and best practices.

Each skill is a self-contained `SKILL.md` file following the [Claude Code skill format](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/skills), compatible with Claude Code, and usable as reference documentation for any AI coding workflow.

## Quick Start

```bash
# Clone to your Claude Code skills directory
git clone https://github.com/LeoLin990405/ai-coding-skills.git ~/.claude/skills/ai-coding-skills

# Or clone individual skills
cd ~/.claude/skills
git clone --depth 1 https://github.com/LeoLin990405/ai-coding-skills.git
```

## Skills Index

### Agent Safety & Alignment (3)

| Skill | Description |
|-------|-------------|
| [agent-safety](skills/agent-safety/) | Guardrails, permission models, prompt injection defense, defense-in-depth |
| [constitutional-ai](skills/constitutional-ai/) | Anthropic's CAI training — RLAIF, self-critique, character training |
| [coding-prompts](skills/coding-prompts/) | System prompt design, project instructions, CoT for code, few-shot patterns |

### Claude / Anthropic Ecosystem (3)

| Skill | Description |
|-------|-------------|
| [claude-agent-sdk](skills/claude-agent-sdk/) | Agent SDK, custom tools, extended thinking, tool use API, sub-agents |
| [claude-code-hooks](skills/claude-code-hooks/) | Hooks system — PreToolUse, PostToolUse, Stop, SessionStart, automation |
| [coding-prompts](skills/coding-prompts/) | CLAUDE.md, .cursorrules, copilot-instructions.md formats |

### OpenAI Ecosystem (2)

| Skill | Description |
|-------|-------------|
| [openai-agents-sdk](skills/openai-agents-sdk/) | Agents SDK — Agent, Runner, handoffs, guardrails, tracing, MCP |
| [openai-codex](skills/openai-codex/) | Codex CLI, Responses API, sandbox modes, guardrails library |

### Model Context Protocol (3)

| Skill | Description |
|-------|-------------|
| [mcp-protocol](skills/mcp-protocol/) | MCP spec — architecture, JSON-RPC, transports, capabilities, sampling |
| [mcp-server-dev](skills/mcp-server-dev/) | Build MCP servers in Python (FastMCP) and TypeScript |
| [mcp-ecosystem](skills/mcp-ecosystem/) | 100+ servers, client config (Claude/Cursor/Copilot/Gemini) |

### AI Coding Tools (5)

| Skill | Description |
|-------|-------------|
| [copilot-mastery](skills/copilot-mastery/) | GitHub Copilot — agent mode, instructions, MCP, prompt files |
| [cursor-mastery](skills/cursor-mastery/) | Cursor AI — rules (.mdc), @-mentions, Tab, Composer, Agent |
| [windsurf-mastery](skills/windsurf-mastery/) | Windsurf — Cascade, Flows, Memories, Supercomplete |
| [aider-mastery](skills/aider-mastery/) | Aider CLI — architect mode, git integration, repo map |
| [cline-mastery](skills/cline-mastery/) | Cline — autonomous agent, MCP, checkpoints, browser automation |

### Multi-Agent Frameworks (4)

| Skill | Description |
|-------|-------------|
| [langchain-langgraph](skills/langchain-langgraph/) | LangChain LCEL + LangGraph state machines |
| [crewai](skills/crewai/) | CrewAI — role-based multi-agent, sequential/hierarchical |
| [autogen-mastra](skills/autogen-mastra/) | AutoGen GroupChat + Mastra TypeScript workflows |
| [vercel-ai-sdk](skills/vercel-ai-sdk/) | Vercel AI SDK — useChat, streamText, React/Next.js |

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

## Contributing

PRs welcome! Each skill should follow the SKILL.md format:

```yaml
---
name: skill-name
description: Brief description for skill discovery
triggers:
  - keyword1
  - keyword2
---

# Skill Title

Content here...
```

## License

MIT
