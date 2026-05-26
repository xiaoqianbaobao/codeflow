# CodeFlow — AI 编程工具产品设计文档

> **版本：** v0.9.0-draft　**状态：** REVIEW　**目标发布：** Windows MVP Q3 2025
> **负责团队：** Platform / AI Infra　**内部文档，请勿对外传播**

---

## 目录

1. [产品愿景与定位](#1-产品愿景与定位)
2. [技术架构设计](#2-技术架构设计)
3. [多智能体编排](#3-多智能体编排)
4. [核心功能规格](#4-核心功能规格)
5. [模型层与私有化](#5-模型层与私有化)
6. [团队协作能力](#6-团队协作能力)
7. [客户端设计](#7-客户端设计)
8. [发布路线图](#8-发布路线图)
9. [技术选型](#9-技术选型)
10. [风险与对策](#10-风险与对策)
11. [成功指标](#11-成功指标)
12. [附录](#12-附录)

---

## 1. 产品愿景与定位

### 核心命题

市面上现有 AI 编程工具（Trae、Cursor、Copilot）均以 Claude / GPT 系列为核心，对 DeepSeek V4 的深度适配几乎空白；同时企业内网模型接入、团队级权限管理、Windows 原生体验三块均存在明显缺口。

**CodeFlow** 的定位：基于 DeerFlow 2.0 多智能体架构 × DeepSeek V4 代码能力，构建面向企业的 AI 编程工具，支持私有化模型接入、团队协作、Windows 优先 / Mac 跟进。

### 目标用户

| 用户群体 | 核心诉求 |
|---|---|
| **企业开发团队** | 接入内部私有模型、数据合规、代码不出域 |
| **独立开发者 / 技术负责人** | 极致 AI 编程效率、Windows 工作流、低延迟本地运行 |
| **AI 工程师 / ML 团队** | Python/Jupyter 环境下推理链与代码工具协同 |

### 竞品差异化分析

| 维度 | Cursor / Trae | GitHub Copilot | **CodeFlow** |
|---|---|---|---|
| DeepSeek V4 适配 | ❌ 弱 | ❌ 无 | ✅ 深度优化 |
| 私有/内网模型接入 | ❌ 不支持 | ❌ 不支持 | ✅ 一键配置 |
| 团队权限管理 | ❌ 无 | ✅ 企业版有 | ✅ 完整支持 |
| 多智能体编排 | ⚠️ 基础 | ❌ 无 | ✅ DeerFlow 架构 |
| Windows 原生体验 | ⚠️ Electron | ✅ VS Code | ✅ Tauri 原生 |
| 中国区可用性 | ⚠️ 受限 | ❌ 受限 | ✅ 完全可用 |
| 安装包体积 | ~200MB | ~200MB | **<15MB** |

---

## 2. 技术架构设计

### 整体架构分层

```
┌─────────────────────────────────────────────────────┐
│                    UI Layer                          │
│  Windows Client (Tauri)  │  Mac Client  │  Web Team  │
└───────────────────────────┬─────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────┐
│                   Harness Layer                      │
│  Supervisor │ Planner │ Coder │ Reviewer │ Executor  │
│                    Debug Agent                       │
└───────────────────────────┬─────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────┐
│                    Tool Layer                        │
│  FileSystem │ Terminal │ Git │ LSP │ Browser │ Test  │
│                   MCP Extensions                     │
└───────────────────────────┬─────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────┐
│                   Model Layer                        │
│  DeepSeek V4 (Default) │ Internal Model │ Ollama    │
└───────────────────────────┬─────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────┐
│                  Platform Layer                      │
│     Auth/SSO │ Team Config │ Audit Log │ Analytics   │
└─────────────────────────────────────────────────────┘
```

### Harness 核心设计原则

1. **任务分解先于执行**：所有用户指令先经由 Supervisor + Planner 生成任务图（Task DAG），再分发到专项 Agent，避免单 Agent 上下文污染。

2. **工具调用标准化**：所有工具通过 MCP（Model Context Protocol）协议注册，支持运行时热插拔，企业可自定义内部工具节点。

3. **透明推理链**：每一步 Agent 动作和工具调用均记录到可审计的 Action Log，团队管理员可查看完整执行轨迹。

4. **确定性回滚**：文件系统操作前自动生成 checkpoint，支持一键回滚任意历史状态。

---

## 3. 多智能体编排

参考 DeerFlow 2.0 的 Researcher → Writer 模式，CodeFlow 将编程工作流拆解为六个专职 Agent，每个 Agent 拥有独立的系统提示、工具权限和输出 Schema。

### Agent 设计规格

| Agent | 职责 | 主要工具 | 输出格式 |
|---|---|---|---|
| **Supervisor** | 接收用户指令，判断任务类型，调度其他 Agent，合并最终结果 | All | Task DAG JSON |
| **Planner** | 将复杂任务分解为有序步骤列表，标注依赖关系和风险点 | Read files, Search | Step List Markdown |
| **Coder** | 根据步骤生成、编辑、重构代码，支持多文件协同修改 | Read/Write files, LSP, Git | Unified Diff / New Files |
| **Reviewer** | 对 Coder 输出进行静态分析、安全检查、代码风格审查 | Read files, Lint, SAST | Review Report JSON |
| **Executor** | 执行终端命令、测试、构建，收集结果并反馈 | Terminal, Test Runner | Execution Result JSON |
| **Debug Agent** | 分析错误栈、日志、测试失败，定位根因并提出修复方案 | Read logs, Search docs, LSP | Root Cause + Fix Diff |

### 典型工作流示例

用户输入：*"帮我给 UserService 加一个基于 JWT 的登录接口，包含单元测试"*

```
Task: implement-jwt-login
  → subtask[1] Planner:   分析 UserService 现有结构、依赖
  → subtask[2] Coder:     生成 login() 方法 + JWT 签发逻辑
  → subtask[3] Coder:     生成 test_login.py 单元测试
  → subtask[4] Reviewer:  检查 JWT secret 处理、SQL注入风险
  → subtask[5] Executor:  运行测试，确认 pass
  → subtask[6] Supervisor: 汇总结果，呈现给用户
```

---

## 4. 核心功能规格

### P0 — MVP 必有功能

| 功能 | 描述 | 备注 |
|---|---|---|
| **AI Chat Panel** | 侧边栏对话，支持多轮上下文、代码引用、图片粘贴 | DeepSeek V4 长上下文优化 |
| **Inline Edit** | 选中代码 → 指令编辑，diff 预览后一键应用 | 支持 Ctrl+K 快捷键 |
| **Agent Mode** | 全自动多 Agent 执行复杂任务，实时展示执行步骤 | 可随时暂停/介入 |
| **文件树感知** | 自动索引项目结构，智能选取相关文件加入上下文 | 基于 LSP + AST |
| **Terminal 集成** | 内置终端，Agent 可直接执行命令，结果回流对话 | 沙箱隔离可选 |
| **模型配置 UI** | 界面配置 API Key、Base URL、模型名称 | 支持 OpenAI 兼容格式 |
| **快捷键系统** | 全键盘操作，熟悉 Cursor/VSCode 的用户零学习成本 | 可自定义绑定 |

### P1 — 重要增强功能

| 功能 | 描述 | 版本 |
|---|---|---|
| **Git 集成** | 查看 diff、生成 commit message、PR 描述一键生成 | v1.1 |
| **代码库 RAG** | 向量化整个代码库，语义检索相关代码片段 | v1.1 |
| **测试生成** | 根据函数签名 + 实现自动生成单元测试，支持 pytest/jest | v1.1 |
| **文档生成** | 自动为函数/模块生成 docstring 和 README 片段 | v1.2 |
| **MCP 插件市场** | 内置常用 MCP 工具（数据库查询、Jira、Confluence、K8s） | v1.2 |
| **审计日志** | 记录所有 AI 操作日志，管理员可查看/导出 | v1.1 |

### P2 — 差异化高级功能

- **多模型并行对比**：同一任务同时调用 DeepSeek + 内部模型，并排对比输出质量，辅助模型评估。
- **长期记忆（Memory）**：记住团队编码规范、历史决策、偏好设置，跨会话持续学习团队风格。
- **AI 使用统计面板**：Token 消耗、任务成功率、最常用功能等数据可视化，支持按用户/项目分组。
- **Prompt 模板库**：团队共享 Prompt 模板，一键复用最佳实践指令，支持版本管理。

---

## 5. 模型层与私有化

> **企业核心诉求**：代码不出域、自主选择模型、按需扩容。CodeFlow 设计为模型无关（Model-Agnostic），所有模型通过统一的 `ModelProvider` 接口接入。

### 支持的模型接入方式

| 接入方式 | 说明 |
|---|---|
| **DeepSeek V4（默认）** | 官方 API，开箱即用。支持 128K 上下文，代码能力 Benchmark 超 GPT-4o。针对 FIM（Fill-In-the-Middle）补全做专项优化。 |
| **企业内部模型** | 填入内网 Base URL + API Key 即可接入任何 OpenAI 兼容接口。支持自签名证书、代理设置、请求头自定义（适配内网鉴权）。 |
| **Ollama 本地模型** | 自动检测本地 Ollama 服务，列出可用模型，支持 Qwen2.5-Coder、CodeLlama、Deepseek-Coder-V2 等。 |
| **多模型路由** | 管理员可配置路由规则：如「代码生成→内部模型，文档撰写→DeepSeek」，实现按任务类型的模型分流。 |
| **数据安全** | 内部模型模式下，所有请求仅在内网流转，不经过 CodeFlow 服务器。客户端直连模型 API，零中间商。 |

### 配置文件结构

配置存储于本地 `~/.codeflow/config.json`，API Key 加密存储于 OS Keychain。

```json
{
  "models": [
    {
      "id": "deepseek-v4",
      "name": "DeepSeek V4",
      "baseUrl": "https://api.deepseek.com/v1",
      "apiKey": "sk-...",
      "contextWindow": 131072,
      "isDefault": true
    },
    {
      "id": "internal-llm",
      "name": "公司内部模型",
      "baseUrl": "http://ai.internal.company.com/v1",
      "apiKey": "Bearer ${env:INTERNAL_TOKEN}",
      "proxy": "http://proxy.company.com:8080",
      "tlsInsecure": false
    }
  ],
  "routing": {
    "coder": "internal-llm",
    "reviewer": "deepseek-v4"
  }
}
```

---

## 6. 团队协作能力

### 团队管理台（Web）

| 模块 | 功能描述 |
|---|---|
| **成员管理** | 邀请成员、分配角色（Admin / Developer / Viewer），支持 SSO（LDAP、企业微信、飞书） |
| **统一配置下发** | 管理员配置的模型、工具、Prompt 模板自动同步到团队所有客户端，无需每人手动设置 |
| **审计与合规** | 所有 AI 操作记录（操作人、时间、输入摘要、文件变更）可查询导出，满足企业合规需求 |
| **用量配额控制** | 按成员/部门设置 Token 配额，超限自动降级到内部模型，防止 API 费用失控 |

### 团队知识库

- **编码规范文档**：上传团队代码规范 PDF/Markdown，AI 自动遵循规范生成代码
- **共享 Prompt 模板**：团队沉淀最佳实践指令，成员一键复用
- **项目上下文**：配置项目架构描述，减少 AI 幻觉，提升代码准确性
- **Review Checklist**：自定义 Reviewer Agent 的检查项，如「必须使用 async/await」「禁止硬编码密钥」

---

## 7. 客户端设计

### Windows 客户端规格

客户端基于 **Tauri v2**（Rust + WebView2）构建，提供原生 Windows 体验，安装包体积 < 15MB，启动时间 < 1.5s。

**界面布局（参考 Cursor 三栏设计）：**

| 区域 | 规格 |
|---|---|
| **左侧文件树区（280px）** | 项目目录浏览、文件搜索、Git 状态图标叠加、拖拽管理。底部固定显示 AI 活动状态指示器。 |
| **中央编辑区（flex-grow）** | Monaco Editor 内核，支持多 Tab、分屏、Diff 视图。AI Inline Edit 直接在光标位置触发（Ctrl+K）。 |
| **右侧 AI Panel（380px）** | 多轮对话、Agent 执行步骤可视化、代码变更预览、快速操作按钮组。可折叠。 |
| **底部 Terminal（可调高）** | 内置 Windows Terminal 风格终端（PowerShell / CMD / WSL），支持多 Tab。Agent 执行命令时高亮显示。 |
| **Command Palette（Ctrl+Shift+P）** | 全局指令入口，支持模糊搜索所有功能、切换模型、快速执行 AI 任务。 |

**Windows 特有优化：**
- 原生 Windows 通知集成（任务完成、构建失败提示）
- 系统托盘驻留，支持后台任务不中断
- Windows Hello 生物识别解锁（保护 API Key）
- 企业 Group Policy 支持（统一配置下发）
- Windows Defender 安全扫描白名单机制

### Mac 客户端跟进规划

Mac 版本复用 Tauri 同一代码库，**仅需适配系统 API 层**（Keychain → macOS Keychain Services，通知 → macOS Notification Center，安全 → Touch ID）。预计在 Windows v1.0 发布后 **8 周内**发布 Mac Beta。

---

## 8. 发布路线图

### Phase 1 · 8 周 — Windows MVP（v0.1）

核心编辑器集成、DeepSeek V4 对话、Inline Edit、基础 Agent Mode（Planner+Coder）、模型配置 UI。
- 目标：内部小团队试用，收集可用性反馈
- 交付物：Windows 安装包、基础 Agent 编排、模型配置 UI

### Phase 2 · +6 周 — 团队版 Beta（v0.5）

完整 6 Agent 编排、私有模型接入、团队管理台 Web 端、审计日志、Git 集成、代码库 RAG。
- 目标：50 人团队公测
- 交付物：团队管理台、私有模型配置、审计日志导出

### Phase 3 · +6 周 — Windows 正式版（v1.0）

MCP 插件市场、Prompt 模板库、用量统计面板、测试自动生成、文档生成、长期记忆。性能优化：启动 <1.5s，首 Token <800ms。
- 目标：对外发布，开始商业化
- 交付物：完整功能集、性能 SLA、企业部署文档

### Phase 4 · +8 周 — Mac 版本（v1.1）

macOS 原生适配，复用 Windows 核心功能，增加 Touch ID 解锁、Spotlight 集成。同期发布 VSCode Extension 版本。

### Phase 5 · 持续迭代

多模型并行对比、CI/CD 集成、架构图自动生成、安全扫描（SAST）深度集成、多智能体自主调试循环优化。

---

## 9. 技术选型

| 层级 | 选型 | 理由 |
|---|---|---|
| 桌面框架 | **Tauri v2** | Rust 后端安全可靠，WebView2 渲染，安装包 <15MB（Electron 通常 200MB+） |
| 前端 | **React 19 + TypeScript** | 团队熟悉度高，组件生态成熟，Vite 热更新快 |
| 代码编辑器 | **Monaco Editor** | VSCode 同款，LSP 支持完善，语法高亮覆盖 100+ 语言 |
| Agent 编排 | **自研 Harness**（参考 LangGraph） | DeerFlow 2.0 的 DAG 调度模式移植，避免第三方框架黑盒 |
| 向量数据库 | **LanceDB**（本地嵌入） | 纯本地运行，无需外部服务，支持代码库 RAG |
| LSP 协议 | **tower-lsp**（Rust） | 集成在 Tauri 后端，支持 Python/TS/Go/Rust 等主流语言 |
| 团队后端 | **Rust（Axum）+ PostgreSQL** | 高性能 API，配置同步低延迟，类型安全 |
| 部署方式 | **Docker Compose / K8s Helm** | 企业可私有化部署团队后端，也可使用 SaaS 版 |

---

## 10. 风险与对策

| 风险 | 等级 | 对策 |
|---|---|---|
| DeepSeek API 不稳定 / 限速 | 🟡 中 | 模型路由支持自动降级（fallback 到 Ollama 本地模型）；重试机制 + 指数退避 |
| Agent 自主执行破坏代码库 | 🔴 高 | 所有文件写入前强制 checkpoint；高风险操作（删除/重命名）需用户确认；沙箱模式 |
| 企业内网模型接入复杂度高 | 🟡 中 | 提供一键测试连接功能；详细错误诊断（证书/代理/鉴权逐一排查）；内网部署向导文档 |
| Windows WebView2 兼容性 | 🟢 低 | 安装包内嵌 WebView2 运行时，不依赖系统版本；支持 Windows 10 20H2+ |
| 上下文窗口超限导致截断 | 🟡 中 | 智能上下文压缩（保留最近变更 + AST 关键节点）；超限时自动提示用户 |
| 竞品快速跟进（Cursor 等） | 🟡 中 | 深化企业私有化壁垒；持续优化 DeepSeek 专项适配；抢先积累团队用户黏性 |

---

## 11. 成功指标

### 产品指标（MVP 验收标准）

| 指标 | 目标值 |
|---|---|
| 首 Token 延迟 | DeepSeek V4 接入 P95 < 800ms |
| Agent 任务成功率 | 简单编码任务（<50行）> 85% |
| 用户满意度 | 内测 NPS > 40，周留存率 > 60% |
| 模型接入成功率 | 内部模型首次配置成功率 > 90% |

### 业务指标（v1.0 目标）

- 日活开发者（DAU）：**200+**（内部团队）
- 每用户日均 AI 交互次数：**≥ 30 次**
- 团队付费转化率：**≥ 35%**（从免费 MVP 到团队版）
- 企业私有部署客户：**3+**（v1.0 后 3 个月内）

---

## 12. 附录

### DeerFlow 2.0 架构借鉴点

- **Supervisor-Worker 模式**：DeerFlow 用 Supervisor 调度 Researcher+Writer，CodeFlow 扩展为 6 Agent 的编程工作流
- **Human-in-the-Loop**：DeerFlow 的人工介入检查点机制，直接移植到 Agent 执行高风险步骤前的确认流程
- **工具调用标准化**：DeerFlow 的 Tool Registry 设计，扩展为兼容 MCP 协议的工具插件系统
- **流式输出处理**：DeerFlow 的 SSE 流式结果处理，适配到 Terminal + Chat 双通道展示

### DeepSeek V4 专项优化点

- FIM（Fill-In-the-Middle）补全专项优化，用于 Inline 代码补全，延迟优于标准 Chat API
- 利用 128K 上下文窗口传入完整项目子图，减少分块召回误差
- DeepSeek 推理模式（Thinking）用于 Planner Agent，提升复杂任务分解质量
- 针对 DeepSeek 的 System Prompt 格式做专项 Prompt 工程，避免常见的指令遗忘问题

### 待决策事项

| 议题 | 选项 | 状态 |
|---|---|---|
| 定价模式 | 个人免费 + 团队订阅 / 按 Token 计费 | ⏳ 待讨论 |
| 团队后端部署 | 纯 SaaS / 支持私有化 / 两者兼顾 | ⏳ 待讨论 |
| VSCode 插件优先级 | 与 Windows 客户端同期 / v1.1 跟进 | ⏳ 待讨论 |
| 开源策略 | 全闭源 / 核心引擎开源 + 商业授权 | ❓ 未定 |

---

*CodeFlow PRD v0.9.0-draft · 基于 DeerFlow 2.0 架构设计 · DeepSeek V4 深度适配*
*内部文档，请勿对外传播*
