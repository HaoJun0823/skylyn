# 命名规范

SkyLyn 项目统一命名。改名是刻意为之——旧代号 Starweave（星织）是 Alpha 01 时期的临时代号，现正式定名。

## 正式名称

| 使用场景 | 名称 | 示例 |
|---|---|---|
| 中文名 | 天翎 | 「天翎五层架构」 |
| 英文名（展示） | SkyLyn | 「SkyLyn VISION」 |
| 代码标识 / crate / 包 / 命名空间 | `skylyn`（小写全拼） | `use skylyn::core::*` |
| 仓库名 | `skylyn-<领域>` | `skylyn-vera20k` |
| WASM 产物 | `skylyn_<game>_copilot.wasm` | `skylyn_ra2_copilot.wasm` |

## 命名原则

- **全拼，不缩写**：选 `skylyn` 而非 `skyln`，因为全拼可读性好，且与中文名「天翎」呼应。crate 名、产物名、命名空间统一，避免认知负担。
- **领域后缀用游戏标识**：`vera20k`、`minecraft` 等，全小写。
- **旧代号只存在于历史**：Starweave / 星织 仅出现在 `docs/archive/` 的历史文档和实现仓库的 legacy 语料中，不再用于新代码或新文档。

## 下线旧名时的注意事项

历史归档资料（被删除的文档、Astra 评审原文、legacy 源码语料）**保持原样不改**——它们是考据证据，改了就失去取证价值。新写的 active 代码与文档一律用 `skylyn`。
