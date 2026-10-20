# Contributing to AI Coding Skills

Thank you for your interest in contributing! This guide explains how to add or improve skills in this repository.

## How to Contribute

### 1. Fork and Clone

```bash
git clone https://github.com/<your-username>/ai-coding-skills.git
cd ai-coding-skills
```

### 2. Create a Branch

```bash
git checkout -b feat/my-new-skill
```

### 3. Add or Update a Skill

Each skill lives in its own directory under `skills/` and must contain a `SKILL.md` file.

### 4. Submit a Pull Request

Push your branch and open a PR against `main`. Fill out the pull request template and describe your changes.

## Skill Format

Every `SKILL.md` must start with YAML frontmatter:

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

### Naming Conventions

- **Directory name**: lowercase, hyphen-separated (e.g., `mcp-server-dev`)
- **Skill name**: must match the directory name
- **Triggers**: 2-5 keywords that help AI tools discover the skill

### Content Guidelines

- Each skill should be **self-contained** -- a reader should not need external context.
- Include **practical examples** with code snippets where possible.
- Keep language clear and concise.
- Use markdown headings (`##`, `###`) to organize sections.
- Prefer tables for comparisons and structured data.

## Categories

When adding a new skill, place it in one of the existing categories or propose a new one:

| Category | Examples |
|----------|---------|
| Agent Safety & Alignment | agent-safety, constitutional-ai |
| Claude / Anthropic Ecosystem | claude-agent-sdk, claude-code-hooks |
| OpenAI Ecosystem | openai-agents-sdk, openai-codex |
| Model Context Protocol | mcp-protocol, mcp-server-dev |
| AI Coding Tools | copilot-mastery, cursor-mastery |
| Multi-Agent Frameworks | langchain-langgraph, crewai |
| Code Quality & DevOps | ai-code-review, ai-testing |

## Code of Conduct

Be respectful, constructive, and welcoming. We follow the [Contributor Covenant](https://www.contributor-covenant.org/) code of conduct.

## Questions?

Open an [issue](https://github.com/LeoLin990405/ai-coding-skills/issues) if you have questions or suggestions.
