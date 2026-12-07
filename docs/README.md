# LeKao 文档索引

> 面向对象：开发者与 AI Coding 工具（定位模块、命令与安全红线优先读根目录 [AGENTS.md](../AGENTS.md) 与 [CLAUDE.md](../CLAUDE.md)；`docs/archive/` 与 `docs/ai-delivery/archive/` 为历史归档，非追溯旧案无需读取）。

## 权威文档入口

| 文档                                                                                           | 职责                                                                           |
| :--------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------- |
| [../AGENTS.md](../AGENTS.md)                                                                   | 跨工具统一协作规范、共享数据库安全红线与命令速查                               |
| [../CLAUDE.md](../CLAUDE.md)                                                                   | Claude Code 详细架构手册（共享 `users` 表、T-Coin 状态机、SSE 协议、错题导出） |
| [../README.md](../README.md)                                                                   | 产品简介、技术栈、本地启动与安全设计概览                                       |
| [../DESIGN.md](../DESIGN.md)                                                                   | 全站设计系统单一事实源（令牌、动效、状态徽章与交互约定）                       |
| [../CHANGELOG.md](../CHANGELOG.md)                                                             | 版本演进记录（注意产品版本号以 `package.json` 为准）                           |
| [ai-delivery/README.md](ai-delivery/README.md)                                                 | 规格驱动交付索引（`Foundation V3` PRD / Roadmap / `S01`~`S04` 终态交接）       |
| [specs/next-stage-free-mode-deepening.spec.md](specs/next-stage-free-mode-deepening.spec.md)   | 下一阶段免费模式深化规划草案（`DRAFT`，待评审）                                |
| [testing/2026-10-03-deps-regression-fullrun.md](testing/2026-10-03-deps-regression-fullrun.md) | 依赖全量回归测试记录                                                           |

## 目录地图

- **`docs/ai-delivery/`**：现行规格体系（`prd/`、`roadmap/`、`stages/` 设计书、`handoffs/` 终态交接、`design/`、`ux/`、`traceability/`）；已封板历史过程文件（`audits/`、`prompts/`、`tasks/`）归档于 `docs/ai-delivery/archive/`。
- **`docs/specs/`**：下一阶段草案（`next-stage-free-mode-deepening.spec.md`）。
- **`docs/testing/`** & **`docs/ui-polish/`**：全量回归记录与 UI 走查规则/台账。
- **`docs/archive/`**：`legacy/` 为早期背景文档（`BRD.md`、`PRD.md`、`ARCHITECTURE.md` 与早期 `stages/`，冲突时以 `ai-delivery/` 为准）；`samples/` 为历史业务测试样本二进制文件。
