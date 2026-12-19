# SkyLyn 主仓库文档索引

主仓库保存跨游戏设计、研究论证、论文准备与项目关联。根目录保留治理/冻结基线文件，其余文档按主题归入 `docs/` 子目录。

## 根目录（治理与冻结基线）

| 文件 | 说明 |
|---|---|
| `README.md` | 项目总览、五层架构、文档导航（双语政策见 AGENTS.md） |
| `PROJECTS.md` | 关联仓库索引：实现项目、远端地址与链接维护约定 |
| `AGENTS.md` | 仓库工作规范（拟议，双语） |
| `LICENSE` | 研究文本许可（CC BY-SA 4.0；logo 与商标另有声明） |
| `ARCHITECTURE.md` | **冻结 v1.0**：五职责、行动权限、协作原则（SHA 见 PROVENANCE） |
| `CONTRACTS.md` | **冻结 v1.0**：层间交互、任务、权限、运行时反馈契约 |
| `INVARIANTS.md` | **冻结 v1.0**：不可违反的架构不变量 |
| `CONFORMANCE.md` | **冻结 v1.0**：符合性场景、验证等级、实验计划 |
| `PROVENANCE.md` | 冻结文档来源、SHA-256 与版本层次说明 |

## docs/

| 路径 | 说明 |
|---|---|
| `research/` | 研究纲领与论文准备（MANIFESTO / RESEARCH / CITATION） |
| `policy/` | 名称与标识使用政策（TRADEMARKS） |
| `proposals/` | 拟议治理与标准化研究报告（含实现材料） |

## 阅读顺序建议

1. `README.md` 了解项目定位与五层架构；
2. `PROJECTS.md` 了解各独立实现仓库及其远端地址；
3. `MANIFESTO.md`（研究纲领 v0.1）理解设计动机；
4. 冻结四件套（ARCHITECTURE/CONTRACTS/INVARIANTS/CONFORMANCE）作为实现验收基线；
5. 需要引用或治理细节时查阅 `docs/` 下对应子目录。