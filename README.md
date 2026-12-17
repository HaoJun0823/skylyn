# 天翎 · SkyLyn

<img src="assets/skylyn-logo.svg" alt="SkyLyn · 天翎 标志" width="160">

*Independent minds, shared purpose. — 各自思考，共同行动。*

**面向无障碍与人机协作的、基于规则的分层自主行动架构**  
*A rule-grounded hierarchical agency architecture for accessible and cooperative game AI.*

研究纲领 v0.1 · 2026-12-16 · 工作稿

## 宗旨

游戏中的决策能力不应受限于玩家的操作能力。天翎起源于 AutoPlay
无障碍项目，希望让行动不便的玩家能够按照自己的意愿参与游戏，
也让操作资源有限的移动端玩家减少重复操作。它不是以替代玩家为唯一目标，
而是把执行意图所需的行动能力提供给玩家及其他合法的决策者。

SkyLyn 的核心主张是：**让规则解释产生知识，让宏观决策组织任务，
让个体保有局部自主权，让游戏以真实结果约束行动。**

完整系统应当具备独立托管能力；玩家可在授权范围内选择由系统承担哪些职责。
LLM 可以参与高层决策，却不是低层实时操作的必需依赖。
这里研究的是行动能力的组织，而非某个游戏的固定打法。

## 五层架构

| 层 | 职责 |
|---|---|
| L0 · Interpretation | 从实际规则、可见状态与环境解释能力，提供评估和候选 |
| L1 · Decision | 选择全局目标、优先级和战略方向 |
| L2 · Coordination | 拥有全局任务、资源承诺、跨实体计划与协作 |
| L3 · Actor Autonomy | 单实体依据自己的能力完成任务，自主选择局部方法 |
| L4 · Execution | 执行获准行动，经过唯一的宿主命令边界 |

L2 不决定每个实体的微观路线；L3 不把队友的能力当作自己的能力。
游戏机制、可见性和玩家授权是硬约束，不是可由策略得分抵消的偏好。

**完整文档导航见 [docs/README.md](docs/README.md)。**

## 研究主仓库

本仓库只保存跨游戏设计、研究论证、论文准备和项目关联。
各领域独立拥有实现代码、CI、测试、历史对局、实验数据与开发记录。
通过 Git submodule 保留可复现的实现版本引用，而不把子仓库的文件提交到主仓库。

**研究纲领 v0.1（工作稿）** — 回答「为什么这样设计」：

- [MANIFESTO.md](docs/research/MANIFESTO.md)：正式设计纲领、概念定义、五层权责与必要约束。
- [RESEARCH.md](docs/research/RESEARCH.md)：论文方向、待检验的研究假设、评价协议和相关工作。
- [CITATION.md](docs/research/CITATION.md)：引用方法与学术署名约定。
- [LICENSE](LICENSE)：研究文本许可。
- [TRADEMARKS.md](docs/policy/TRADEMARKS.md)：项目名称与标识使用政策。

**架构规范 v1.0（核心设计冻结基线）** — 回答「工程上冻结哪些原则、如何验收」：

- [ARCHITECTURE.md](ARCHITECTURE.md)：五职责、行动权限与协作原则的冻结规范（MUST/SHOULD/MAY）。
- [CONTRACTS.md](CONTRACTS.md)：层间交互、任务、权限、运行时反馈的工程化契约。
- [INVARIANTS.md](INVARIANTS.md)：不可违反的架构不变量（审查检查表）。
- [CONFORMANCE.md](CONFORMANCE.md)：符合性场景、验证等级（C0–C2/E1–E2）与实验计划。
- [PROVENANCE.md](PROVENANCE.md)：外来文档入库来源与版本层次说明。

> v1.0 是 v0.1 纲领的下游工程细化，不是对当前代码的符合性认证；CONFORMANCE 中的验收仍为待执行计划。

**实现项目（子模块）**：

- `projects/skylyn-vera20k`：第一个实现项目，红色警戒 2 / VERA20K。

`projects/` 中的实现是独立仓库的工作树；父仓库只记录 gitlink。
Minecraft、Counter-Strike、Left 4 Dead 2 是待研究的迁移领域，
并非已经实现或通过验证的项目。
共同代码若确有复用价值，可以成为独立实现仓库，
也可暂由领域实现保有；研究主仓库本身不承担 Rust workspace 或 SDK 构建。

已有子模块关系由 `.gitmodules` 保存。原相对 URL `../skylyn-vera20k`
按 Git 的子模块 URL 规则解析；具体克隆方式取决于实际本地或远端仓库位置。
如需检出已经登记的子模块，在原 Git 工作树执行
`git submodule update --init --recursive`。
新增项目时使用 `git submodule add <repo-url> projects/skylyn-<domain>`，
在主仓库提交对应的 gitlink，不提交实现目录中的普通文件。

## 命名、许可与引用

中文名称为 **天翎**，英文展示为 **SkyLyn**，技术标识统一使用 `skylyn`。
名称表达获得行动能力后如翼展于天空的自由感。
历史代号 Starweave / 星织 已停止用于新工作。
领域实现采用 `skylyn-<domain>` 的命名约定。

原创研究材料采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)；
具体权利范围与例外见 LICENSE。名称及标识使用与文稿许可分开管理。
官方标志图形 `assets/skylyn-logo.svg` 由作者本人原创，著作权归作者所有、不可冒用，
不在 CC 授权范围内；使用边界见 [TRADEMARKS.md](docs/policy/TRADEMARKS.md)。
子模块许可证独立，不受主仓库文稿许可自动变更。

引用设计时请保留原作者、标题、版本或提交、来源地址和许可信息。
当前是架构研究工作稿，并非已经发表的论文、跨游戏有效性证明或商标注册声明。

在首次公开发布前，维护者应确认署名、许可授权范围及商标可用性；
如考虑专利，应先评估已有公开内容及新披露对申请的影响。
