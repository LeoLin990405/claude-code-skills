<div align="center">

[![English](https://img.shields.io/badge/Language-English-2ea44f?style=for-the-badge)](README.md) &nbsp; [![中文](https://img.shields.io/badge/语言-中文-555555?style=for-the-badge)](README.zh-CN.md)

# 🧩 Claude Code Skills

**A curated collection of 65+ skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code)**

[![Skills](https://img.shields.io/badge/skills-65%2B-blue?style=for-the-badge)](.)
[![Categories](https://img.shields.io/badge/categories-9-green?style=for-the-badge)](.)
[![Submodules](https://img.shields.io/badge/submodules-9-orange?style=for-the-badge)](.)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

*Productivity · Development · Documents · Research · AI · PM · Security · Design · System*

</div>

---

## Architecture

```
~/.claude/skills/              <-- symlinked by install.sh
    obsidian-cli/    -> repo/productivity/obsidian-cli   (bundled)
    pdf/             -> repo/documents/pdf               (bundled)
    ...

claude-code-skills/            <-- this repository
├── productivity/        9 canonical installable units   Obsidian, GWS, NotebookLM
├── development/        12 canonical installable units   D3.js, R, MCP, frontend
├── documents/           7 canonical installable units   PDF, DOCX, PPTX, XLSX, MinerU
├── research/            5 canonical installable units   140+ scientific, STEM, notes, macro
├── ai-collaboration/    5 canonical installable units   Multi-AI Gateway, Agent Teams
├── product-management/ 17 canonical installable units   Lenny's Podcast PM framework
├── security/            0 direct installable units      External nested packs only
├── design/              7 canonical installable units   Canvas, themes, GIF
├── system/              5 canonical installable units   Proxy, CDP, SVN, comms, OSS
├── install.sh                      Symlink installer
├── CONTRIBUTING.md                 Contribution guide
└── LICENSE                         MIT
```

---

## 🚀 Quick Start

### Install All Skills

```bash
git clone --recurse-submodules https://github.com/LeoLin990405/claude-code-skills.git
cd claude-code-skills && ./install.sh
```

### Install One Category

```bash
./install.sh productivity    # Only productivity skills
```

### Install Canonical Surface Only

```bash
./install.sh --canonical-only
```

This keeps category toolkit routers and canonical skills, but skips legacy compatibility wrappers such as `all-plan`, provider-specific CCB shims, and `pm-*` aliases.

### Install Profiles

| Profile | Command | Includes | Skips |
|---|---|---|---|
| Default | `./install.sh` | Category toolkit routers + canonical skills + legacy compatibility wrappers | Nothing |
| Canonical only | `./install.sh --canonical-only` | Category toolkit routers + canonical skills | Legacy CCB shims, `all-plan`, and `pm-*` wrappers |

See [GOVERNANCE.md](GOVERNANCE.md) for the packaging policy behind bundled skills, submodules, compatibility wrappers, and source-repo retirement.

### Install a Single Skill

```bash
git clone --recurse-submodules https://github.com/LeoLin990405/claude-code-skills.git
ln -s "$PWD/claude-code-skills/productivity/obsidian-cli" ~/.claude/skills/obsidian-cli
```

---

## 📦 Categories

Counts below match `./install.sh --canonical-only --list`: category toolkit routers are included when present, legacy compatibility wrappers are excluded, and external nested submodule packs are not flattened into the default install surface.

| | Category | Canonical Installable Units | Highlights |
|---|---------|--------|-----------|
| 🗂️ | [Productivity](#%EF%B8%8F-productivity) | 9 | Obsidian CLI, NotebookLM, Google Workspace |
| 💻 | [Development](#-development) | 12 | D3.js, R Analytics, MCP, frontend |
| 📄 | [Documents](#-documents) | 7 | PDF, DOCX, PPTX, XLSX, MinerU |
| 🔬 | [Research](#-research) | 5 | 140+ Scientific Skills, STEM Modeling, research workflows |
| 🤖 | [AI Collaboration](#-ai-collaboration) | 5 | Multi-AI Gateway, Agent Teams |
| 📊 | [Product Management](#-product-management) | 17 | Lenny's Podcast -- 86 actionable PM skills |
| 🔒 | [Security](#-security) | 0 direct / 2 external packs | Trail of Bits (50+ skills), ffuf |
| 🎨 | [Design](#-design) | 7 | Canvas Art, Themes, GIF Creation |
| ⚙️ | [System](#%EF%B8%8F-system) | 5 | Proxy, CDP, SVN, Internal Comms |

---

Category roots also expose toolkit router `SKILL.md` files migrated from the former `claude-skills` umbrella repo:

- `ai-collaboration/` -> coordination toolkit
- `productivity/` -> knowledge toolkit
- `development/` -> developer toolkit
- `documents/` -> document toolkit
- `design/` -> design toolkit
- `product-management/` -> PM toolkit

Compatibility wrappers are still kept in-repo for legacy installs. If you want the smallest canonical install surface, use `./install.sh --canonical-only`.

---

### 🗂️ Productivity

| Skill | Description | Type |
|-------|-------------|------|
| **[obsidian-cli](productivity/obsidian-cli)** | Obsidian vault CLI -- 80+ commands for search, tags, properties, links | `bundled` |
| **[obsidian-markdown](productivity/obsidian-markdown)** | Obsidian Flavored Markdown -- wikilinks, callouts, embeds | `bundled` |
| **[obsidian-bases](productivity/obsidian-bases)** | Obsidian Bases -- database views, filters, formulas | `bundled` |
| **[json-canvas](productivity/json-canvas)** | JSON Canvas files -- nodes, edges, mind maps | `bundled` |
| **[gws-workspace](productivity/gws-workspace)** | Google Workspace CLI -- Drive, Gmail, Sheets, Calendar | `bundled` |
| **[knowledge-hub](productivity/knowledge-hub)** | NotebookLM + Obsidian + PDF pipeline orchestration | `bundled` |
| **[notebooklm](productivity/notebooklm)** | NotebookLM API -- notebooks, sources, podcasts | `bundled` |
| **[daily-update-checker](productivity/daily-update-checker)** | Auto-check CLI tool updates (Homebrew, npm, pip) | `bundled` |

### 💻 Development

| Skill | Description | Type |
|-------|-------------|------|
| **[playwright-skill](development/playwright-skill)** | Browser automation and testing with Playwright | external nested pack |
| **[claude-d3js-skill](development/claude-d3js-skill)** | D3.js interactive data visualizations | [![Submodule](https://img.shields.io/badge/↗-submodule-blue)](https://github.com/chrisvoncsefalvay/claude-d3js-skill) |
| **[ios-simulator-skill](development/ios-simulator-skill)** | iOS app testing and automation | external nested pack |
| **[github-repo-design](development/github-repo-design)** | GitHub repo design and README best practices | `bundled` |
| **[r-analytics](development/r-analytics)** | R language data analysis and visualization | [![Submodule](https://img.shields.io/badge/↗-submodule-blue)](https://github.com/LeoLin990405/r-analytics-skill) |
| **[frontend-design](development/frontend-design)** | Production-grade frontend with high design quality | `bundled` |
| **[webapp-testing](development/webapp-testing)** | Web app testing with Playwright | `bundled` |
| **[web-artifacts-builder](development/web-artifacts-builder)** | React + Tailwind + shadcn/ui artifacts | `bundled` |
| **[mcp-builder](development/mcp-builder)** | Build MCP servers for LLM tool integration | `bundled` |
| **[skill-creator](development/skill-creator)** | Guide for creating new Claude Code skills | `bundled` |
| **[algorithmic-art](development/algorithmic-art)** | Algorithmic art generation | `bundled` |
| **[doris-query](development/doris-query)** | Doris data warehouse read-only queries | `bundled` |
| **[sql2sh](development/sql2sh)** | SQL to Doris ETL shell scripts | `bundled` |

### 📄 Documents

| Skill | Description | Type |
|-------|-------------|------|
| **[pdf](documents/pdf)** | PDF manipulation -- extract, create, merge, forms | `bundled` |
| **[docx](documents/docx)** | Word documents -- tracked changes, comments | `bundled` |
| **[pptx](documents/pptx)** | PowerPoint presentations | `bundled` |
| **[xlsx](documents/xlsx)** | Excel spreadsheets -- formulas, charts | `bundled` |
| **[doc-coauthoring](documents/doc-coauthoring)** | Structured document co-authoring workflow | `bundled` |
| **[mineru](documents/mineru)** | PDF/DOC/PPT to Markdown via MinerU API | [![Submodule](https://img.shields.io/badge/↗-submodule-blue)](https://github.com/LeoLin990405/mineru-skill) |

### 🔬 Research

| Skill | Description | Type |
|-------|-------------|------|
| **[claude-scientific-skills](research/claude-scientific-skills)** | 140+ scientific skills for data, bio, chem, physics | `bundled` |
| **[stem-modeling](research/stem-modeling)** | STEM academic modeling with multi-AI collaboration | `bundled` |
| **[history-note-processor](research/history-note-processor)** | Historical reading notes (4-step methodology) | `bundled` |
| **[blog-writer](research/blog-writer)** | Jekyll blog posts -- bilingual, SVG diagrams | `bundled` |
| **[macro-research-ccb](research/macro-research-ccb)** | Distributed macro research for A-shares | `bundled` |

### 🤖 AI Collaboration

| Skill | Description | Type |
|-------|-------------|------|
| **[ccb-unified](ai-collaboration/ccb-unified)** | 9-provider AI orchestration via Gateway API | `bundled` |
| **[agent-teams](ai-collaboration/agent-teams)** | Multi-session Claude Code team orchestration | `bundled` |
| **[superpowers](ai-collaboration/superpowers)** | Skill discovery and usage framework | external nested pack |
| **[anthropic-docs](ai-collaboration/anthropic-docs)** | Anthropic official docs knowledge base | `bundled` |
| **[find-skills](ai-collaboration/find-skills)** | Discover and install agent skills | `bundled` |

### 📊 Product Management

All skills derived from [Lenny's Podcast](https://www.lennysnewsletter.com/) -- 86 actionable PM skills:

| Skill | Focus Area |
|-------|-----------|
| **[lenny-skills](product-management/lenny-skills)** | 86 actionable PM skills (master index) |
| **[lenny-strategy](product-management/lenny-strategy)** | Vision, roadmap, OKRs, PRDs |
| **[lenny-growth](product-management/lenny-growth)** | PMF, growth loops, pricing, retention |
| **[lenny-hiring](product-management/lenny-hiring)** | Job descriptions, interviews, onboarding |
| **[lenny-execution](product-management/lenny-execution)** | Shipping, timelines, cross-functional |
| **[lenny-marketing](product-management/lenny-marketing)** | Positioning, storytelling, launch |
| **[lenny-sales](product-management/lenny-sales)** | Founder sales, enterprise, BD |
| **[lenny-design](product-management/lenny-design)** | Design systems, reviews, engineering |
| **[lenny-technology](product-management/lenny-technology)** | AI strategy, LLMs, tech debt |
| **[lenny-communication](product-management/lenny-communication)** | Presentations, writing, alignment |
| **[lenny-decision](product-management/lenny-decision)** | Decision processes, trade-offs |
| **[lenny-research](product-management/lenny-research)** | User interviews, surveys, usability |
| **[lenny-advanced](product-management/lenny-advanced)** | Product taste, systems thinking |
| **[lenny-career](product-management/lenny-career)** | Ideation, productivity, imposter syndrome |
| **[lenny-startup](product-management/lenny-startup)** | Fundraising, pivoting, team rituals |
| **[lenny-playbooks](product-management/lenny-playbooks)** | Curated skill combos by role |

### 🔒 Security

These external packs are kept as upstream submodules, but they do not expose root-level `SKILL.md` files at the paths below. `install.sh` therefore does not flatten them into the default skill install surface.

| Pack | Description | Type |
|-------|-------------|------|
| **[trailofbits-security](security/trailofbits-security)** | 50+ security auditing, fuzzing, and analysis skills | external nested pack |
| **[ffuf_claude_skill](security/ffuf_claude_skill)** | ffuf web fuzzing for penetration testing | external nested pack |

### 🎨 Design

| Skill | Description | Type |
|-------|-------------|------|
| **[canvas-design](design/canvas-design)** | Visual art in PNG/PDF | `bundled` |
| **[brand-guidelines](design/brand-guidelines)** | Anthropic brand colors and typography | `bundled` |
| **[theme-factory](design/theme-factory)** | 10 pre-set themes for any artifact | `bundled` |
| **[cli-demo-gif](design/cli-demo-gif)** | CLI demo GIFs via vhs | `bundled` |
| **[slack-gif-creator](design/slack-gif-creator)** | Animated GIFs optimized for Slack | `bundled` |
| **[asciinema-recorder](design/asciinema-recorder)** | Terminal session recording | `bundled` |
| **[web-asset-generator](design/web-asset-generator)** | Favicons, app icons, OG images | external nested pack |

### ⚙️ System

| Skill | Description | Type |
|-------|-------------|------|
| **[proxy-manager](system/proxy-manager)** | Proxifier + Clash Verge + Charles management | `bundled` |
| **[cdp-ai-tools](system/cdp-ai-tools)** | CDP interaction with local AI apps | `bundled` |
| **[internal-comms](system/internal-comms)** | Internal communications templates | `bundled` |
| **[svn](system/svn)** | SVN version control operations | `bundled` |
| **[oss-contribution](system/oss-contribution)** | Open source contribution etiquette | `bundled` |

---

## 🔗 Submodules

9 upstream repositories are linked as submodules. Some expose root-level skills that `install.sh` can link directly; others are nested upstream packs that remain available in-tree without being flattened into the default install surface.

| Pack | Repository | Category | Install Surface |
|-------|-----------|----------|---|
| claude-d3js-skill | [chrisvoncsefalvay/claude-d3js-skill](https://github.com/chrisvoncsefalvay/claude-d3js-skill) | Development | root skill |
| playwright-skill | [lackeyjb/playwright-skill](https://github.com/lackeyjb/playwright-skill) | Development | nested pack |
| ios-simulator-skill | [conorluddy/ios-simulator-skill](https://github.com/conorluddy/ios-simulator-skill) | Development | nested pack |
| r-analytics | [LeoLin990405/r-analytics-skill](https://github.com/LeoLin990405/r-analytics-skill) | Development | root skill |
| mineru | [LeoLin990405/mineru-skill](https://github.com/LeoLin990405/mineru-skill) | Documents | root skill |
| superpowers | [obra/superpowers](https://github.com/obra/superpowers) | AI Collaboration | nested pack |
| trailofbits-security | [trailofbits/skills](https://github.com/trailofbits/skills) | Security | nested pack |
| ffuf_claude_skill | [jthack/ffuf_claude_skill](https://github.com/jthack/ffuf_claude_skill) | Security | nested pack |
| web-asset-generator | [alonw0/web-asset-generator](https://github.com/alonw0/web-asset-generator) | Design | nested pack |

```bash
# Update all submodules
git submodule update --remote --merge

# Clone with submodules
git clone --recurse-submodules https://github.com/LeoLin990405/claude-code-skills.git
```

Submodule governance updates in this repository:

- `productivity/obsidian-cli` is vendored to remove a self-owned submodule dependency
- `documents/mineru` remains a self-owned submodule because it still has a standalone release surface: CLI script, examples, changelog, and contributing guide
- `development/r-analytics` remains a self-owned submodule because it is still treated as an independent canonical repo
- `development/github-repo-design` is vendored to remove a self-owned submodule dependency
- `research/aris` was removed from the catalog after its source repository was archived

The longer-lived decision rules now live in [GOVERNANCE.md](GOVERNANCE.md).

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for details on adding skills, reporting bugs, and submitting PRs.

## 📄 License

Original skills are released under the [MIT License](LICENSE). Submodule skills retain their original upstream licenses.


## Archived sources

`archive/ai-coding-skills/` is the former [`ai-coding-skills`](https://github.com/LeoLin990405/ai-coding-skills) repository, merged here on 2026-10-20 during the repo cleanup. Its ~23 skills are not yet part of the canonical category tree; migrate the ones you still want into `development/` (or a new category) before deleting this archive.
