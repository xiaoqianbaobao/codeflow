# CodeFlow

CodeFlow 是一个面向企业与技术团队的 AI 编程工具项目，当前仓库处于“产品设计已收敛、Windows MVP 实施准备中”的阶段。

## 仓库约定

> 提交前请先确认以下目录归属，避免把本地产物带入仓库，或漏掉项目级工作流配置。

- `.trae/skills/`：项目级工作流技能与约束，属于仓库正式内容，必须入库并随项目一起版本化维护。
- `.superpowers/`：仓库根目录下的本地私有目录，按需创建，只存放本机 brainstorming / 过程产物，必须保持忽略，不属于仓库正式内容；当前已通过 `.gitignore` 排除。

## 当前阶段

- 已完成产品方向、核心能力和技术架构的第一轮设计沉淀。
- 已明确 Windows 优先、Tauri 原生桌面客户端、DeepSeek / OpenAI 兼容模型接入的路线。
- 已产出可执行的 Windows MVP 设计说明，但当前仓库仍无可运行的应用工程骨架，应用源码搭建尚未开始。
- `origin` 已配置，当前状态为待首次推送。

## 仓库当前内容

- `CodeFlow_PRD.md`：产品需求与路线图草案。
- `CodeFlow_TechDesign.md`：技术架构与实现方案草案。
- `docs/superpowers/specs/`：当前确认过的规格说明文档。
- `docs/superpowers/plans/`：实施计划与仓库初始化计划。
- `docs/progress/`：按日期维护的项目日报与推进记录。
- `CHANGELOG.md`：提交前更新的变更摘要，按已使用的栏目整理当前可提交内容，例如“新增 / 变更 / 修复”。
- `.trae/skills/`：项目内工作流技能与约束。

## 行尾策略约定

- 仓库内已纳入版本控制的常见文本文件统一使用 `LF` 行尾。
- 仅 Windows 原生命令脚本 `*.bat`、`*.cmd`、`*.ps1` 保持 `CRLF`，以兼顾本地 shell 兼容性。
- 具体规则以仓库根目录的 `.gitattributes` 为准；新增常见文本类型时，应同步补充对应规则。
- `.superpowers/` 属于本地私有目录，不应作为仓库正式内容提交，也不应通过手动转换行尾绕过忽略规则。

## 首个 Windows MVP 目标

首个 MVP 目标是交付一个可在 Windows 本地运行的桌面客户端，验证 CodeFlow 的端到端核心工作流。

范围聚焦：

- 打开本地工作区并浏览文件树。
- 在编辑区打开与编辑代码文件。
- 配置一个 OpenAI 兼容模型提供方并完成流式 AI 对话。
- 对选中代码执行 Inline Edit，支持预览与应用。
- 跑通一个带用户确认的最小 Agent 工作流。
- 在底部面板执行终端命令并查看输出结果。

建议技术基线：

- 桌面壳：Tauri v2
- 前端：React + TypeScript
- 原生核心：Rust
- 编辑器：Monaco

## 阅读顺序

如果你是第一次进入这个仓库，建议按下面顺序了解当前状态；当前仓库以设计与治理文档为主，尚无可直接运行的工程骨架：

1. 先查看 `CodeFlow_PRD.md` 与 `CodeFlow_TechDesign.md`，理解产品目标和技术边界。
2. 接着阅读 `docs/superpowers/specs/2026-05-26-codeflow-windows-mvp-design.md` 与 `docs/superpowers/plans/2026-05-26-repository-bootstrap-and-logging.md`，了解已确认的 MVP 设计与初始化计划。
3. 再通读本页其余章节，确认目录职责、协作约定与文档更新要求。
4. 准备提交改动前，同步更新 `CHANGELOG.md` 与当天的 `docs/progress/YYYY-MM-DD.md`。

## 贡献约定

- 小步提交：每次可提交的内容，都应在提交前按 `CHANGELOG.md` 当前使用的栏目整理记录。
- 每日留痕：当天有设计、计划、实现或仓库治理推进时，都应更新对应日期的 `docs/progress/YYYY-MM-DD.md`。
- 阶段同步：当项目阶段、目录结构、里程碑状态或使用方式发生明显变化时，同步更新 `README.md`。
- 保持仓库纯净：本地私有过程产物、缓存、日志和密钥文件继续遵守根目录配置文件中的忽略规则。

## 文档维护规则

- `README.md`：当项目阶段、仓库结构、里程碑状态或使用方式发生明显变化时更新。
- `CHANGELOG.md`：提交前按当前使用的栏目整理可提交内容；若仓库中尚未存在该文件，应在首次正式提交前补齐。
- 日报：按日期维护到 `docs/progress/YYYY-MM-DD.md`，至少记录当日完成项、阻塞项和下一步计划。

## 当前结论

这个仓库目前是一个以 PRD、技术设计、MVP 规格和实施计划为核心的设计先行仓库；`origin` 已配置，待首次推送，下一阶段重点是启动 Windows MVP 的工程骨架与基础开发流程。
