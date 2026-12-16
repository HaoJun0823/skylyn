# 天翎 · SkyLyn

*Independent minds, shared purpose. 各自思考，共同行动。*

**SkyLyn 元仓库（meta repo）—— 设计思想与项目索引**

## 这个仓库是什么

SkyLyn 是一套合作性游戏 AI 的架构思想，核心是引擎无关的 L0–L4 五层职责链。本仓库是它的**大脑与地图**：

- **只存文档与设计思想**：架构总纲、命名规范、项目索引、决策记录。这里没有实现代码。
- **通过 git submodule 关联实现项目**：每个游戏/平台的适配是独立仓库，挂到 `projects/` 下。

这样分层的原因：架构思想要跨游戏复用（设计目标之一是用 Minecraft 反证通用核心），而每个游戏的实现有自己的生命周期、工具链和提交节奏。把思想与实现放在同一仓库会让两者互相拖累——思想文档被实现细节淹没，或实现被通用化的讨论绑住手脚。

## 命名

| 项 | 值 |
|---|---|
| 中文名 | 天翎 |
| 英文名 | SkyLyn |
| 代码标识 / crate / 包名 | `skylyn`（全拼） |
| WASM 产物 | `skylyn_<game>_copilot.wasm` |
| 旧代号（历史） | Starweave / 星织 —— 已弃用，仅见于历史归档 |

详见 `docs/NAMING.md`。

## 目录

```text
skylyn/                       # 本仓库：文档 + 设计思想
  README.md
  docs/
    VISION.md                 # 五层架构总纲（跨游戏复用的权威版）
    NAMING.md                 # 命名规范
    PROJECTS.md               # 项目索引与子模块说明
    DECISIONS.md              # 架构决策记录（ADR 精简版）
  projects/
    skylyn-vera20k/           # git submodule → 相邻仓库 ../skylyn-vera20k
```

## 子模块操作

```bash
# 首次克隆本仓库后，拉取所有实现项目
git clone <this-repo>
cd skylyn
git submodule update --init --recursive

# 因为子模块用相对路径 ../skylyn-vera20k，需与实现仓库保持相邻目录布局
# 将来实现仓库推送远程后，把 .gitmodules 的 url 改为远程 URL 即可解耦本地布局
```

## 关联项目

| 项目 | 领域 | 子模块路径 | 状态 |
|---|---|---|---|
| skylyn-vera20k | 红色警戒2 / VERA20K（Phobos） | `projects/skylyn-vera20k` | Alpha 01 独立化切片，15 项测试通过 |

详见 `docs/PROJECTS.md`。

## 核心思想速览

L0 解释规则与事实 → L1 选择目标 → L2 拥有任务与资源 → L3 实体各自规划 → L4 唯一命令出口。
L2 拥有「做什么」，L3 拥有「怎么做」，L4 拥有「唯一的执行权」——三者分权，是「各自思考、共同行动」成立的结构前提。

完整论述见 `docs/VISION.md`。
