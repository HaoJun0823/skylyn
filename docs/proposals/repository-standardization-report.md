# SkyLyn（天翎）仓库规范化、双语治理与研究资产标准化研究报告

## 执行摘要

本轮研究以你上传的 `skylyn.zip` 为仓库事实基线，以 `DEEP_RESEARCH_REQUIREMENTS (1).md` 为完整任务书，以 `AGENTS (1).md` 为拟议的主仓库 Agent 规则初稿。任务书明确要求完成 A–G 工作包，并交付完整审计、迁移映射、双语 README、Agent 治理、治理/许可、实验追踪、CI 和 P0/P1/P2 backlog；同时强调不得把 v0.1 研究纲领与 v1.0 冻结架构混为一谈。fileciteturn0file1 拟议 `AGENTS.md` 已经正确抓住了冻结语义、双语、子模块边界、研究真实性和禁止破坏性 Git 操作等核心约束，本次研究主要对它进行结构化、工具适配和落地补充。fileciteturn0file0

与前一轮只能做原则性建议不同，本轮我**实际解压并读取了 `skylyn.zip`，执行了本地 Git、哈希和文件树审计**。审计工作树中排除 `.git` 与构建 `target` 后共记录 **3,508 个文件**，其中 **282 个 Markdown**；子模块 `projects/skylyn-vera20k` 占 3,487 个文件。282 个 Markdown 中，按本报告的拟议状态分类有 **40 active、128 archived、114 draft**。完整逐文件表已生成，包含路径、类型、字节数、SHA-256、语言、拟议状态、目标路径、精确重复组和 v1.0 冻结证据标记。

一个关键结论是：**现在不应该把四份 v1.0 规范移动进 `docs/spec/v1.0/`。** `PROVENANCE.md` 已明确记录它们是“原文件直接解包到仓库根目录、内容未改动”的冻结基线，而本轮实测四个文件的字节数和 SHA-256 **全部与 `PROVENANCE.md` 一致**。因此最稳妥的标准化方案是“根目录冻结、索引化访问”，而不是为了目录美观破坏路径和字节证据。后续 v1.1/v2.0 可以采用版本目录，但 v1.0 原件建议永久留在原位。

当前更紧迫的问题其实在实现子模块。父仓库当前 `git status --short` 显示 `CITATION.md`、`MANIFESTO.md`、`RESEARCH.md` 已修改，`docs/` 未跟踪，子模块自身也处于 dirty 状态；子模块中存在大量已修改源代码、实验结果、历史材料和 manifest。因此**第一阶段必须是只读盘点与维护者确认 dirty work 的归属，绝不能直接批量迁移或格式化**。这与任务书的“保护未提交修改、先盘点后批准、分仓库提交”要求完全一致。fileciteturn0file1

我已经生成了一套可以直接交给本机 Agent 的实施材料，包括完整审计 CSV、282 个 Markdown 的逐文件迁移表、重复组表、双语 README、主仓库/子模块 `AGENTS.md`、Claude/Gemini/Copilot 薄适配、CONTRIBUTING/SECURITY/GOVERNANCE、中英文治理文件、`CITATION.cff`、ADR 模板、实验 manifest、追踪矩阵、双语/冻结哈希/ADR/本地链接检查脚本以及 GitHub Actions 候选配置。

[下载完整实施材料包](sandbox:/mnt/data/skylyn_agent_implementation_pack.zip)

关键派生审计文件也可单独使用：

[完整 3,508 文件审计 CSV](sandbox:/mnt/data/skylyn_full_audit.csv)  
[282 个 Markdown 逐文件迁移表](sandbox:/mnt/data/skylyn_markdown_migration.csv)  
[44 组精确重复文件 CSV](sandbox:/mnt/data/skylyn_duplicate_groups.csv)

本轮唯一无法完成的工程验证是 Rust 构建：当前执行环境没有 `rustc` 和 `cargo`，所以 `cargo fmt/check/test/clippy` 均实际尝试过，但因命令不存在而 **BLOCKED**。这不是测试失败，也绝不能写成通过。任务书正要求对这种情况标明实际状态。fileciteturn0file1

## 事实基线、审计结果与待确认缺口

### 可确认事实

本轮解压后的父仓库 HEAD 为：

```text
a310730c6d2334360a43716e6810060ca6433022
```

登记的子模块为：

```text
projects/skylyn-vera20k
URL: ../skylyn-vera20k
gitlink/current checkout:
dfcf61c807456b1841c74caf7cdb8bd541fe2a13
```

父仓库事实结构与任务书给出的已知基线一致：根目录存在 `README.md`、`CITATION.md`、`MANIFESTO.md`、`RESEARCH.md`、`TRADEMARKS.md`、`PROVENANCE.md`，以及四份 v1.0 规范；`docs/` 当前有 `DECISIONS.md`、`NAMING.md`、`PROJECTS.md`、`VISION.md`。fileciteturn0file1

但有一个必须纠正的治理假设：**当前 zip 的父仓库根目录没有 `AGENTS.md`，而子模块已经有自己的 `AGENTS.md`。** 所以要做的不是“给所有地方新增 AGENTS”，而是：

```text
父仓库：新增/批准主 AGENTS.md
子模块：修订现有 AGENTS.md，而不是覆盖其历史语义
工具适配：只加薄适配，不复制完整规则
```

子模块目前有：

```text
Cargo.toml
Cargo.lock
AGENTS.md
README.md
MIGRATION_MATRIX.md
REBUILD_STATUS.md
TEST_AGENT.md
TEST_RESULTS.md
UPSTREAM_GAPS.md
benchmark.json
src/
tests/
tools/
adapters/
docs/
legacy/
data/
```

它的顶层 `Cargo.toml` 当前声明：

```toml
name = "skylyn"
version = "0.1.0-alpha.1"
edition = "2024"
license = "GPL-3.0-only"
publish = false
```

`adapters/vera20k-copilot/Cargo.toml` 也声明 `GPL-3.0-only`，并固定一个 Git SDK revision。因此任务书关于“父仓库 CC BY-SA 4.0、实现仓库 GPL-3.0-only、第三方依赖单独核查”的方向是正确的，但许可证适用范围和第三方内容仍需要人工法律核验。SPDX 官方建议使用标准短标识表达许可证，并且特别说明 GNU GPL 标识应明确使用 `-only` 或 `-or-later` 后缀；因此 `GPL-3.0-only` 的写法本身是标准 SPDX 表达。citeturn566979search1

父仓库 `LICENSE` 当前是一个 CC BY-SA 4.0 许可**说明文件**，且明确排除了实现子模块、依赖、第三方内容、实验数据、商标及官方 logo。这里不建议“换成另一个 LICENSE 模板”；应该保留现状，在许可审计后补充机器可读范围信息。REUSE 3.3 的目标是让每个覆盖文件都获得明确、人机可读的版权和许可信息，并推荐文件头或 `REUSE.toml`，而不是模糊地假定整个多许可仓库都继承根 LICENSE。citeturn566979search3

### 冻结基线复核

本轮实际重新计算得到：

| 文件 | 当前字节 | 当前 SHA-256 | `PROVENANCE.md` | 结论 |
|---|---:|---|---|---|
| `ARCHITECTURE.md` | 16,555 | `17ab1a9fdcc5ba8a4ab89180f4ede3d5901c527ffd5876fe7ff868303542ef10` | 相同 | PASS |
| `CONTRACTS.md` | 18,427 | `578ecaf1c524c2832f98a93948e6fedf3800184d40f4f5a62dc08a8b86779e3d` | 相同 | PASS |
| `INVARIANTS.md` | 10,059 | `10d717bec813826748f619cc89126a95e6729150e742a8b5cfe336f276ecc6af` | 相同 | PASS |
| `CONFORMANCE.md` | 21,156 | `3f2c383e932b026a8b81edb2af216161a25d5413f0e7547421402976223502eb` | 相同 | PASS |

这四份文件应当视为**不可在整理阶段改变字节的证据对象**。拟议 `AGENTS.md` 中“不得覆盖原始 provenance hash”和“冻结规范变更需独立审批”的原则应保留。fileciteturn0file0

### 文档膨胀的实际来源

子模块 `docs/` 中最明显的是：

```text
V1_IMPLEMENTATION_01.md ... V1_IMPLEMENTATION_87.md   共 87 份
V1_MIGRATION_INVENTORY_58.md ... _87.md             共 23 份
docs/archive/**/*.md                                 共 115 份
legacy/                                              590 个文件
data/                                                2,465 个文件
```

因此“docs 很乱”的主因不是普通 API 文档太多，而是**迭代过程记录、迁移记录、历史 AutoPlay 证据和实验资产混在当前入口附近**。正确治理方式不是删除，而是让“当前状态只有一个权威页面，历史过程进入 archive/index”。

本轮按字节哈希找到 **44 个精确重复组、88 个重复文件**。例如：

```text
projects/skylyn-vera20k/LICENSE
=
projects/skylyn-vera20k/legacy/vera20k/LICENSE-GPL
```

以及多个 `docs/archive/autoplay/.../docs/*.md` 与其 `history/` 或 `legacy/` 副本完全相同。精确重复并不自动意味着可以删除；历史快照可能刻意保留同一文件。完整组已写入 `skylyn_duplicate_groups.csv`。

### 当前 dirty 状态

父仓库：

```text
 M CITATION.md
 M MANIFESTO.md
 M RESEARCH.md
 m projects/skylyn-vera20k
?? docs/
```

子模块则存在大量修改，包括 `Cargo.toml`、`Cargo.lock`、LICENSE、Rust 源码、测试、legacy 源码，以及大量 `data/matches/autoplay-results/**`。

因此第一条迁移规则必须是：

> 未经维护者确认，不得把当前工作树当成“可随便整理的历史噪音”。

### 未验证与待确认项

| 项目 | 状态 | 原因 | 替代步骤 |
|---|---|---|---|
| Rust `cargo fmt` | BLOCKED | 当前环境无 `cargo` | 本机安装/启用项目指定 Rust toolchain 后运行 |
| `cargo check --locked` | BLOCKED | 同上 | 子模块根目录运行 |
| `cargo test --locked` | BLOCKED | 同上 | 子模块根目录运行 |
| `cargo clippy --all-targets --locked` | BLOCKED | 同上 | 本机装 clippy 后运行 |
| VERA20K 引擎/native 实际效果 | UNTESTED | 缺宿主、游戏资产和完整运行环境 | 使用独立完整宿主 checkout 按 TEST_AGENT/实验 manifest 运行 |
| 第三方 SDK 许可范围 | 待确认 | 本轮未做逐依赖法律审计 | 检查固定 SDK revision LICENSE/NOTICE |
| 数据集、截图、日志公开权利 | 待确认 | 无法仅由文件名推断 | 建数据资产许可 manifest |
| 作者真实姓名、ORCID、DOI | 待确认 | 当前材料不足 | 发布前人工确认 `CITATION.cff` |
| 商标状态 | 未验证 | `TRADEMARKS.md` 不能等同商标注册证明 | 发布前人工/法律核验 |
| 托管平台长期确定性 | 待确认 | 当前 README 指向 GitHub，但治理不应依赖单一平台 | CI 设计保持脚本平台无关 |

## 信息架构、逐文件迁移与权威矩阵

### 推荐目标目录

我不建议把根目录变成“只有 README + docs”的漂亮目录。研究型项目需要让关键法律、治理、冻结基线和入口容易被 GitHub、Agent 和用户发现。

| 目标位置 | 职责 | 当前处理 | 优先级 |
|---|---|---|---|
| `/README.md` | 英文入口 | 重写为英文单语主入口 | P0 |
| `/README.zh.md` | 中文入口 | 新增 | P0 |
| `/AGENTS.md` | 工具无关 Agent 总规则 | 新增并由维护者批准 | P0 |
| `/ARCHITECTURE.md` | v1.0 冻结规范 | 原地保留 | P0 保护 |
| `/CONTRACTS.md` | v1.0 冻结规范 | 原地保留 | P0 保护 |
| `/INVARIANTS.md` | v1.0 冻结规范 | 原地保留 | P0 保护 |
| `/CONFORMANCE.md` | v1.0 冻结规范 | 原地保留 | P0 保护 |
| `/PROVENANCE.md` | 冻结来源与哈希 | 原地保留 | P0 保护 |
| `/LICENSE` | 父仓库研究材料许可边界 | 原地保留，待法律核验 | P0 |
| `/TRADEMARKS.md` | 名称/logo 政策 | 原地保留 | P1 |
| `/CITATION.cff` | 机器可读引用 | 新增 | P1 |
| `/CITATION.md` | 人类可读引用说明 | 保留 | P1 |
| `/CONTRIBUTING*.md` | 贡献规则 | 新增双语 | P1 |
| `/SECURITY*.md` | 安全报告与 Agent 安全 | 新增双语 | P1 |
| `/GOVERNANCE*.md` | 决策权限与版本轴 | 新增双语 | P1 |
| `/docs/README*.md` | 文档总索引 | 新增/整理 | P0 |
| `/docs/governance/` | 翻译政策、术语、发布规则 | 新增 | P1 |
| `/docs/adr/` | Architecture Decision Records | 新增 | P1 |
| `/docs/research/` | 活跃研究协议/计划 | 归类 | P1 |
| `/docs/archive/` | 父仓库历史材料 | 需要时新增 | P2 |
| `/projects/` | 独立实现 gitlink | 保持 | P0 |
| 子模块 `/docs/current/` | 当前实现说明，可选 | 不宜立即迁移 | P1 |
| 子模块 `/docs/archive/migration/` | 87 次实现记录和迁移 inventory | 审核后 `git mv` | P1 |
| 子模块 `/docs/research/` | 当前实验设计与阶段研究 | 保持/整理 | P1 |
| 子模块 `/data/evidence/` | 新实验规范化证据 | 对未来实验使用 | P1 |
| 子模块 `/legacy/` | 固定历史实现 | 原位保护 | P0/P2 |

推荐目录关系可表达为：

```mermaid
flowchart TD
    R[SkyLyn 根目录] --> E[人类与 Agent 入口]
    R --> F[v1.0 冻结基线]
    R --> G[治理/许可/引用]
    R --> D[docs]
    R --> P[projects]

    E --> README[README.md / README.zh.md]
    E --> AG[AGENTS.md]

    F --> A[ARCHITECTURE.md]
    F --> C[CONTRACTS.md]
    F --> I[INVARIANTS.md]
    F --> CF[CONFORMANCE.md]
    F --> PR[PROVENANCE.md]

    D --> DG[governance]
    D --> ADR[adr]
    D --> DR[research]
    D --> DA[archive]

    P --> V[skylyn-vera20k submodule]
    V --> VC[current source/tests]
    V --> VE[data/evidence]
    V --> VA[docs/archive]
    V --> VL[legacy]
```

### 为什么不迁移 v1.0 到 `docs/spec/v1.0`

迁移有三个风险：

1. `PROVENANCE.md` 当前事实是“原包直接解包到根目录”，移动后这句话和位置关系不再成立。
2. 大量现有链接和 Agent 指令都直接引用根文件。
3. 冻结文件如果经过 Windows/Unix 换行转换、自动格式化或编辑器保存，虽然视觉内容没变，SHA-256 也会变化。

所以最合理的折衷是：**v1.0 原件永驻根目录，未来新规范采用版本目录或明确新文件名。**

### Markdown 迁移策略

全部 282 个 Markdown 已经逐文件写入迁移 CSV。总体规则是：

```mermaid
flowchart LR
    A[只读盘点] --> B{冻结证据?}
    B -- 是 --> C[原路径原字节保留]
    B -- 否 --> D{当前权威内容?}
    D -- 是 --> E[保留/双语补齐/建立索引]
    D -- 否 --> F{历史过程证据?}
    F -- 是 --> G[索引后 git mv 到 archive]
    F -- 否 --> H[人工判断 obsolete 或 merge]
    G --> I[修复链接]
    E --> I
    H --> I
    I --> J[CI 与人工复核]
```

对子模块中 87 份 `V1_IMPLEMENTATION_*` 和 23 份 `V1_MIGRATION_INVENTORY_*`，建议不是现在删除，而是等一个**当前状态页**完成后，以独立机械提交迁到：

```text
docs/archive/migration/
```

这样 active 文档不再被“第 31 次、第 32 次、第 87 次”过程记录淹没，同时历史研究链保留。

### 权威矩阵

| 主题 | 当前/建议权威来源 | 权威语言 | 最终批准 | 保护方式 |
|---|---|---|---|---|
| Architecture v1.0 语义 | 四份根目录冻结规范 | 中文原文 | Maintainer | 原字节只读 + SHA-256 CI |
| v1.0 来源证明 | `PROVENANCE.md` | 中文为主 | Maintainer | Git 历史 + 哈希 |
| 项目公共入口 | `README.md` / `README.zh.md` | 二者等价 | Doc owner + Maintainer | 双语 CI + 人工审阅 |
| 项目目标/研究纲领 | `MANIFESTO.md`, `RESEARCH.md` | 当前混合 | Research reviewer | 状态明确为工作稿 |
| 名称 | `docs/NAMING.md` + README | 二者 | Maintainer | 术语表 |
| Agent 规则 | 根 `AGENTS.md` | 单文件中英双语 | Maintainer | 短、版本控制、工具适配不复制 |
| VERA20K 实现事实 | 子模块 source/tests + 当前 status/index | 英文为主，逐步双语 | Implementation maintainer | 独立 Git history |
| 历史 AutoPlay 事实 | `docs/archive/`, `legacy/` | 原文 | Research reviewer | 不改原证据 |
| 许可证范围 | 根 LICENSE / 子模块 LICENSE /第三方声明 | 法律文本原文 | Maintainer + 必要法律审阅 | SPDX/REUSE 辅助 |
| 研究结论 | experiment manifest + raw evidence + report | 双语索引 | Research reviewer | commit/seed/hash/command |
| 发布版本 | release policy | 双语 | Maintainer | tag + changelog + artifact hash |

## 双语与本机 AI Agent 治理

### README 方案

当前 `README.md` 同时混合中英文，不满足长期“双语一等公民”的维护目标。推荐模型是：

```text
README.md      → 英文
README.zh.md   → 简体中文
```

而不是 `readmd.zh.md`。

两份完整草稿已生成：

[README.md 英文完整草稿](sandbox:/mnt/data/skylyn_agent_implementation_pack/root/README.md)  
[README.zh.md 中文完整草稿](sandbox:/mnt/data/skylyn_agent_implementation_pack/root/README.zh.md)

双语维护不应该依赖“翻译机器人保证语义一致”这种不可验证假设。CI 适合检查：

```text
文件是否成对存在
是否互链
L0–L4 / invariant ID 是否同时出现
代码块和命令是否一致
URL 是否一致
数字和版本是否明显漂移
```

但最终语义等价仍然需要人工审阅。任务书对此也明确要求不能把机械翻译当权威语义。fileciteturn0file1

特别是 v1.0，建议采用：

```text
冻结中文原件 = 语义核对来源
英文译本      = informative translation
冲突时       = 报告差异，不自行修正中文原件
```

### AGENTS.md 的定位

`AGENTS.md` 已形成一个跨工具开放约定，官方站点将其描述为面向 coding agents 的“README”，并推荐大型仓库使用嵌套文件提供子项目指令。citeturn183618search0turn183618search9

OpenAI Codex 会读取全局和从项目根到当前工作目录之间的 `AGENTS.md` / `AGENTS.override.md`，默认有上下文大小限制，因此**不适合把全部项目知识塞进一个超长 AGENTS**。OpenAI 自己的工程实践也建议让 `AGENTS.md` 更像“目录/导航页”，深层知识留在结构化 `docs/` 中。citeturn183618search4turn183618search6turn183618search10

因此 SkyLyn 推荐三级：

```text
个人全局规则
   ↓
SkyLyn/AGENTS.md
   ↓
projects/skylyn-vera20k/AGENTS.md
```

而不是在每层复制完整同一文本。

主仓库完整草稿：

[主仓库 AGENTS.md](sandbox:/mnt/data/skylyn_agent_implementation_pack/root/AGENTS.md)

子模块完整草稿：

[VERA20K AGENTS.md](sandbox:/mnt/data/skylyn_agent_implementation_pack/submodule/AGENTS.md)

### 各工具当前适配

截至本轮研究日期，Claude Code 官方文档已经明确支持直接读取 `AGENTS.md`，也继续支持 `CLAUDE.md`；它建议项目级 `CLAUDE.md` 保持简短、具体，并提供 `/context all` 验证实际加载情况，还提供 `/doctor prompt-audit` 检查冲突指令。Windows 的用户级指令通常位于 `%USERPROFILE%\.claude\CLAUDE.md`。citeturn695817view0turn695817view1

GitHub Copilot 支持 `.github/copilot-instructions.md`、路径专用 `.github/instructions/*.instructions.md`，并已支持 `AGENTS.md`；不过不同 Copilot 表面和客户端的优先级不完全相同，因此应避免多份冲突规则。citeturn183618search1turn183618search2

Gemini CLI 的官方文档使用 `~/.gemini/GEMINI.md` 作为默认全局上下文，并分层读取 workspace/JIT 上下文；它还允许通过 `context.fileName` 把 `AGENTS.md` 加入上下文文件名，并可用 `/memory show` 验证当前实际加载内容。citeturn382370search1

Cursor 官方建议项目规则放在 `.cursor/rules/`，同时也支持 `AGENTS.md` 这种工具无关形式；需要 glob/条件触发时才应增加 Cursor 专属规则。citeturn743754search0

推荐表：

| 工具 | 全局位置 | SkyLyn 仓库 | 验证方式 |
|---|---|---|---|
| Codex | `~/.codex/AGENTS.md` | `AGENTS.md` + 子项目 `AGENTS.md` | 从不同 cwd 测试实际规则 |
| Claude Code | `~/.claude/CLAUDE.md` | 直接 `AGENTS.md` 或薄 `.claude/CLAUDE.md` | `/context all`, prompt audit |
| GitHub Copilot | 产品个人指令 | `AGENTS.md` + `.github/copilot-instructions.md` | IDE/CLI 查看适用 instructions |
| Gemini CLI | `~/.gemini/GEMINI.md` | `GEMINI.md` 或配置读取 `AGENTS.md` | `/memory show` |
| Cursor | User Rules | `AGENTS.md`; 复杂路径用 `.cursor/rules/` | Rules 面板/实际 Agent 测试 |

配套材料：

[本机 Agent 设置说明](sandbox:/mnt/data/skylyn_agent_implementation_pack/LOCAL_AGENT_SETUP.md)  
[Copilot 薄适配](sandbox:/mnt/data/skylyn_agent_implementation_pack/.github/copilot-instructions.md)  
[Claude 薄适配](sandbox:/mnt/data/skylyn_agent_implementation_pack/.claude/CLAUDE.md)  
[Gemini 薄适配](sandbox:/mnt/data/skylyn_agent_implementation_pack/GEMINI.md)

## 治理、许可、引用与研究资产

### 治理文件

建议 SkyLyn 采用“最小但明确”的治理，不需要复制 Kubernetes 式组织结构。至少应有：

```text
CONTRIBUTING.md
CONTRIBUTING.zh.md
GOVERNANCE.md
GOVERNANCE.zh.md
SECURITY.md
SECURITY.zh.md
CITATION.cff
docs/adr/
```

完整模板：

[CONTRIBUTING.md](sandbox:/mnt/data/skylyn_agent_implementation_pack/root/CONTRIBUTING.md)  
[CONTRIBUTING.zh.md](sandbox:/mnt/data/skylyn_agent_implementation_pack/root/CONTRIBUTING.zh.md)  
[GOVERNANCE.md](sandbox:/mnt/data/skylyn_agent_implementation_pack/root/GOVERNANCE.md)  
[GOVERNANCE.zh.md](sandbox:/mnt/data/skylyn_agent_implementation_pack/root/GOVERNANCE.zh.md)  
[SECURITY.md](sandbox:/mnt/data/skylyn_agent_implementation_pack/root/SECURITY.md)  
[SECURITY.zh.md](sandbox:/mnt/data/skylyn_agent_implementation_pack/root/SECURITY.zh.md)

### SPDX、REUSE 与 LICENSE 建议

SPDX 当前规范已是 ISO/IEC 5962:2021，当前 SPDX 文档规范为 3.0；SPDX short identifier 适合在源码和文档中机器可读地表达许可。citeturn566979search0turn566979search1

SkyLyn 不应简单执行：

```text
所有父仓库文件都加 CC-BY-SA-4.0
所有子模块文件都加 GPL-3.0-only
```

因为：

```text
logo 有明确排除
第三方参考材料不是你的版权
legacy 可能包含上游代码和历史 notices
实验数据可能具有不同授权条件
外部 SDK 独立授权
```

所以推荐 P2 做 REUSE 审计，并优先使用：

```text
SPDX-FileCopyrightText
SPDX-License-Identifier
```

对于无法写文件头的二进制/资产，再使用 `.license` 文件或 `REUSE.toml`。这是 REUSE 3.3 明确支持的模式。citeturn566979search3

### CITATION.cff

Citation File Format 当前通行格式是 `CITATION.cff`，GitHub 默认分支中存在该文件时会直接提供 “Cite this repository” 界面；格式本身是人机可读 YAML，并可用 CFF schema 验证。citeturn566979search4turn566979search5turn566979search6

我提供的模板故意把真实作者姓名设为 `TO-BE-CONFIRMED`，避免凭空制造作者、ORCID 或 DOI：

[CITATION.cff 草稿](sandbox:/mnt/data/skylyn_agent_implementation_pack/root/CITATION.cff)

发布前必须由维护者填实。

### 版本模型

不建议用一个 “SkyLyn 1.0” 同时指代所有东西。应该建立三个版本轴：

| 版本轴 | 示例 | 语义 |
|---|---|---|
| Architecture specification | `Architecture v1.0` | 规范语义 |
| Implementation | `skylyn-vera20k 0.1.0-alpha.1` | 软件构建/API |
| Research artifact/manuscript | `artifact 2027.01` 等 | 实验/论文制品 |

Semantic Versioning 适用于具有明确公共 API 的软件版本；它不天然解决研究规范和论文制品版本，因此只建议对子模块软件采用 SemVer，不要强行给研究规范套相同含义。citeturn954426search0turn954426search46

变更记录可采用 Keep a Changelog 的思想维护人类可读的显著变化，而不是把 Git log 当 changelog。citeturn954426search1turn954426search2

### ADR

凡涉及以下变化，建议必须 ADR：

```text
v1.0 → 新规范版本
权威语言政策改变
父仓库许可范围改变
数据存储从 Git 转 LFS/外部 DOI
子模块增加/替换
改变 L0–L4 权责
改变实验有效性定义
```

[ADR 模板](sandbox:/mnt/data/skylyn_agent_implementation_pack/docs/adr/0000-template.md)

### 研究资产和追踪矩阵

SkyLyn 的研究资产不能继续只靠文件名如：

```text
back1200c.jsonl
fresh3-1150.jsonl
raid8.jsonl
finish4.jsonl
```

来解释实验意义。文件名可以保留作为历史证据，但**新实验必须有 manifest**。

推荐结构：

```text
data/
└── evidence/
    └── EXP-2027-001/
        ├── experiment.yaml
        ├── raw/
        ├── derived/
        ├── logs/
        ├── report.md
        └── SHA256SUMS
```

每个 manifest 至少记录：

| 字段 | 必需 |
|---|---|
| 实验 ID | 是 |
| 状态 planned/running/completed/invalidated | 是 |
| conformance / research 类型 | 是 |
| 父仓库 commit | 是 |
| 实现仓库 commit | 是 |
| architecture spec | 是 |
| host/engine 版本 | 是 |
| scenario/map/rules | 是 |
| seed | 是 |
| configuration + hash | 是 |
| baseline | 是 |
| metric definition/version | 是 |
| exact run command | 是 |
| raw evidence path/hash | 是 |
| invariant/contract/ADR 关联 | 适用时 |

模板：

[实验 manifest YAML](sandbox:/mnt/data/skylyn_agent_implementation_pack/docs/experiments/experiment-manifest.template.yaml)  
[追踪矩阵 CSV](sandbox:/mnt/data/skylyn_agent_implementation_pack/docs/experiments/traceability.template.csv)

核心链条应是：

```text
研究假设
  ↓
规范 / invariant / contract
  ↓
测试或实验脚本
  ↓
特定 commit + 配置 + seed
  ↓
raw evidence
  ↓
derived report
  ↓
可重复命令
  ↓
结论状态
```

FAIR 原则强调数据和元数据的可发现、可访问、可互操作、可复用；对 SkyLyn 更实际的做法不是现在宣称“符合 FAIR”，而是先建立机器可读 experiment metadata 和长期可定位的证据。citeturn954426search10turn954426search47 ACM 的 artifact evaluation 实践同样区分“制品可用/功能性/可复用”和“结果复现”等不同层次，适合借鉴这种“证据等级分开”的思路，但没有理由声称 SkyLyn 已获得任何 ACM badge。citeturn954426search3turn954426search14

## 自动化检查、CI 与实施回滚

### 推荐检查栈

第一阶段 CI 应该**检查而不是改写**：

```text
冻结 SHA-256
双语入口和结构
本地 Markdown 链接
ADR ID/必需段落
Markdown lint
外部链接
Rust fmt/check/test/clippy
实验 manifest schema
许可证/第三方审计
```

我已经生成四个无第三方 Python 依赖的仓库检查脚本：

[冻结哈希检查](sandbox:/mnt/data/skylyn_agent_implementation_pack/scripts/check_frozen_hashes.py)  
[双语结构检查](sandbox:/mnt/data/skylyn_agent_implementation_pack/scripts/check_bilingual.py)  
[ADR 检查](sandbox:/mnt/data/skylyn_agent_implementation_pack/scripts/check_adr.py)  
[本地链接检查](sandbox:/mnt/data/skylyn_agent_implementation_pack/scripts/check_links_local.py)

其中冻结哈希脚本直接固定本轮已复核的 v1.0 四个 SHA-256，因此只要格式化器、编辑器或 Agent 意外改变任一字节，CI 会立即失败。

### GitHub Actions 候选

GitHub 当前 `actions/checkout` 已发展到 v7；v7 也强化了特权事件下 fork PR checkout 的安全默认值。citeturn789447search0turn789447search1turn789447search7 Markdown lint 的当前 action 系列为 v25，Lychee action 当前发布线包含 v2.9.0。citeturn789447search4turn789447search6

完整候选：

[docs-and-governance.yml](sandbox:/mnt/data/skylyn_agent_implementation_pack/.github/workflows/docs-and-governance.yml)

关键原则是：

```yaml
permissions:
  contents: read
```

并且不在 docs workflow 中初始化/执行未知子模块代码，不给不必要的 write token，不用 `pull_request_target` 去执行外部分支代码。

工程 CI 应独立于文档 CI，因为子模块是独立仓库。

### 本地验证命令

父仓库 POSIX：

```bash
git status --short
git submodule status --recursive

python scripts/check_frozen_hashes.py
python scripts/check_bilingual.py
python scripts/check_links_local.py
python scripts/check_adr.py
```

Windows PowerShell：

```powershell
git status --short
git submodule status --recursive

python .\scripts\check_frozen_hashes.py
python .\scripts\check_bilingual.py
python .\scripts\check_links_local.py
python .\scripts\check_adr.py
```

子模块 Rust 候选：

```bash
cd projects/skylyn-vera20k

rustc --version
cargo --version

cargo fmt --all -- --check
cargo check --locked
cargo test --locked
cargo clippy --all-targets --locked -- -D warnings
```

**本轮这些 Rust 命令状态为 BLOCKED，不是 PASS。**

### 迁移时间线

时间更适合用“阶段”而不是绝对天数，因为当前 dirty work 的人工确认可能决定整个迁移能否安全开始。

```mermaid
gantt
    title SkyLyn 标准化实施顺序
    dateFormat  YYYY-MM-DD
    axisFormat  %m-%d

    section P0
    只读盘点与 dirty work 确认       :a1, 2026-12-18, 2d
    批准权威/冻结/双语政策            :a2, after a1, 2d
    README 与根 AGENTS                :a3, after a2, 2d
    子模块 AGENTS 规则验证             :a4, after a3, 1d

    section P1
    治理/安全/贡献/CITATION            :b1, after a4, 2d
    文档索引与编号记录归档              :b2, after b1, 3d
    CI 与哈希保护                      :b3, after b2, 2d
    实验 manifest/追踪矩阵             :b4, after b3, 2d

    section P2
    SPDX/REUSE 与第三方许可审计         :c1, after b4, 3d
    LFS/外部归档/DOI 决策               :c2, after c1, 2d
```

这些日期只是**规划示例，不是对完成时间的承诺**。

### 每阶段回滚

| 阶段 | 验收标准 | 回滚 |
|---|---|---|
| 盘点 | dirty 项全部有人确认 | 无工作树修改，无需回滚 |
| README/AGENTS | 双语互链；至少两种 Agent 验证加载 | revert 独立提交 |
| 治理文件 | 不包含伪造作者/DOI/法律结论 | revert 独立提交 |
| 文档迁移 | 282 MD 全都有映射；链接通过 | 反向 `git mv` |
| 子模块迁移 | 子模块独立 commit 可取得 | 回退子模块 commit，不改父 pointer |
| CI | PR 能阻止 frozen hash 漂移 | revert workflow |
| 实验规范 | 新实验可完整填写 provenance | 不影响历史数据，停止新模板即可 |
| REUSE | 每个 covered file 有明确许可来源 | revert metadata，不改原版权 notice |

**父仓库和子模块绝不能一个提交一起“扫干净”。** 正确流程是：

```text
子模块完成并发布/可访问 commit
        ↓
父仓库才更新 gitlink
```

这也是任务书明确提出的要求。fileciteturn0file1

完整 backlog：

[MIGRATION_BACKLOG.csv](sandbox:/mnt/data/skylyn_agent_implementation_pack/MIGRATION_BACKLOG.csv)

## 成熟项目对标与适用性判断

选择对标项目时，没有找“目录长得像”的项目，而是选择与 SkyLyn 在**游戏 AI、研究软件、环境版本、实验/实现边界**上有可比性的成熟项目。

### OpenSpiel

Google DeepMind 的 OpenSpiel 是面向博弈、强化学习和搜索/规划研究的游戏框架。它的贡献规则明确追求“简单、轻依赖、研究者可理解”，大型设计应先沟通，同时区分生成构建文件和真正权威的源文件；CI 会验证生成文件是否与源保持同步。citeturn489025search0turn489025search2

**适合 SkyLyn 借鉴：**

```text
明确 sources of truth
研究代码优先可理解、可维护，而非过度工程化
大型设计改动先形成设计决策
引用信息与研究项目入口清晰
长期维护本身属于核心工作
```

OpenSpiel README 也把研究用途和正式引用直接放在入口中，这是 SkyLyn 增加 `CITATION.cff` 的合理参考。citeturn489025search1

**不建议照搬：**

Google CLA、Google C++/Python style 和它的 Bazel/CMake 结构，与 SkyLyn 无直接必要关系。

### PettingZoo

PettingZoo 是多智能体强化学习环境的标准 API。它特别值得 SkyLyn 借鉴的一点是**为了研究可复现性，对环境行为采用严格版本号**：改变可能影响学习结果的环境语义时提升环境版本，而不是静默改变旧环境。citeturn489025search3

它的贡献文档还要求环境行为变化同时更新版本、文档和测试，并通过 CI/pre-commit 检查。citeturn489025search4

**适合 SkyLyn：**

```text
“影响结果的语义变化必须换版本”
规范、代码、研究结果不要共享一个模糊版本号
新实验必须绑定明确实现/环境版本
```

这正是 v1.0 应冻结而不是原地“整理优化”的外部实践支持。

### Habitat-Lab

Habitat-Lab 是具身 AI 研究平台，其贡献政策明确把不同 PR 分成文档、重构、依赖升级、bug fix、开发功能和 experiments；实验代码被要求隔离、带 smoke/integration tests 和 README，并明确维护责任。citeturn489025search5

**适合 SkyLyn：**

```text
研究实验与核心稳定架构分层
不同变更类型使用不同审核门槛
实验资产需要 README、运行方式和长期责任人
小型、单一目的 PR 更容易审查
```

这与建议把 SkyLyn 的：

```text
frozen spec
current implementation
experiment
archive
```

分成四个治理类别非常契合。

Habitat-Lab 当前还清楚标注官方维护状态变化，这也说明长期项目应该显式写“active/maintenance/archive”等状态，而不是让用户猜。citeturn489025search6

### OpenSSF / 研究基础设施实践补充

对于供应链，SkyLyn 暂时不需要追求复杂认证，但至少可把 OpenSSF OSPS Baseline Level 1 当成未来安全底线检查参考；OpenSSF 明确把 Level 1 定义为广泛适用的最低安全基础。citeturn954426search18turn954426search34

最适合当前阶段的不是堆工具，而是：

```text
只读 CI token
锁定依赖
禁止秘密进入仓库
明确安全报告渠道
Agent 不自动执行仓库中的任意命令
保留第三方许可证
对 release artifact 建 hash
```

## 可直接执行的优先交付与负责人建议

最终建议把维护工作收敛为下面十个最高优先级交付物。这里的“负责人”是角色建议，不意味着必须是十个不同的人。

| 优先级 | 交付物 | 建议负责人 | 验收标准 |
|---|---|---|---|
| P0 | **确认当前 dirty work 清单** | Maintainer | 父仓库和子模块每类未提交修改都有归属，不执行清理 |
| P0 | **批准 v1.0 冻结与权威矩阵** | Maintainer | 明确四文件原件不可原地改、中文原文语义优先 |
| P0 | **落地 README.md + README.zh.md** | Doc owner | 双语互链、项目状态/子模块/许可事实一致 |
| P0 | **落地主仓库 AGENTS.md** | Maintainer | Codex/Claude 等至少两类 Agent 验证能实际读取 |
| P0 | **修订子模块现有 AGENTS.md** | Implementation maintainer | 不覆盖 dirty work，明确 Rust/实验/legacy 边界 |
| P1 | **冻结 SHA-256 CI** | Maintainer/Agent | 改一字节就失败，正常文档变化不影响 |
| P1 | **建立 docs 双语索引和归档入口** | Doc owner | 所有 active 文档只有一个权威入口 |
| P1 | **迁移 87 份 implementation + 23 份 inventory 到 indexed archive** | Implementation maintainer | 独立 `git mv` commit，链接检查全通过，不删除历史 |
| P1 | **建立 experiment manifest + evidence traceability** | Research reviewer | 新实验绑定 commit/seed/config/raw hash/验证命令 |
| P1/P2 | **治理、CITATION、许可/REUSE 审计** | Maintainer + 必要法律审阅 | 无伪造作者/DOI/商标结论；第三方边界清楚 |

从当前事实看，SkyLyn 不需要再增加更多“第 N 轮文档”。它现在最需要的是把**入口、权威、冻结证据、当前状态、历史证据和实验数据各自归位**。AGENTS.md 应当负责告诉本机 Agent“去哪里找真相、什么不能碰、完成前必须验证什么”，而不是成为另一本架构百科。这种短规则 + 结构化 docs 的方式也符合当前 Codex/Claude/Gemini/Copilot 等工具的实际指令机制。citeturn183618search10turn695817view0turn382370search1turn183618search2

完整可实施材料已经集中在：

[SkyLyn 标准化实施包](sandbox:/mnt/data/skylyn_agent_implementation_pack.zip)

其中的三个审计文件应优先交给本机 Agent，要求它**先读取 CSV 和当前 Git status，只提出批次迁移计划，不立即移动任何文件**：

[完整逐文件审计](sandbox:/mnt/data/skylyn_full_audit.csv)  
[Markdown 迁移映射](sandbox:/mnt/data/skylyn_markdown_migration.csv)  
[精确重复组](sandbox:/mnt/data/skylyn_duplicate_groups.csv)