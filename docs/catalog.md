# Skill catalog

This page is the long-form inventory behind the category summary in the
[README](../README.md). Counts follow the same rule as `install.sh`: a directory is an
installable skill only if it contains a `SKILL.md`; category-root `SKILL.md` files count as
toolkit routers; `--canonical-only` excludes legacy compatibility wrappers.

## Counts

| Category | Canonical units | Default profile | Toolkit router |
|---|---|---|---|
| Productivity | 9 | 9 | yes |
| Development | 12 | 12 | yes |
| Documents | 7 | 7 | yes |
| Research | 5 | 5 | no |
| AI Collaboration | 5 | 18 | yes |
| Product Management | 17 | 26 | yes |
| Security | 0 | 0 | no |
| Design | 7 | 7 | yes |
| System | 5 | 5 | no |
| **Total** | **67** | **89** | 6 |

The canonical total counts three root-level submodule skills (`development/r-analytics`,
`development/claude-d3js-skill`, `documents/mineru`) that are only present after
`git submodule update --init --recursive`. In a fresh clone with empty submodule directories,
`./install.sh --canonical-only --list` reports 64.

Per-category tables list every skill directory described by the original catalog, including nested
external packs; nested packs are shown for reference but do not count as installable units.

Installable-unit rules, submodule retention criteria, compatibility-wrapper policy, and the
source-repo retirement checklist are defined in [`GOVERNANCE.md`](../GOVERNANCE.md).

## Productivity

| Skill | Description | Type |
|---|---|---|
| **[obsidian-cli](../productivity/obsidian-cli)** | Obsidian vault CLI -- 80+ commands for search, tags, properties, links | `bundled` |
| **[obsidian-markdown](../productivity/obsidian-markdown)** | Obsidian Flavored Markdown -- wikilinks, callouts, embeds | `bundled` |
| **[obsidian-bases](../productivity/obsidian-bases)** | Obsidian Bases -- database views, filters, formulas | `bundled` |
| **[json-canvas](../productivity/json-canvas)** | JSON Canvas files -- nodes, edges, mind maps | `bundled` |
| **[gws-workspace](../productivity/gws-workspace)** | Google Workspace CLI -- Drive, Gmail, Sheets, Calendar | `bundled` |
| **[knowledge-hub](../productivity/knowledge-hub)** | NotebookLM + Obsidian + PDF pipeline orchestration | `bundled` |
| **[notebooklm](../productivity/notebooklm)** | NotebookLM API -- notebooks, sources, podcasts | `bundled` |
| **[daily-update-checker](../productivity/daily-update-checker)** | Auto-check CLI tool updates (Homebrew, npm, pip) | `bundled` |

## Development

| Skill | Description | Type |
|---|---|---|
| **[playwright-skill](../development/playwright-skill)** | Browser automation and testing with Playwright | external nested pack |
| **[claude-d3js-skill](../development/claude-d3js-skill)** | D3.js interactive data visualizations | [submodule](https://github.com/chrisvoncsefalvay/claude-d3js-skill) |
| **[ios-simulator-skill](../development/ios-simulator-skill)** | iOS app testing and automation | external nested pack |
| **[github-repo-design](../development/github-repo-design)** | GitHub repo design and README best practices | `bundled` |
| **[r-analytics](../development/r-analytics)** | R language data analysis and visualization | [submodule](https://github.com/LeoLin990405/r-analytics-skill) |
| **[frontend-design](../development/frontend-design)** | Production-grade frontend with high design quality | `bundled` |
| **[webapp-testing](../development/webapp-testing)** | Web app testing with Playwright | `bundled` |
| **[web-artifacts-builder](../development/web-artifacts-builder)** | React + Tailwind + shadcn/ui artifacts | `bundled` |
| **[mcp-builder](../development/mcp-builder)** | Build MCP servers for LLM tool integration | `bundled` |
| **[skill-creator](../development/skill-creator)** | Guide for creating new Claude Code skills | `bundled` |
| **[algorithmic-art](../development/algorithmic-art)** | Algorithmic art generation | `bundled` |
| **[doris-query](../development/doris-query)** | Doris data warehouse read-only queries | `bundled` |
| **[sql2sh](../development/sql2sh)** | SQL to Doris ETL shell scripts | `bundled` |

## Documents

| Skill | Description | Type |
|---|---|---|
| **[pdf](../documents/pdf)** | PDF manipulation -- extract, create, merge, forms | `bundled` |
| **[docx](../documents/docx)** | Word documents -- tracked changes, comments | `bundled` |
| **[pptx](../documents/pptx)** | PowerPoint presentations | `bundled` |
| **[xlsx](../documents/xlsx)** | Excel spreadsheets -- formulas, charts | `bundled` |
| **[doc-coauthoring](../documents/doc-coauthoring)** | Structured document co-authoring workflow | `bundled` |
| **[mineru](../documents/mineru)** | PDF/DOC/PPT to Markdown via MinerU API | [submodule](https://github.com/LeoLin990405/mineru-skill) |

The four document-format skills (`docx`, `pdf`, `pptx`, `xlsx`) carry Anthropic's own
`LICENSE.txt` terms; the other document skills are MIT-licensed with the rest of this
repository.

## Research

| Skill | Description | Type |
|---|---|---|
| **[claude-scientific-skills](../research/claude-scientific-skills)** | 140+ scientific skills for data, bio, chem, physics | `bundled` |
| **[stem-modeling](../research/stem-modeling)** | STEM academic modeling with multi-AI collaboration | `bundled` |
| **[history-note-processor](../research/history-note-processor)** | Historical reading notes (4-step methodology) | `bundled` |
| **[blog-writer](../research/blog-writer)** | Jekyll blog posts -- bilingual, SVG diagrams | `bundled` |
| **[macro-research-ccb](../research/macro-research-ccb)** | Distributed macro research for A-shares | `bundled` |

`research/claude-scientific-skills` bundles 140 nested skill directories under
`scientific-skills/`; they are part of one root skill, so the category counts it as one
installable unit.

## AI Collaboration

| Skill | Description | Type |
|---|---|---|
| **[ccb-unified](../ai-collaboration/ccb-unified)** | 9-provider AI orchestration via Gateway API | `bundled` |
| **[agent-teams](../ai-collaboration/agent-teams)** | Multi-session Claude Code team orchestration | `bundled` |
| **[superpowers](../ai-collaboration/superpowers)** | Skill discovery and usage framework | external nested pack |
| **[anthropic-docs](../ai-collaboration/anthropic-docs)** | Anthropic official docs knowledge base | `bundled` |
| **[find-skills](../ai-collaboration/find-skills)** | Discover and install agent skills | `bundled` |

## Product Management

All skills derived from [Lenny's Podcast](https://www.lennysnewsletter.com/) -- 86 actionable
PM skills.

| Skill | Focus area |
|---|---|
| **[lenny-skills](../product-management/lenny-skills)** | 86 actionable PM skills (master index) |
| **[lenny-strategy](../product-management/lenny-strategy)** | Vision, roadmap, OKRs, PRDs |
| **[lenny-growth](../product-management/lenny-growth)** | PMF, growth loops, pricing, retention |
| **[lenny-hiring](../product-management/lenny-hiring)** | Job descriptions, interviews, onboarding |
| **[lenny-execution](../product-management/lenny-execution)** | Shipping, timelines, cross-functional |
| **[lenny-marketing](../product-management/lenny-marketing)** | Positioning, storytelling, launch |
| **[lenny-sales](../product-management/lenny-sales)** | Founder sales, enterprise, BD |
| **[lenny-design](../product-management/lenny-design)** | Design systems, reviews, engineering |
| **[lenny-technology](../product-management/lenny-technology)** | AI strategy, LLMs, tech debt |
| **[lenny-communication](../product-management/lenny-communication)** | Presentations, writing, alignment |
| **[lenny-decision](../product-management/lenny-decision)** | Decision processes, trade-offs |
| **[lenny-research](../product-management/lenny-research)** | User interviews, surveys, usability |
| **[lenny-advanced](../product-management/lenny-advanced)** | Product taste, systems thinking |
| **[lenny-career](../product-management/lenny-career)** | Ideation, productivity, imposter syndrome |
| **[lenny-startup](../product-management/lenny-startup)** | Fundraising, pivoting, team rituals |
| **[lenny-playbooks](../product-management/lenny-playbooks)** | Curated skill combos by role |

## Security

The two security packs are upstream submodules without root-level `SKILL.md` files, so
`install.sh` does not link them and the canonical count for this category is 0.

| Pack | Description | Type |
|---|---|---|
| **[trailofbits-security](../security/trailofbits-security)** | 50+ security auditing, fuzzing, and analysis skills | external nested pack |
| **[ffuf_claude_skill](../security/ffuf_claude_skill)** | ffuf web fuzzing for penetration testing | external nested pack |

## Design

| Skill | Description | Type |
|---|---|---|
| **[canvas-design](../design/canvas-design)** | Visual art in PNG/PDF | `bundled` |
| **[brand-guidelines](../design/brand-guidelines)** | Anthropic brand colors and typography | `bundled` |
| **[theme-factory](../design/theme-factory)** | 10 pre-set themes for any artifact | `bundled` |
| **[cli-demo-gif](../design/cli-demo-gif)** | CLI demo GIFs via vhs | `bundled` |
| **[slack-gif-creator](../design/slack-gif-creator)** | Animated GIFs optimized for Slack | `bundled` |
| **[asciinema-recorder](../design/asciinema-recorder)** | Terminal session recording | `bundled` |
| **[web-asset-generator](../design/web-asset-generator)** | Favicons, app icons, OG images | external nested pack |

## System

| Skill | Description | Type |
|---|---|---|
| **[proxy-manager](../system/proxy-manager)** | Proxifier + Clash Verge + Charles management | `bundled` |
| **[cdp-ai-tools](../system/cdp-ai-tools)** | CDP interaction with local AI apps | `bundled` |
| **[internal-comms](../system/internal-comms)** | Internal communications templates | `bundled` |
| **[svn](../system/svn)** | SVN version control operations | `bundled` |
| **[oss-contribution](../system/oss-contribution)** | Open source contribution etiquette | `bundled` |

## Compatibility wrappers

The default profile also installs 22 legacy entry points that `--canonical-only` skips.
They stay in the repository for existing installs and are not the preferred surface for new
ones.

| Category | Wrappers |
|---|---|
| AI Collaboration | `all-plan`, `ask`, `cask`, `ccb-launcher`, `dask`, `dskask`, `gask`, `iask`, `kask`, `oask`, `pend`, `ping`, `qask` |
| Product Management | `pm-analytics`, `pm-communication`, `pm-discovery`, `pm-execution`, `pm-growth`, `pm-leadership`, `pm-playbooks`, `pm-strategy`, `pm-team` |

## Archived skills

[`archive/ai-coding-skills/`](../archive/ai-coding-skills/README.md) holds the former
[`LeoLin990405/ai-coding-skills`](https://github.com/LeoLin990405/ai-coding-skills) repository: 23
skills covering agent safety, AI coding tools, MCP, multi-agent frameworks, and code quality. The
archive is not part of the install surface.
