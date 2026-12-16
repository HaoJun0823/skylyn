# 文档来源与版本关系（PROVENANCE）

记录外来文档入库的来源，保证可追溯。

## SkyLyn Architecture v1.0（2026-12-16 入库）

- **来源包**：`G:/Downloads/SkyLyn_Architecture_v1.0.zip`
- **来源包 SHA-256**：`46edb608085c24fab34e4832313dc23748f87fda3b63a47a56fb819bffcdffae`
- **入库方式**：原文件直接解包到仓库根目录，内容未改动（逐文件 SHA-256 见下表，入库后已复核一致）。

| 文件 | 字节 | SHA-256 | 定位 |
|---|---|---|---|
| `ARCHITECTURE.md` | 16555 | `17ab1a9fdcc5ba8a4ab89180f4ede3d5901c527ffd5876fe7ff868303542ef10` | 核心设计冻结基线：五职责、行动权限、协作原则；MUST/SHOULD/MAY 措辞 |
| `CONTRACTS.md` | 18427 | `578ecaf1c524c2832f98a93948e6fedf3800184d40f4f5a62dc08a8b86779e3d` | 层间交互、任务、权限、运行时反馈的工程化契约 |
| `INVARIANTS.md` | 10059 | `10d717bec813826748f619cc89126a95e6729150e742a8b5cfe336f276ecc6af` | 不可违反的架构不变量（审查检查表，带 AUTH/LAYER/KNOW 等编号） |
| `CONFORMANCE.md` | 21156 | `3f2c383e932b026a8b81edb2af216161a25d5413f0e7547421402976223502eb` | 符合性场景、验证等级（C0–C2/E1–E2）与实验计划 |

## 版本层次说明

本仓库同时保存两个层次的研究资产，不要混为一谈：

- **研究纲领 v0.1**（`MANIFESTO.md` / `RESEARCH.md` 等）：回答「为什么这样设计、研究假设是什么、如何写论文」。工作稿。
- **架构规范 v1.0**（上述四份）：回答「工程上冻结哪些原则、如何判定实现符合规范」。核心设计冻结基线，但**不是对当前代码的符合性认证**——`CONFORMANCE.md` 明确将验收列为待执行计划。

v1.0 规范适用于 SkyLyn 架构及 `skylyn-vera20k` 重构，亦可供独立宿主实现参考。它把 v0.1 纲领中的五层思想工程化为可审查的契约与不变量，是纲领的下游细化。

> 原包中声明的重复领域（Minecraft / Counter-Strike / Left 4 Dead 2）均为待研究迁移目标，非已实现项目。
