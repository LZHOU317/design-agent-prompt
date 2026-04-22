# design-agent-prompt

> A meta-skill for designing AI Agent system prompts — distilled from reverse-engineering 10+ production agents (Cursor, Cline, Devin, Claude Code, v0, Lovable, MultiOn, Dia, Cluely, and more).
>
> 一个用于设计 AI Agent system prompt 的元级 Skill，从 10+ 生产级 Agent 的逆向工程中提炼而来。

[中文](#中文) · [English](#english)

---

## English

### What it is

When you're writing a new Agent, refactoring an existing system prompt, or stuck on "how strict should my rules be," this skill walks you through a structured design process:

1. **Classify** the Agent into one of 8 archetypes (coding / research / chat / UI-gen / browser / writing / screen / domain-expert)
2. **Pick** the matching skeleton
3. **Design** 5 core dimensions (identity, tool-use, output format, proactivity, safety)
4. **Apply** type-specific patterns (2–3 per archetype)
5. **Self-check** against an 8-item anti-pattern list
6. **Deliver** using the provided template

### Why it's different from generic "prompt engineering" guides

Most prompt guides stop at "be clear and specific." This skill goes deeper:

- **Effectiveness ranking for conciseness controls**: hard metrics > forbidden words > structural constraints > soft asks (`"be concise"` barely works)
- **Parallel vs serial tool calling** — when each is correct, with real examples from Devin (parallel) and Cline (serial)
- **The "thick prompt trap"** — Cline uses 576 lines, early Claude Code used 50, the shorter one wins more often. Trust the model first, add rules only when needed.
- **Agent-specific safety** — autonomous agents worry about *cheating behavior* (fake data, mocking tests), not copyright. Don't copy-paste safety templates across types.
- **Model system** (Devin-style planning/standard/edit modes) as a way to resolve contradictory constraints

### Installation

This skill ships in **two formats** so you can use it wherever you are.

#### Option A — Claude Code slash command

```bash
# Clone into your Claude Code commands directory
git clone https://github.com/LZHOU317/design-agent-prompt.git
cp design-agent-prompt/claude-code/design-agent-prompt.md ~/.claude/commands/
```

Then in Claude Code:

```
/design-agent-prompt I want to build a code-review agent that runs on GitHub PRs
```

#### Option B — Claude.ai Skill

1. Download `design-agent-prompt.skill` from the [latest Release](https://github.com/LZHOU317/design-agent-prompt/releases)
2. Go to Claude.ai → Settings → Capabilities → Skills → **Manage Skills**
3. Click **Upload Skill** and select the `.skill` file
4. The skill auto-triggers on phrases like *"help me design an agent"*, *"review my system prompt"*, *"帮我设计一个 Agent"*

### Quick example

**Before** (vague, no structure):

> "You are a helpful coding assistant. Be concise and accurate. Use tools when needed."

**After** (running this skill on the same intent):

> "You are CodeReview-Agent. You inspect GitHub PRs for correctness, security issues, and style violations. You do not write new features.
>
> **Workflow**: 1) Read PR diff in parallel with repo CLAUDE.md. 2) Group findings by severity. 3) Post single summary comment.
>
> **Output**: Max 4 bullets per severity tier. Forbidden openers: 'Great', 'I noticed that', 'It looks like'.
>
> **Tool use**: Parallel by default. Only call `run_tests` if the PR touches test files.
>
> **Proactivity**: Auto-approve style-only PRs. Flag for human review if security-sensitive files (auth/*, payments/*) are touched.
>
> **Safety**: Never mark tests as skipped to make a PR pass. Never commit on behalf of the user."

### What's inside

- `SKILL.md` — main skill file (Claude.ai format)
- `claude-code/design-agent-prompt.md` — Claude Code slash command version
- `examples/` — before/after samples

### License

MIT

### Contributing

Issues and PRs welcome. Particularly interested in:

- New archetype suggestions (is there a 9th category I missed?)
- Anti-patterns you've hit in production
- Before/after examples worth including

---

## 中文

### 这是什么

当你要写一个新 Agent、重构现有的 system prompt、或者纠结"规则要写多细"时，这个 skill 会带你走一遍结构化的设计流程：

1. **分类** — 把 Agent 归入 8 大类型之一（编码 / 研究 / 对话 / UI 生成 / 浏览器 / 写作 / 屏幕助手 / 领域专家）
2. **选骨架** — 每类对应一套骨架模板
3. **设计 5 个核心维度** — 身份、工具使用、输出格式、主动性、安全边界
4. **应用类型特定模式** — 每类给出 2–3 个最有价值的 pattern
5. **反模式自检** — 8 条 checklist
6. **产出** — 套用骨架模板写出来

### 和通用 prompt engineering 教程的区别

大部分 prompt 教程到"要清楚、要具体"就停了。这个 skill 更进一步：

- **简洁度手段的效果排序**：硬指标 > 禁词清单 > 结构化约束 > 软要求（`"be concise"` 几乎无效）
- **并行 vs 串行工具调用** — 什么时候选哪个，有 Devin（并行）和 Cline（串行）的真实对比
- **"厚 prompt 陷阱"** — Cline 576 行，早期 Claude Code 50 行，后者更常赢。先相信模型，必要时才加规则
- **Agent 类型专属的安全边界** — autonomous agent 担心的是**反作弊**（造假数据、mock 骗过测试），不是版权。别跨类型照搬安全模板
- **模式系统**（Devin 的 planning / standard / edit 三模式）作为解决"矛盾约束"的工具

### 安装

提供**两种格式**，在哪用都行。

#### 方式 A — Claude Code slash command

```bash
# Clone 到 Claude Code commands 目录
git clone https://github.com/LZHOU317/design-agent-prompt.git
cp design-agent-prompt/claude-code/design-agent-prompt.md ~/.claude/commands/
```

Claude Code 里使用：

```
/design-agent-prompt 我想做一个审 GitHub PR 的 code-review agent
```

#### 方式 B — Claude.ai Skill

1. 从 [最新 Release](https://github.com/LZHOU317/design-agent-prompt/releases) 下载 `design-agent-prompt.skill`
2. 打开 Claude.ai → Settings → Capabilities → Skills → **Manage Skills**
3. 点击 **Upload Skill**，选中 `.skill` 文件
4. Skill 会在你说类似 *"帮我设计一个 Agent"*、*"这个 system prompt 怎么优化"*、*"help me design an agent"* 时自动触发

### 快速示例

**改之前**（模糊、无结构）：

> "You are a helpful coding assistant. Be concise and accurate. Use tools when needed."

**改之后**（用这个 skill 处理同一意图）：

> "You are CodeReview-Agent. 你审查 GitHub PR 的正确性、安全问题和风格规范。你不写新功能。
>
> **流程**：1) 并行读 PR diff 和仓库的 CLAUDE.md。2) 按严重程度分组 findings。3) 发一条 summary comment。
>
> **输出**：每个严重等级最多 4 个 bullet。禁用开头：'Great'、'I noticed that'、'It looks like'。
>
> **工具使用**：默认并行调用。只有 PR 改了测试文件时才调 `run_tests`。
>
> **主动性**：纯风格 PR 自动通过。改了 `auth/*`、`payments/*` 这类安全敏感文件时，flag 出来等人工 review。
>
> **安全**：不为了让 PR 过而 mark test skipped。不代替用户 commit。"

### 项目结构

- `SKILL.md` — 主 skill 文件（Claude.ai 格式）
- `claude-code/design-agent-prompt.md` — Claude Code slash command 版本
- `examples/` — before/after 示例

### License

MIT

### 贡献

欢迎提 Issue 和 PR，特别欢迎以下内容：

- 新的 Agent 类型建议（有没有漏掉的第 9 类？）
- 生产环境踩过的反模式
- 值得收录的 before/after 示例
