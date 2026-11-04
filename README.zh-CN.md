<div align="center">

<img src="docs/assets/banner.svg" alt="Claude Code Skills banner" width="100%">

# Claude Code Skills

**按分类组织的 Claude Code 可安装技能合集。**

9 个分类 · 67 个规范可装单元 · 软链安装器 · 9 个 git submodule · 原创技能 MIT

**简体中文** · [**English**](README.md)

<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-yellow?style=flat-square" alt="MIT License"></a>
<a href="docs/catalog.md"><img src="https://img.shields.io/badge/skills-65%2B-0EA5E9?style=flat-square" alt="65+ skills"></a>
<a href="docs/catalog.md#counts"><img src="https://img.shields.io/badge/categories-9-8B5CF6?style=flat-square" alt="9 categories"></a>
<a href="#-子模块"><img src="https://img.shields.io/badge/submodules-9-F59E0B?style=flat-square" alt="9 submodules"></a>
<a href="install.sh"><img src="https://img.shields.io/badge/installer-bash-22C55E?style=flat-square" alt="Bash installer"></a>

</div>

> [!NOTE]
> **当前状态。** 本仓库是技能的目录树、安装器与治理层；每个技能都是一个 `SKILL.md` 包，可附带
> scripts、templates 与 references。打包决策见 [`GOVERNANCE.md`](GOVERNANCE.md)，已退役的
> [`ai-coding-skills`](https://github.com/LeoLin990405/ai-coding-skills) 仓保存在
> [`archive/ai-coding-skills/`](archive/ai-coding-skills/README.md)。

## ✨ 特性

- **九个分类。** 技能按用途分为 `productivity`、`development`、`documents`、`research`、
  `ai-collaboration`、`product-management`、`security`、`design` 与 `system`。
- **软链安装。** `./install.sh` 把每个包含 `SKILL.md` 的目录软链到 `~/.claude/skills`；
  技能文件仍留在 clone 内，不做复制。
- **两档安装配置。** 默认档安装全部可装单元（含 22 个兼容 wrapper）；`--canonical-only`
  跳过这些 wrapper，只保留最小规范表面。
- **分类路由器。** 六个分类根目录各带一个 toolkit `SKILL.md`，把用户意图映射到具体技能及其模板。
- **Submodule 跟踪。** 9 个仓库以 git submodule 跟踪，技能保留各自的发布历史与许可证。
- **技能自包含。** 每个技能的指令与支撑文件都放在同一目录内，安装技能不需要共享运行时。
- **安装卫生。** 目标路径已是真实目录时直接跳过；指向本仓库但已失效的软链会在下次运行时清理。
- **治理入仓。** [`GOVERNANCE.md`](GOVERNANCE.md) 定义可装单元判定、submodule 保留标准、
  兼容 wrapper 策略与源仓退役清单。
- **保留归档。** `archive/ai-coding-skills/` 保存原 `ai-coding-skills` 仓的 23 个技能，
  它们不进入安装表面。
- **无构建步骤。** 仓库没有构建或编译步骤，安装只需要 `git` 与 `bash`。

## 🧠 架构

```mermaid
flowchart LR
    subgraph repo["claude-code-skills"]
        Routers["分类路由器\n6 x SKILL.md"]
        Bundled["内置技能\nSKILL.md + scripts + templates"]
        Submodules["上游 submodule\n9 个仓库"]
        Archive["archive/ai-coding-skills\n不参与安装"]
    end

    Installer["install.sh"]
    Links["~/.claude/skills\n软链"]
    Claude["Claude Code"]

    Routers --> Installer
    Bundled --> Installer
    Submodules --> Installer
    Installer -->|ln -s| Links
    Links --> Claude
```

`install.sh` 遍历每个分类目录，统计含 `SKILL.md` 的目录，然后把分类路由器与这些技能软链到
`~/.claude/skills`。`--canonical-only` 会在链接前按 `is_compat_skill` 中的 wrapper 列表过滤。
`SKILL.md` 位于子目录中的 submodule 包会保留在树内，但不会被展平进安装表面。Claude Code 从
`~/.claude/skills` 读取这些被链接的目录。

完整的分技能表格与兼容 wrapper 清单在 [`docs/catalog.md`](docs/catalog.md)（英文）。

## 🚀 快速开始

**要求：** [Claude Code](https://docs.anthropic.com/en/docs/claude-code)、`git`、`bash`；初始化
9 个 submodule 需要网络。安装器会把软链写入 `~/.claude/skills`。

```sh
git clone --recurse-submodules https://github.com/LeoLin990405/claude-code-skills.git
cd claude-code-skills
./install.sh
```

只装某一类，或跳过旧兼容 wrapper：

```sh
./install.sh productivity              # 只装生产力类
./install.sh --canonical-only          # 最小规范安装表面
./install.sh --list                    # 各类数量与未初始化 submodule
./install.sh --help
```

不用安装器、只链一个技能：

```sh
git clone --recurse-submodules https://github.com/LeoLin990405/claude-code-skills.git
ln -s "$PWD/claude-code-skills/productivity/obsidian-cli" ~/.claude/skills/obsidian-cli
```

拉取后更新 submodule：

```sh
git submodule update --remote --merge
```

> [!TIP]
> `./install.sh --list` 会打印各类技能数量，并在 submodule 未初始化时给出提示。新安装推荐
> `--canonical-only`；默认档主要为向后兼容而保留。

## 🗂️ 分类

下列数量对应 `./install.sh --canonical-only --list`：含 toolkit 路由器，不含旧兼容 wrapper，
外部嵌套包不展平进默认安装表面。

| | 类别 | 规范可装单元 | 亮点 |
|---|---|---|---|
| 🗂️ | [生产力](docs/catalog.md#productivity) | 9 | Obsidian CLI、NotebookLM、Google Workspace |
| 💻 | [开发](docs/catalog.md#development) | 12 | D3.js、R 分析、MCP、前端 |
| 📄 | [文档](docs/catalog.md#documents) | 7 | PDF、DOCX、PPTX、XLSX、MinerU |
| 🔬 | [研究](docs/catalog.md#research) | 5 | 140+ 科学技能、STEM 建模、研究流程 |
| 🤖 | [AI 协作](docs/catalog.md#ai-collaboration) | 5 | 多 AI 网关、Agent 团队 |
| 📊 | [产品管理](docs/catalog.md#product-management) | 17 | Lenny's Podcast——86 个可执行 PM 技能 |
| 🔒 | [安全](docs/catalog.md#security) | 0 直装 / 2 外部包 | Trail of Bits（50+ 技能）、ffuf |
| 🎨 | [设计](docs/catalog.md#design) | 7 | Canvas 艺术、主题、GIF |
| ⚙️ | [系统](docs/catalog.md#system) | 5 | 代理、CDP、SVN、内部通讯 |

六个分类根目录还暴露从旧 `claude-skills` 伞仓迁来的 toolkit 路由器 `SKILL.md`：
`ai-collaboration/`（协调）、`productivity/`（知识）、`development/`（开发）、
`documents/`（文档）、`design/`（设计）、`product-management/`（PM）。旧兼容 wrapper 仍留仓内
供旧装法使用；完整清单见 [`docs/catalog.md`](docs/catalog.md#compatibility-wrappers)。

## 🔗 子模块

9 个仓库以 submodule 链接。多数是上游包；`r-analytics` 与 `mineru` 是仍独立维护的自有技能。
部分在根级暴露技能，可被 `install.sh` 直接软链；其余是嵌套包，保留在树内但不展平进安装表面。

| 包 | 仓库 | 类别 | 安装表面 |
|---|---|---|---|
| claude-d3js-skill | [chrisvoncsefalvay/claude-d3js-skill](https://github.com/chrisvoncsefalvay/claude-d3js-skill) | Development | 根级技能 |
| playwright-skill | [lackeyjb/playwright-skill](https://github.com/lackeyjb/playwright-skill) | Development | 嵌套包 |
| ios-simulator-skill | [conorluddy/ios-simulator-skill](https://github.com/conorluddy/ios-simulator-skill) | Development | 嵌套包 |
| r-analytics | [LeoLin990405/r-analytics-skill](https://github.com/LeoLin990405/r-analytics-skill) | Development | 根级技能 |
| mineru | [LeoLin990405/mineru-skill](https://github.com/LeoLin990405/mineru-skill) | Documents | 根级技能 |
| superpowers | [obra/superpowers](https://github.com/obra/superpowers) | AI Collaboration | 嵌套包 |
| trailofbits-security | [trailofbits/skills](https://github.com/trailofbits/skills) | Security | 嵌套包 |
| ffuf_claude_skill | [jthack/ffuf_claude_skill](https://github.com/jthack/ffuf_claude_skill) | Security | 嵌套包 |
| web-asset-generator | [alonw0/web-asset-generator](https://github.com/alonw0/web-asset-generator) | Design | 嵌套包 |

本仓库的 submodule 治理变更：

- `productivity/obsidian-cli` 已 vendored，移除一个自有 submodule 依赖。
- `documents/mineru` 仍保留为自有 submodule，因为它还有独立发布表面：CLI 脚本、示例、
  changelog 与贡献指南。
- `development/r-analytics` 仍保留为自有 submodule，因为它仍被当作独立 canonical 仓维护。
- `development/github-repo-design` 已 vendored，移除一个自有 submodule 依赖。
- `research/aris` 在源仓归档后已从目录中移除。

## 📁 仓库结构

| 路径 | 内容 |
|---|---|
| `productivity/` | Obsidian、Google Workspace、NotebookLM 与知识采集类技能 |
| `development/` | 前端、MCP、技能编写、数据库与测试类技能 |
| `documents/` | PDF、DOCX、PPTX、XLSX 与 MinerU 转换类技能 |
| `research/` | 科学技能、STEM 建模、历史笔记、博客写作、宏观研究 |
| `ai-collaboration/` | 多 AI 网关、Agent 团队、文档检索、技能发现 |
| `product-management/` | 源自 Lenny's Podcast 的 PM 技能与旧 `pm-*` wrapper |
| `security/`、`design/`、`system/` | 安全包、视觉资产与宿主工具类技能 |
| `docs/` | Banner 资源与完整[技能目录](docs/catalog.md) |
| `archive/` | 原 `ai-coding-skills` 仓，作为历史来源保留 |
| `install.sh` | 支持分类、安装档位与列表模式的软链安装器 |
| `GOVERNANCE.md`、`CONTRIBUTING.md` | 打包规则与贡献指南 |

## 🛠️ 开发

仓库没有构建步骤，也没有仓库级 CI 工作流或自动化测试套件；安装器是唯一的可执行入口。
链接前先检查安装表面：

```sh
./install.sh --list
./install.sh --canonical-only --list
```

如果不想动真实的 Claude 目录，可以把 `HOME` 指向临时目录来试跑安装器：

```sh
HOME=$(mktemp -d) ./install.sh --canonical-only
```

新增技能请遵循 [`CONTRIBUTING.md`](CONTRIBUTING.md) 与 [`GOVERNANCE.md`](GOVERNANCE.md)：

1. 创建 `<category>/<skill-name>/SKILL.md`，frontmatter 包含 `name`、`description`、`triggers`；
2. 模板、脚本与 references 都放在该技能目录内；
3. 在 [`docs/catalog.md`](docs/catalog.md) 中补上技能行；
4. 用 `./install.sh <category>` 本地安装，并在 Claude Code 中测试；
5. 使用仓库模板提交 PR。

## 🧭 范围与限制

本仓库负责打包和安装技能，不负责运行、托管或验证技能。

- **软链而非复制。** 删除或移动 clone 会让 `~/.claude/skills` 中留下失效软链；下次运行
  `install.sh` 时会清理指向本仓库且已无法解析的链接。
- **已有目录会被跳过。** 若 `~/.claude/skills/<name>` 已是真实目录，安装器不会合并或覆盖，
  而是原样保留。
- **嵌套包不展平。** 6 个 submodule 是嵌套包，因此 `security/` 的直装单元为 0，两个包需按
  上游目录结构使用。
- **submodule 状态影响计数。** 未执行 `git submodule update --init --recursive` 时，3 个根级
  submodule 技能缺失，`--canonical-only --list` 报告 64 而非 67。
- **不管理单个技能的依赖。** 调用外部服务或 API 的技能会在各自 `SKILL.md` 中说明依赖；
  安装器不安装任何软件包。
- **无自动化验证。** 仓库级没有 CI 工作流或测试套件，技能行为与许可合规由贡献者自行检查。
- **许可混合。** 仓库原创技能为 MIT，但内置技能与 submodule 技能保留各自条款；再分发前请先看
  下面的许可表。

## 🤝 参与贡献

欢迎 Issue 与 PR。新增 submodule、vendor 源仓或修改安装表面行为之前，请先读
[`CONTRIBUTING.md`](CONTRIBUTING.md) 与 [`GOVERNANCE.md`](GOVERNANCE.md)。

PR 模板要求填写技能名、分类与类型（`bundled` / `submodule`），并确认目录内有 frontmatter
合法的 `SKILL.md`，且已用 `./install.sh` 本地验证。每个技能只做一件事，不要混入无关改动。

如果这个合集对你有帮助，欢迎点个 ⭐。

## 📄 许可证与署名

本仓库自有代码与原创技能以 [MIT License](LICENSE) 发布，版权归 © 2025 LeoLin990405。
仓库没有单独的 `NOTICE` 文件；第三方条款保留在各技能目录内。

| 范围 | 条款 |
|---|---|
| 原创技能、`install.sh`、文档 | MIT（[`LICENSE`](LICENSE)） |
| `documents/docx`、`documents/pdf`、`documents/pptx`、`documents/xlsx` | 各技能 `LICENSE.txt` 中的 Anthropic 条款 |
| `design/`、`development/`、`system/` 下 11 个内置技能 | 各技能 Apache-2.0 `LICENSE.txt` |
| `research/claude-scientific-skills` | MIT，版权 © 2025 K-Dense Inc.（[`LICENSE.md`](research/claude-scientific-skills/LICENSE.md)） |
| 9 个 submodule | 各自上游许可证，由对应仓库保留 |
| `archive/ai-coding-skills` | MIT，版权 © 2026 LeoLin990405 |

署名：产品管理技能源自 [Lenny's Podcast](https://www.lennysnewsletter.com/)；科学技能来自
[K-Dense](https://k-dense.ai)；`documents/` 下四个文档格式技能与部分设计/开发技能带有
Anthropic 条款。submodule 仓库与链接见[子模块表](#-子模块)。

## ⭐ Star 历史

<div align="center">

<a href="https://star-history.com/#LeoLin990405/claude-code-skills&Date">
  <img src="https://api.star-history.com/svg?repos=LeoLin990405/claude-code-skills&type=Date" alt="Star history" width="640">
</a>

</div>
