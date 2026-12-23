---
name: clean-code-skills
description: >
  22 个源自经典编程书籍的 AI agent 编码技能（Clean Code、Effective
  Java/Python/TypeScript/Kotlin、Designing Data-Intensive Applications、
  Domain-Driven Design、Microservices Patterns、System Design Interview、
  Data Pipelines Pocket Reference、Refactoring UI、The Lean Startup 等）。
  借助它们，agent 可以：依据书籍实践评审代码，输出 HIGH/MEDIUM/LOW 分级、
  带 file:line 引用与章节出处的发现；以 Write Mode 生成地道的
  Java/Kotlin/Python/TypeScript/Rust 代码；推演领域模型、微服务拆分、
  可扩展性与数据系统内部机制；构建并评审 ETL 管道；评审 UI 层级、动效与
  图表；并通过 skill-router 将任务路由到最相关的 1-2 个技能。适用于评审、
  编写、重构或设计上述语言的代码，处理数据管道，改进可视化或 UI，规划
  产品策略，以及判断应使用哪个技能的场景。
---

# clean-code-skills — Agent 能力指南

本目录是面向 AI 编码 agent 的能力库：**22 个技能**，每个技能把一本经典编程
书籍的实践提炼为可直接应用于真实代码的指令。围绕技能，项目还提供 reviewer
agents、斜杠命令、常驻规则、建议 hook 和 CLI。本文件说明这一切能让你做什么，
以及如何在其中工作。

## 你将获得的能力

### 1. 基于最佳实践的代码评审
透过某本具体书籍的视角评审代码，而非泛泛的"品味"。所有评审技能共享同一契约：
- 每条发现标注 **HIGH**（正确性 / 安全 / 数据丢失）、**MEDIUM**（设计 /
  可维护性）或 **LOW**（风格 / 命名）
- 以 `file:line` 引用发现，绝不含糊其辞
- 注明每条发现背后的书籍章节或条目，保证出处可验证
- 先校准再批评：如果代码已经符合书的模式，明确说出来，不制造问题

### 2. 地道的代码生成
每个评审技能同时具备 **Write Mode**：新代码从第一行起就遵循书中条目——
Java 的 builder 与 record、Python 的推导式与生成器、TypeScript 的 branded
type 与边界上的 `unknown`、Rust 的借检错误处理，等等。

### 3. 架构与设计决策
架构类技能作用于设计文档、图表、diff——不只是代码：领域建模（Entity、
Aggregate、Bounded Context）、服务拆分（saga、CQRS、API 网关）、可扩展性
估算（限流、分片、缓存）、数据系统内部（复制、一致性模型、存储引擎）。

### 4. 数据工程
参照专门的数据管道参考书，构建并评审摄取、转换、编排、数仓管道——批处理
与流处理。

### 5. UI 与可视化评审
评估视觉层级、布局、字体与配色；按十二动画原则评审网页动效；把图表变成
诚实、去噪的数据故事。

### 6. 产品战略
当问题"该做什么"而非"怎么做"时：界定 MVP、提出假设、构建-度量-学习循环、
转型决策。

### 7. 技能路由（meta）
当两个技能似乎都适用——或都不明确——`skill-router` 技能（由
`@skills-reviewer` agent 包装）会给出最相关的 1-2 个候选及理由和
anti-triggers，杜绝跨域技能误触发。

## 工作约定（所有技能共享）

1. **先读技能的 `SKILL.md`**，再按任务主题读它指向的 `references/` 文件。
   章节/条目级的深度都在 references 里，不要只凭 frontmatter 回答。
2. **选对模式。** Review Mode 分析现有代码；Write Mode 生成新代码。任务
   本身决定了你在哪个模式。
3. **先校准再批评。** 先说明代码已经做对了什么，并引用它正确使用的模式。
4. **按统一格式输出**：HIGH / MEDIUM / LOW 分级的发现，每条带 `file:line`
   与书籍章节/条目。
5. **尊重 anti-triggers。** 每个技能都写明自己不覆盖什么；跨域使用只会
   产生噪音，不是洞见。
6. **读技能末尾的 `Agent Working Agreement`。** 每个技能文件都以该章节
   收尾——上述约定在该技能上的绑定（模式、分级、`file:line` 引用、上下文
   按需加载、自我验证、anti-triggers，以及三层门禁 Floor/Reflex/Finish、
   冷自审与行为保全、本领域的 model-default tells）。与本文件冲突时，以
   更具体的技能文件为准。

## 选择能力

| 任务长这样… | 能力 | 技能 |
|-------------|------|------|
| "评审我的 Python / Rust / TS 服务" | 语言惯用法评审 | 该语言技能（+ `clean-code-reviewer` 作为次选） |
| "写个 builder / 把这段重写得更地道" | 生成（Write Mode） | 该语言技能 |
| "这个领域模型对吗？拆了这个单体？" | 架构 | `domain-driven-design`、`microservices-patterns` |
| "设计一个千万用户系统" | 系统设计 | `system-design-interview`（+ `data-intensive-patterns` 讲存储内部） |
| "搭 / 评审这个 ETL" | 数据工程 | `data-pipelines` |
| "这个图表 / UI / 动效不对劲" | 视觉评审 | `refactoring-ui`、`storytelling-with-data`、`animation-at-work` |
| "下一步该做什么？" | 战略 | `lean-startup` |
| 两个技能都可能适用——或都不明确 | 路由 | `skill-router`（或 `@skills-reviewer`） |

## 能力清单

| 技能 | 出处书籍 | 用途 |
|------|----------|------|
| [animation-at-work](./animation-at-work/) | *Animation at Work* — Nabors | 增加或评审引导注意力的网页动效 |
| [clean-code-reviewer](./clean-code-reviewer/) | *Clean Code* — Martin | 跨语言评审命名、函数、注释与代码异味 |
| [data-intensive-patterns](./data-intensive-patterns/) | *Designing Data-Intensive Applications* — Kleppmann | 推演存储引擎、复制与一致性 |
| [data-pipelines](./data-pipelines/) | *Data Pipelines Pocket Reference* — Densmore | 构建与评审批 / 流管道 |
| [design-patterns](./design-patterns/) | *Head First Design Patterns* | 应用与评审 GoF 面向对象模式 |
| [domain-driven-design](./domain-driven-design/) | *Domain-Driven Design* — Evans | 用战术与战略 DDD 建模领域 |
| [effective-java](./effective-java/) | *Effective Java*（第 3 版）— Bloch | 编写与评审地道 Java |
| [effective-kotlin](./effective-kotlin/) | *Effective Kotlin*（第 2 版）— Moskała | 编写与评审安全、地道的 Kotlin |
| [effective-python](./effective-python/) | *Effective Python*（第 2 版）— Slatkin | 编写与评审 Pythonic 代码（90 条） |
| [effective-typescript](./effective-typescript/) | *Effective TypeScript*（第 2 版）— Vanderkam | 类型设计、`any` 治理、JS→TS 迁移（62 条） |
| [kotlin-in-action](./kotlin-in-action/) | *Kotlin in Action*（第 2 版） | 讲解与教授 Kotlin 语言特性 |
| [lean-startup](./lean-startup/) | *The Lean Startup* — Ries | 界定 MVP、实验与转型 |
| [microservices-patterns](./microservices-patterns/) | *Microservices Patterns* — Richardson | 拆分单体；saga、CQRS、网关 |
| [programming-with-rust](./programming-with-rust/) | *Programming with Rust* — Marshall | 地道 Rust：所有权、trait、并发 |
| [refactoring-ui](./refactoring-ui/) | *Refactoring UI* — Wathan & Schoger | 改进层级、布局、配色、间距 |
| [rust-in-action](./rust-in-action/) | *Rust in Action* — McNamara | 系统 Rust：内存、字节、文件格式、TCP |
| [skill-router](./skill-router/) | meta——维护于本仓库 | 为任务排序最相关的 1-2 个技能，含 anti-triggers |
| [spring-boot-in-action](./spring-boot-in-action/) | *Spring Boot in Action* — Walls | 配置、测试与运维 Spring Boot 应用 |
| [storytelling-with-data](./storytelling-with-data/) | *Storytelling with Data* — Knaflic | 给图表去噪，强化数据叙事 |
| [system-design-interview](./system-design-interview/) | *System Design Interview* — Xu | 规模估算与高层架构 |
| [using-asyncio-python](./using-asyncio-python/) | *Using Asyncio in Python* — Hattingh | 异步与并发 Python 模式 |
| [web-scraping-python](./web-scraping-python/) | *Web Scraping with Python* — Mitchell | 用 requests/BeautifulSoup/Scrapy 爬取 |

## 技能之外的工具箱

**Reviewer agents（8 个）**——一次调用完成多技能的自主评审，在 Claude Code
中用 `@` 调用：

| Agent | 应用技能 |
|-------|----------|
| `@skills-reviewer` | 路由到最佳技能（sonnet） |
| `@python-reviewer` | effective-python · asyncio · scraping（sonnet） |
| `@ts-reviewer` | effective-typescript · clean-code（sonnet） |
| `@jvm-reviewer` | effective-java · kotlin · spring-boot（sonnet） |
| `@rust-reviewer` | programming-with-rust · rust-in-action（sonnet） |
| `@architecture-reviewer` | DDD · 微服务 · 系统设计 · data-intensive（opus） |
| `@data-reviewer` | data-intensive-patterns · data-pipelines（sonnet） |
| `@ui-reviewer` | refactoring-ui · storytelling · animation（sonnet） |

**斜杠命令（22 个）**——`/<技能名>` 显式调用技能并指定目标，如
`/effective-python src/`。

**规则（6 条）**——安装到 `.claude/rules/` 的常驻语言规范；每个会话自动
加载，无需触发。

**Hook**——`skills-suggest.js` 监听提示词，在检测到评审意图 + 语言信号时
建议合适的技能。

**CLI**——`npx github:zzzhangjian/clean-code-skills`：
- `add --all | <name> | --profile=<stack>`——安装到 Claude Code、Cursor、
  Windsurf、OpenCode、Kiro、Copilot、Gemini
- `check --all`——给每个技能评级 🥉 Bronze → 🥈 Silver → 🥇 Gold →
  💎 Platinum（CI 强制 Gold；当前 21 💎 · 1 🥇）
- `eval <name>`——在任意 LLM provider 上带 / 不带技能对比打分
- `list`、`info`、`demo`、`agents`、`rules`、`profiles`——浏览技能库

> 注：本文件是目录的能力指南与清单——CLI 与安装器只把 `skills/` 的子目录
> 视为技能。用 `cp -r skills/* …` 手动批量安装时也请删除拷贝产物中的本
> 文件，以免 `.claude/skills/` 根部出现游离的 `SKILL.md` 干扰技能加载。

## 安装

```bash
npx github:zzzhangjian/clean-code-skills add --all               # 安装全部
npx github:zzzhangjian/clean-code-skills add <name>              # 单个技能
npx github:zzzhangjian/clean-code-skills add --profile=python    # 按技术栈
```

手动：`cp -r skills/<name> /path/to/.claude/skills/`。
