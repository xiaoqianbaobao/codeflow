# CodeFlow — 技术方案设计文档

> **版本：** v0.8.0-draft　**状态：** 技术评审中　**更新日期：** 2025-06
> **作者：** Platform / AI Infra Team　**内部文档，请勿对外传播**

---

## 目录

1. [技术目标与约束](#1-技术目标与约束)
2. [整体架构](#2-整体架构)
3. [客户端架构（Tauri）](#3-客户端架构tauri)
4. [Harness 编排引擎](#4-harness-编排引擎)
5. [Agent 实现规格](#5-agent-实现规格)
6. [Tool Layer 工具调用层](#6-tool-layer-工具调用层)
7. [模型接入层](#7-模型接入层)
8. [代码库索引与 RAG](#8-代码库索引与-rag)
9. [团队后端服务](#9-团队后端服务)
10. [数据存储设计](#10-数据存储设计)
11. [安全设计](#11-安全设计)
12. [性能设计](#12-性能设计)
13. [部署方案](#13-部署方案)
14. [接口规范](#14-接口规范)
15. [测试策略](#15-测试策略)

---

## 1. 技术目标与约束

### 核心技术目标

| 目标 | 量化指标 |
|---|---|
| 首 Token 延迟 | P95 < 800ms（DeepSeek V4，国内节点） |
| 客户端启动时间 | 冷启动 < 1.5s，热启动 < 300ms |
| 安装包体积 | Windows 安装包 < 15MB |
| Agent 任务执行 | 简单任务端到端 < 30s，复杂任务有进度反馈 |
| 内存占用 | 空闲状态 < 150MB RAM |
| 代码库索引 | 10 万行代码库首次索引 < 60s |
| 离线可用性 | 模型切换为 Ollama 后，核心功能 100% 离线可用 |

### 技术约束

- **平台优先级**：Windows 10 20H2+ 首发，macOS 12+ 后续跟进，复用 ≥ 90% 代码
- **模型无关性**：所有模型通过统一 Provider 接口调用，不硬编码任何模型 SDK
- **零服务器依赖（个人版）**：个人用户无需部署后端，客户端直连模型 API
- **数据不出域（企业版）**：内部模型配置下，所有请求本地发起，不经过 CodeFlow 服务器
- **编辑器内核**：采用 Monaco Editor，不自研编辑器核心

---

## 2. 整体架构

### 系统上下文图

```
                    ┌──────────────────────────────────┐
                    │         用户工作站                 │
                    │                                  │
                    │  ┌────────────────────────────┐  │
                    │  │     CodeFlow Client         │  │
                    │  │  (Tauri: Rust + WebView2)   │  │
                    │  │                            │  │
                    │  │  ┌──────┐  ┌───────────┐  │  │
                    │  │  │ UI   │  │  Harness  │  │  │
                    │  │  │React │  │  Engine   │  │  │
                    │  │  └──────┘  └─────┬─────┘  │  │
                    │  │                  │        │  │
                    │  │  ┌───────────────▼──────┐ │  │
                    │  │  │   Tool Executor      │ │  │
                    │  │  │ (FS/Terminal/Git/LSP) │ │  │
                    │  │  └──────────────────────┘ │  │
                    │  └────────────┬───────────────┘  │
                    │               │                  │
                    └───────────────┼──────────────────┘
                                    │
              ┌─────────────────────┼──────────────────────┐
              │                     │                      │
              ▼                     ▼                      ▼
   ┌─────────────────┐  ┌─────────────────────┐  ┌──────────────────┐
   │  DeepSeek API   │  │  企业内部模型 API    │  │  CodeFlow Team   │
   │  (公网/专线)    │  │  (内网 OpenAI 兼容) │  │  Backend (可选)  │
   └─────────────────┘  └─────────────────────┘  └──────────────────┘
```

### 进程模型

```
CodeFlow 进程树
├── main process (Rust/Tauri)          # 主进程：窗口管理、IPC 路由、原生 API
│   ├── harness-engine (async runtime)  # Tokio 异步运行时，Agent 编排
│   ├── lsp-server (子进程)             # 语言服务器，按需启动
│   ├── terminal-pty (子进程)           # 伪终端，PowerShell/CMD/WSL
│   └── indexer-worker (线程池)         # 代码库向量索引，后台运行
└── renderer process (WebView2)        # 渲染进程：React UI
    ├── monaco-editor                  # 代码编辑器
    ├── chat-panel                     # AI 对话面板
    └── agent-visualizer               # Agent 执行步骤可视化
```

---

## 3. 客户端架构（Tauri）

### 为什么选 Tauri v2

| 对比项 | Electron | Tauri v2 | 优势说明 |
|---|---|---|---|
| 安装包体积 | ~200MB | **<15MB** | 复用系统 WebView2，不内嵌 Chromium |
| 内存基线 | ~300MB | **~80MB** | Rust 主进程轻量，无 Node.js 运行时 |
| 启动速度 | 3-5s | **<1.5s** | 原生启动，无 JS 引擎初始化开销 |
| 安全性 | 沙箱弱 | **强沙箱** | Rust 内存安全，细粒度 API 权限控制 |
| 系统集成 | 一般 | **原生** | 直接调用 Windows API，Keychain，通知 |

### 目录结构

```
codeflow/
├── src-tauri/                    # Rust 主进程
│   ├── src/
│   │   ├── main.rs               # 入口，窗口初始化
│   │   ├── commands/             # Tauri IPC 命令处理
│   │   │   ├── model.rs          # 模型调用命令
│   │   │   ├── fs.rs             # 文件系统命令
│   │   │   └── terminal.rs       # 终端命令
│   │   ├── harness/              # Agent 编排引擎
│   │   │   ├── supervisor.rs
│   │   │   ├── planner.rs
│   │   │   ├── coder.rs
│   │   │   ├── reviewer.rs
│   │   │   ├── executor.rs
│   │   │   └── debug_agent.rs
│   │   ├── tools/                # 工具实现
│   │   │   ├── filesystem.rs
│   │   │   ├── terminal.rs
│   │   │   ├── git.rs
│   │   │   └── lsp_client.rs
│   │   ├── model/                # 模型 Provider
│   │   │   ├── provider.rs       # Provider trait
│   │   │   ├── deepseek.rs
│   │   │   └── openai_compat.rs
│   │   ├── indexer/              # 代码库 RAG
│   │   │   ├── chunker.rs
│   │   │   ├── embedder.rs
│   │   │   └── lancedb.rs
│   │   └── config/               # 配置管理
│   │       ├── model_config.rs
│   │       └── keychain.rs
│   └── Cargo.toml
├── src/                          # React 前端
│   ├── components/
│   │   ├── Editor/               # Monaco 编辑器封装
│   │   ├── ChatPanel/            # AI 对话面板
│   │   ├── FileTree/             # 文件树
│   │   ├── Terminal/             # 终端组件
│   │   └── AgentVisualizer/      # Agent 步骤可视化
│   ├── stores/                   # Zustand 状态管理
│   ├── hooks/                    # 自定义 Hook
│   └── lib/
│       └── tauri-bridge.ts       # Tauri IPC 封装
└── package.json
```

### IPC 通信设计

前端（React）与后端（Rust）通过 Tauri IPC 通信，所有命令类型安全：

```typescript
// src/lib/tauri-bridge.ts
import { invoke } from '@tauri-apps/api/core';
import { listen } from '@tauri-apps/api/event';

// 调用模型（流式）
export async function streamChat(params: ChatParams): Promise<void> {
  await invoke('stream_chat', { params });
}

// 监听 Agent 执行事件流
export function onAgentEvent(callback: (event: AgentEvent) => void) {
  return listen<AgentEvent>('agent:event', (e) => callback(e.payload));
}

// 执行终端命令
export async function execCommand(cmd: string): Promise<ExecResult> {
  return invoke('exec_command', { cmd });
}
```

```rust
// src-tauri/src/commands/model.rs
#[tauri::command]
async fn stream_chat(
    params: ChatParams,
    window: tauri::Window,
    state: tauri::State<'_, AppState>,
) -> Result<(), String> {
    let provider = state.model_registry.get_provider(&params.model_id)?;
    let mut stream = provider.stream_chat(params.messages).await?;

    while let Some(chunk) = stream.next().await {
        window.emit("chat:chunk", chunk?).ok();
    }
    window.emit("chat:done", ()).ok();
    Ok(())
}
```

---

## 4. Harness 编排引擎

### 设计思路

参考 DeerFlow 2.0 的 Supervisor-Worker 模式，基于 **有向无环图（DAG）** 调度任务，每个 Agent 是图中的一个节点，边表示数据依赖关系。

```
用户指令
    │
    ▼
┌──────────────┐
│  Supervisor  │  ← 意图理解、任务路由、结果合并
└──────┬───────┘
       │  生成 Task DAG
       ▼
┌──────────────────────────────────────────┐
│                Task DAG                  │
│                                          │
│  ┌─────────┐    ┌─────────┐             │
│  │ Planner │───▶│  Coder  │──┐          │
│  └─────────┘    └─────────┘  │          │
│                               ▼          │
│              ┌─────────┐  ┌──────────┐  │
│              │Reviewer │  │ Executor │  │
│              └────┬────┘  └────┬─────┘  │
│                   │            │        │
│                   ▼            ▼        │
│              ┌─────────────────────┐   │
│              │   Debug Agent       │   │
│              │ (条件触发：失败时)   │   │
│              └─────────────────────┘   │
└──────────────────────────────────────────┘
```

### 核心数据结构

```rust
// src-tauri/src/harness/mod.rs

/// 任务节点
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Task {
    pub id: TaskId,
    pub agent: AgentKind,
    pub input: TaskInput,
    pub depends_on: Vec<TaskId>,
    pub status: TaskStatus,
    pub output: Option<TaskOutput>,
    pub created_at: DateTime<Utc>,
    pub checkpoint: Option<FsCheckpoint>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum AgentKind {
    Supervisor,
    Planner,
    Coder,
    Reviewer,
    Executor,
    Debug,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum TaskStatus {
    Pending,
    Running,
    WaitingHumanApproval(ApprovalRequest),  // Human-in-the-loop
    Completed(TaskOutput),
    Failed(TaskError),
    Cancelled,
}

/// 任务图（DAG）
pub struct TaskGraph {
    tasks: HashMap<TaskId, Task>,
    edges: Vec<(TaskId, TaskId)>,  // (from, to) 依赖边
}

impl TaskGraph {
    /// 拓扑排序，返回可执行的任务列表
    pub fn ready_tasks(&self) -> Vec<TaskId> {
        self.tasks
            .values()
            .filter(|t| {
                t.status == TaskStatus::Pending
                    && t.depends_on.iter().all(|dep| self.is_completed(dep))
            })
            .map(|t| t.id.clone())
            .collect()
    }
}
```

### Supervisor 调度循环

```rust
// src-tauri/src/harness/supervisor.rs

pub async fn run(intent: &str, ctx: &HarnessContext) -> Result<SupervisorOutput> {
    // 1. 意图理解，生成初始 Task DAG
    let dag = plan_task_dag(intent, ctx).await?;

    // 2. 调度循环
    loop {
        let ready = dag.ready_tasks();
        if ready.is_empty() { break; }

        // 并发执行所有可执行任务（无依赖冲突）
        let handles: Vec<_> = ready
            .into_iter()
            .map(|task_id| {
                let task = dag.get(&task_id).clone();
                tokio::spawn(execute_task(task, ctx.clone()))
            })
            .collect();

        for handle in handles {
            let result = handle.await??;
            dag.update_task(result);

            // Human-in-the-loop 检查
            if let TaskStatus::WaitingHumanApproval(req) = &result.status {
                ctx.emit_event(AgentEvent::ApprovalRequired(req.clone()));
                let approved = ctx.wait_approval(&result.id).await?;
                if !approved { dag.cancel_downstream(&result.id); }
            }
        }
    }

    // 3. 汇总结果
    Ok(dag.collect_outputs())
}
```

### Human-in-the-Loop 触发条件

以下操作自动触发人工审批，拦截执行：

```rust
pub fn requires_approval(action: &ToolAction) -> bool {
    matches!(action,
        ToolAction::DeleteFile { .. }
        | ToolAction::RenameFile { .. }
        | ToolAction::ExecuteShell { dangerous: true, .. }
        | ToolAction::GitPush { .. }
        | ToolAction::WriteFile { lines_changed, .. } if *lines_changed > 200
    )
}
```

---

## 5. Agent 实现规格

### Agent 通用接口

```rust
// src-tauri/src/harness/agent.rs

#[async_trait]
pub trait Agent: Send + Sync {
    fn kind(&self) -> AgentKind;
    fn system_prompt(&self, ctx: &ProjectContext) -> String;
    fn allowed_tools(&self) -> Vec<ToolKind>;

    async fn run(&self, input: TaskInput, ctx: &HarnessContext) -> Result<TaskOutput>;
}
```

### Planner Agent

**目标**：将复杂用户意图分解为有序步骤列表，识别文件依赖和潜在风险。

```
System Prompt 核心指令：
- 你是一个代码任务规划专家
- 分析用户意图和当前代码库上下文，输出结构化步骤列表
- 每个步骤需标注：操作类型、目标文件、依赖步骤、风险等级
- 如发现潜在破坏性操作，在步骤中标注 requires_approval: true
- 输出严格遵循 PlanOutput JSON Schema
```

**DeepSeek V4 专项**：启用 Thinking 模式（`<think>` 标签），Planner 的推理质量在复杂任务上提升显著。

```rust
// Planner 调用示例
let plan = model.chat_with_thinking(
    planner_system_prompt(&ctx),
    &[UserMessage(intent)],
    PlanOutputSchema,
).await?;
```

### Coder Agent

**目标**：生成或修改代码，输出 Unified Diff 格式，支持多文件同时修改。

关键设计：
- 上下文窗口优先级：`当前文件(full) > 相关文件(summary) > 项目结构(tree) > 规范文档(chunk)`
- 输出格式强制为 Unified Diff，便于预览和回滚
- FIM（Fill-In-the-Middle）模式用于行内补全，比标准 Chat 延迟低约 40%

```
# FIM 补全请求示例（DeepSeek V4 专用格式）
<｜fim▁begin｜>def calculate_discount(price: float, user_type: str) -> float:
    """计算折扣后价格"""
    <｜fim▁hole｜>
    return discounted_price
<｜fim▁end｜>
```

### Reviewer Agent

**目标**：对 Coder 输出进行安全、质量、规范三维审查。

检查项配置（支持团队自定义）：

```yaml
# ~/.codeflow/review_rules.yaml
security:
  - id: no_hardcoded_secrets
    pattern: "(api_key|password|secret)\\s*=\\s*['\"][^'\"]{8,}"
    severity: critical
  - id: sql_injection_risk
    pattern: "f\"SELECT.*{.*}\""
    severity: high

style:
  - id: require_type_hints
    languages: [python]
    rule: all_functions_must_have_type_hints
  - id: max_function_lines
    max: 50
    severity: warning

custom:                           # 团队自定义规则
  - id: no_print_statements
    pattern: "^\\s*print\\("
    severity: warning
    message: "请使用 logging 替代 print"
```

### Executor Agent

**目标**：在受控环境中执行终端命令，收集结构化结果。

```rust
// src-tauri/src/harness/executor.rs

pub async fn execute_step(step: &ExecutionStep, ctx: &HarnessContext) -> ExecutionResult {
    // 1. 危险命令检测
    if is_dangerous_command(&step.command) {
        return ExecutionResult::blocked("命令包含危险操作，需要人工确认");
    }

    // 2. 创建文件系统 checkpoint
    let checkpoint = FsCheckpoint::create(&step.affected_paths).await?;

    // 3. 执行命令，捕获 stdout/stderr
    let output = pty_exec(&step.command, step.timeout_secs).await?;

    // 4. 解析执行结果（测试通过率、构建错误等）
    let parsed = parse_execution_output(&output, &step.kind);

    // 5. 失败时触发 Debug Agent
    if parsed.has_errors() {
        ctx.spawn_debug_agent(parsed.errors, checkpoint).await;
    }

    parsed
}
```

---

## 6. Tool Layer 工具调用层

### MCP 协议集成

所有工具通过 MCP（Model Context Protocol）标准注册，支持运行时动态加载：

```rust
// src-tauri/src/tools/registry.rs

pub struct ToolRegistry {
    tools: HashMap<String, Box<dyn McpTool>>,
}

impl ToolRegistry {
    /// 注册内置工具
    pub fn register_builtin(&mut self) {
        self.register(FileSystemTool::new());
        self.register(TerminalTool::new());
        self.register(GitTool::new());
        self.register(LspTool::new());
        self.register(SearchTool::new());
        self.register(BrowserTool::new());
    }

    /// 加载外部 MCP 插件（stdio 或 SSE 传输）
    pub async fn load_plugin(&mut self, config: &McpPluginConfig) -> Result<()> {
        let client = McpClient::connect(config).await?;
        let tools = client.list_tools().await?;
        for tool in tools {
            self.register(McpProxyTool::new(client.clone(), tool));
        }
        Ok(())
    }
}
```

### 内置工具规格

#### FileSystem Tool

```rust
pub enum FsOperation {
    ReadFile { path: PathBuf },
    WriteFile { path: PathBuf, content: String, create_checkpoint: bool },
    ListDirectory { path: PathBuf, recursive: bool, ignore_patterns: Vec<String> },
    SearchInFiles { query: String, path: PathBuf, file_types: Vec<String> },
    ApplyDiff { diff: UnifiedDiff },
}

// 写入前自动 checkpoint
impl FileSystemTool {
    async fn write_with_checkpoint(&self, path: &Path, content: &str) -> Result<CheckpointId> {
        let checkpoint = FsCheckpoint {
            id: Uuid::new_v4(),
            original_content: fs::read_to_string(path).await.ok(),
            path: path.to_owned(),
            timestamp: Utc::now(),
        };
        self.checkpoint_store.save(&checkpoint).await?;
        fs::write(path, content).await?;
        Ok(checkpoint.id)
    }
}
```

#### Terminal Tool

```rust
// 伪终端（PTY）实现，支持 Windows PowerShell / WSL / CMD
pub struct TerminalTool {
    pty: portable_pty::PtyPair,
    history: VecDeque<CommandRecord>,
}

impl TerminalTool {
    pub async fn exec(&mut self, cmd: &str, timeout: Duration) -> ExecResult {
        // 危险命令检测
        let risk = assess_command_risk(cmd);
        if risk == RiskLevel::Critical {
            return ExecResult::blocked(format!("高危命令已拦截: {}", cmd));
        }

        // 写入 PTY，读取输出
        self.pty.master.write_all(format!("{}\n", cmd).as_bytes())?;
        let output = self.read_until_prompt(timeout).await?;

        ExecResult { stdout: output, exit_code: self.last_exit_code(), risk }
    }
}
```

#### LSP Client

```rust
// 集成语言服务器，提供代码智能功能
pub struct LspClient {
    servers: HashMap<LangId, LspServerProcess>,
}

impl LspClient {
    pub async fn get_diagnostics(&self, file: &Path) -> Vec<Diagnostic> { .. }
    pub async fn get_definition(&self, file: &Path, pos: Position) -> Option<Location> { .. }
    pub async fn get_references(&self, file: &Path, pos: Position) -> Vec<Location> { .. }
    pub async fn get_symbols(&self, file: &Path) -> Vec<DocumentSymbol> { .. }

    /// 提取文件 AST 摘要（用于上下文压缩）
    pub async fn get_ast_summary(&self, file: &Path) -> AstSummary {
        let symbols = self.get_symbols(file).await;
        AstSummary {
            functions: symbols.iter().filter(|s| s.kind == Function).cloned().collect(),
            classes: symbols.iter().filter(|s| s.kind == Class).cloned().collect(),
            imports: self.extract_imports(file).await,
        }
    }
}
```

---

## 7. 模型接入层

### Provider 抽象

```rust
// src-tauri/src/model/provider.rs

#[async_trait]
pub trait ModelProvider: Send + Sync {
    fn id(&self) -> &str;
    fn name(&self) -> &str;
    fn context_window(&self) -> usize;

    /// 标准对话（流式）
    async fn stream_chat(
        &self,
        messages: Vec<Message>,
        params: ChatParams,
    ) -> Result<Pin<Box<dyn Stream<Item = Result<ChatChunk>>>>>;

    /// FIM 代码补全（DeepSeek 专用，回退到标准 Chat）
    async fn fim_complete(
        &self,
        prefix: &str,
        suffix: &str,
        params: FimParams,
    ) -> Result<String> {
        // 默认实现：构造 FIM prompt，调用 stream_chat
        let prompt = format!("<｜fim▁begin｜>{}<｜fim▁hole｜>{}<｜fim▁end｜>", prefix, suffix);
        self.stream_chat(vec![Message::user(prompt)], params.into()).await
    }

    /// 带推理链的对话（DeepSeek Thinking 模式）
    async fn chat_with_thinking(
        &self,
        system: &str,
        messages: &[Message],
        schema: Option<JsonSchema>,
    ) -> Result<ThinkingOutput> {
        // 默认回退到标准 chat
        let output = self.stream_chat(messages.to_vec(), ChatParams::default()).await?;
        Ok(ThinkingOutput { thinking: None, content: output.collect().await? })
    }

    /// 连通性测试
    async fn health_check(&self) -> Result<HealthStatus>;
}
```

### DeepSeek V4 Provider

```rust
// src-tauri/src/model/deepseek.rs

pub struct DeepSeekProvider {
    client: reqwest::Client,
    config: DeepSeekConfig,
}

impl DeepSeekProvider {
    async fn stream_chat_inner(&self, req: ChatRequest) -> Result<impl Stream<Item = ChatChunk>> {
        let resp = self.client
            .post(format!("{}/chat/completions", self.config.base_url))
            .header("Authorization", format!("Bearer {}", self.config.api_key))
            .json(&req)
            .send()
            .await?;

        // SSE 流式解析
        Ok(SseStream::new(resp.bytes_stream())
            .map(|event| parse_chat_chunk(event?)))
    }
}

#[async_trait]
impl ModelProvider for DeepSeekProvider {
    async fn chat_with_thinking(&self, system: &str, messages: &[Message], schema: Option<JsonSchema>) -> Result<ThinkingOutput> {
        // 启用 DeepSeek Thinking 模式
        let req = ChatRequest {
            model: "deepseek-reasoner",   // V4 推理模型
            messages: prepend_system(system, messages),
            stream: true,
            response_format: schema.map(JsonObjectFormat::new),
            ..Default::default()
        };

        let mut thinking_buf = String::new();
        let mut content_buf = String::new();
        let mut in_thinking = false;

        let mut stream = self.stream_chat_inner(req).await?;
        while let Some(chunk) = stream.next().await {
            match chunk?.delta {
                Delta::Thinking(t) => { in_thinking = true; thinking_buf.push_str(&t); }
                Delta::Content(c)  => { in_thinking = false; content_buf.push_str(&c); }
            }
        }

        Ok(ThinkingOutput {
            thinking: Some(thinking_buf),
            content: content_buf,
        })
    }

    async fn fim_complete(&self, prefix: &str, suffix: &str, params: FimParams) -> Result<String> {
        // 使用 DeepSeek FIM 专用 API
        let req = FimRequest {
            model: "deepseek-coder",
            prompt: prefix,
            suffix,
            max_tokens: params.max_tokens.unwrap_or(256),
            temperature: params.temperature.unwrap_or(0.0),
        };

        let resp = self.client
            .post(format!("{}/completions", self.config.base_url))
            .bearer_auth(&self.config.api_key)
            .json(&req)
            .send()
            .await?
            .json::<FimResponse>()
            .await?;

        Ok(resp.choices[0].text.clone())
    }
}
```

### 模型路由器

```rust
// src-tauri/src/model/router.rs

pub struct ModelRouter {
    providers: HashMap<String, Arc<dyn ModelProvider>>,
    routing_rules: RoutingConfig,
}

impl ModelRouter {
    /// 根据 Agent 类型和任务特征选择最优模型
    pub fn select_provider(&self, agent: AgentKind, task: &Task) -> Arc<dyn ModelProvider> {
        // 1. 检查路由规则
        if let Some(model_id) = self.routing_rules.get(&agent) {
            if let Some(provider) = self.providers.get(model_id) {
                return provider.clone();
            }
        }

        // 2. 根据上下文长度自动路由
        if task.estimated_context_tokens > 64000 {
            return self.get_long_context_provider();
        }

        // 3. 默认 DeepSeek V4
        self.providers["deepseek-v4"].clone()
    }

    /// 健康检查 + 自动降级
    pub async fn get_healthy_provider(&self, preferred: &str) -> Arc<dyn ModelProvider> {
        let provider = &self.providers[preferred];
        match provider.health_check().await {
            Ok(_) => provider.clone(),
            Err(_) => {
                tracing::warn!("Provider {} 不可用，降级到 Ollama", preferred);
                self.providers["ollama"].clone()
            }
        }
    }
}
```

---

## 8. 代码库索引与 RAG

### 索引流程

```
代码库文件
    │
    ▼
┌──────────────┐
│  File Walker │  扫描文件，过滤 .gitignore、二进制文件
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   Chunker    │  AST 感知分块：函数/类级别切割，保留完整语义单元
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  Embedder    │  本地嵌入（nomic-embed-code 或 DeepSeek Embedding API）
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   LanceDB    │  本地向量存储，增量更新，文件变更时自动重索引
└──────────────┘
```

### AST 感知分块

```rust
// src-tauri/src/indexer/chunker.rs

pub struct AstChunker {
    lsp: Arc<LspClient>,
}

impl AstChunker {
    /// 按函数/类边界切割，保持语义完整
    pub async fn chunk(&self, file: &Path, content: &str) -> Vec<CodeChunk> {
        let symbols = self.lsp.get_symbols(file).await;
        let mut chunks = Vec::new();

        for symbol in &symbols {
            let chunk_content = extract_symbol_content(content, symbol);

            // 超过 512 token 的函数再次切割
            if estimate_tokens(&chunk_content) > 512 {
                chunks.extend(self.split_large_function(&chunk_content, symbol));
            } else {
                chunks.push(CodeChunk {
                    file: file.to_owned(),
                    symbol_name: symbol.name.clone(),
                    symbol_kind: symbol.kind.clone(),
                    content: chunk_content,
                    // 元数据用于精确过滤
                    language: detect_language(file),
                    start_line: symbol.range.start.line,
                    end_line: symbol.range.end.line,
                });
            }
        }

        chunks
    }
}
```

### 检索策略

```rust
// src-tauri/src/indexer/retriever.rs

pub async fn retrieve_context(
    query: &str,
    project_path: &Path,
    budget: TokenBudget,
) -> Vec<CodeChunk> {
    // 1. 向量语义检索（召回候选）
    let semantic_results = vector_search(query, project_path, top_k: 20).await;

    // 2. 关键词 BM25 检索（补充精确匹配）
    let keyword_results = bm25_search(query, project_path, top_k: 10).await;

    // 3. 当前打开文件 + 最近修改文件（优先级最高）
    let recency_results = get_recent_files(project_path, n: 5).await;

    // 4. RRF（Reciprocal Rank Fusion）融合三路结果
    let fused = rrf_merge(vec![semantic_results, keyword_results, recency_results]);

    // 5. Token 预算裁剪（优先保留高相关性 chunk）
    trim_to_budget(fused, budget)
}
```

---

## 9. 团队后端服务

### 服务架构

```
                        ┌─────────────────────────────┐
                        │    CodeFlow Team Backend     │
                        │                             │
Internet/Intranet ──▶  │  ┌─────────┐  ┌──────────┐ │
                        │  │  API    │  │  Worker  │ │
                        │  │  Axum   │  │  Tokio   │ │
                        │  └────┬────┘  └────┬─────┘ │
                        │       │            │       │
                        │  ┌────▼────────────▼─────┐ │
                        │  │     PostgreSQL         │ │
                        │  │  (配置、审计、用量)     │ │
                        │  └───────────────────────┘ │
                        │                             │
                        │  ┌───────────────────────┐ │
                        │  │        Redis           │ │
                        │  │  (配置缓存、会话)       │ │
                        │  └───────────────────────┘ │
                        └─────────────────────────────┘
```

### API 设计（RESTful + SSE）

```
# 团队配置同步
GET    /api/v1/team/config          # 拉取团队配置（模型、规则、模板）
POST   /api/v1/team/config          # 更新团队配置（仅 Admin）

# 成员管理
GET    /api/v1/team/members         # 列出成员
POST   /api/v1/team/members/invite  # 邀请成员
PATCH  /api/v1/team/members/:id     # 修改角色/配额

# 审计日志
GET    /api/v1/audit/logs           # 查询日志（支持过滤、分页）
GET    /api/v1/audit/export         # 导出 CSV/JSON

# 用量统计
GET    /api/v1/usage/summary        # 汇总数据
GET    /api/v1/usage/breakdown      # 按用户/项目/模型分组

# Prompt 模板
GET    /api/v1/templates            # 列出团队模板
POST   /api/v1/templates            # 创建模板
PUT    /api/v1/templates/:id        # 更新模板
```

### 配置同步机制

客户端启动时拉取团队配置，配置变更时服务端通过 SSE 推送：

```rust
// 客户端监听配置变更
GET /api/v1/team/config/stream   # SSE 长连接

// 推送事件格式
data: {"type": "config_updated", "version": "42", "changed_keys": ["models", "review_rules"]}
```

---

## 10. 数据存储设计

### 客户端本地存储

```
~/.codeflow/
├── config.json              # 用户配置（模型、快捷键等）
├── keychain-ref.json        # Keychain 引用（不存明文密钥）
├── projects/
│   └── {project_hash}/
│       ├── index.lance/     # LanceDB 向量索引
│       ├── checkpoints/     # 文件系统快照
│       │   └── {uuid}.json
│       └── memory.json      # 项目级 AI 记忆
└── logs/
    ├── app.log
    └── agent-{date}.jsonl   # Agent 执行日志（JSONL，可查询）
```

### 服务端数据库 Schema（PostgreSQL）

```sql
-- 成员表
CREATE TABLE team_members (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    team_id     UUID NOT NULL,
    email       VARCHAR(255) NOT NULL,
    role        VARCHAR(20) NOT NULL CHECK (role IN ('admin', 'developer', 'viewer')),
    token_quota INTEGER,                    -- NULL 表示无限制
    token_used  INTEGER DEFAULT 0,
    created_at  TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE (team_id, email)
);

-- 审计日志
CREATE TABLE audit_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    team_id         UUID NOT NULL,
    user_id         UUID NOT NULL,
    action_type     VARCHAR(50) NOT NULL,   -- 'inline_edit', 'agent_run', 'file_write'...
    project_name    VARCHAR(255),
    input_summary   TEXT,                  -- 用户输入摘要（非完整内容）
    files_changed   TEXT[],                -- 受影响文件列表
    model_id        VARCHAR(100),
    tokens_used     INTEGER,
    duration_ms     INTEGER,
    status          VARCHAR(20),           -- 'success', 'failed', 'cancelled'
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_audit_team_date ON audit_logs (team_id, created_at DESC);

-- 团队配置版本
CREATE TABLE team_configs (
    id          SERIAL PRIMARY KEY,
    team_id     UUID NOT NULL,
    version     INTEGER NOT NULL,
    config_json JSONB NOT NULL,
    created_by  UUID NOT NULL,
    created_at  TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE (team_id, version)
);

-- Prompt 模板
CREATE TABLE prompt_templates (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    team_id     UUID NOT NULL,
    name        VARCHAR(255) NOT NULL,
    description TEXT,
    content     TEXT NOT NULL,
    tags        TEXT[],
    version     INTEGER DEFAULT 1,
    created_by  UUID NOT NULL,
    updated_at  TIMESTAMPTZ DEFAULT NOW()
);
```

---

## 11. 安全设计

### 密钥管理

```
API Key 存储链路：
用户输入 → AES-256-GCM 加密 → OS Keychain
                                  ├── Windows: DPAPI / Windows Credential Manager
                                  └── macOS:   Keychain Services (Touch ID 保护)

客户端读取：
Keychain → 解密 → 内存（仅在请求发出时短暂持有，请求完成后清除）
```

```rust
// src-tauri/src/config/keychain.rs

pub async fn store_api_key(service: &str, key: &str) -> Result<()> {
    #[cfg(target_os = "windows")]
    windows_credential::store(service, key)?;

    #[cfg(target_os = "macos")]
    macos_keychain::store(service, key)?;

    Ok(())
}

// 使用时仅持有 SecretGuard，离开作用域自动清除内存
pub async fn with_api_key<F, R>(service: &str, f: F) -> Result<R>
where F: FnOnce(&str) -> R
{
    let key = retrieve_api_key(service)?;
    let result = f(&key);
    key.zeroize();  // 立即清零内存
    Ok(result)
}
```

### 沙箱与权限控制

```toml
# src-tauri/capabilities/default.json（Tauri 权限配置）
{
  "permissions": [
    "fs:read-all",           # 读取文件系统
    "fs:write-all",          # 写入文件系统（受 checkpoint 机制保护）
    "shell:execute",         # 执行 shell 命令（仅白名单程序）
    "http:default",          # 网络请求（仅允许配置的 API 域名）
  ],
  "deny": [
    "shell:open"             # 禁止打开任意外部程序
  ]
}
```

### 危险命令拦截

```rust
// src-tauri/src/tools/command_guard.rs

pub fn assess_command_risk(cmd: &str) -> RiskLevel {
    let cmd_lower = cmd.to_lowercase();

    // 严格禁止
    let critical_patterns = [
        "rm -rf /", "format c:", "del /s /q c:\\",
        "> /dev/sda", "dd if=/dev/random",
        "sudo rm", "chmod -R 777 /",
    ];
    if critical_patterns.iter().any(|p| cmd_lower.contains(p)) {
        return RiskLevel::Blocked;
    }

    // 需要确认
    let high_patterns = [
        "rm -rf", "git push --force", "drop table",
        "truncate", "delete from", ":(){:|:&};:",
    ];
    if high_patterns.iter().any(|p| cmd_lower.contains(p)) {
        return RiskLevel::RequiresApproval;
    }

    RiskLevel::Normal
}
```

---

## 12. 性能设计

### 上下文窗口管理

```rust
// src-tauri/src/harness/context_manager.rs

const MAX_CONTEXT_TOKENS: usize = 100_000;  // 为推理输出留出 28K

pub struct ContextManager {
    token_counter: TokenCounter,
}

impl ContextManager {
    /// 智能上下文压缩，优先保留最重要的内容
    pub fn build_context(&self, task: &Task, retrieval: &[CodeChunk]) -> Vec<Message> {
        let mut budget = TokenBudget::new(MAX_CONTEXT_TOKENS);
        let mut messages = Vec::new();

        // 优先级 1：当前打开文件（完整内容）
        for file in &task.active_files {
            if budget.can_fit(file.token_count) {
                messages.push(Message::file_content(file));
                budget.consume(file.token_count);
            }
        }

        // 优先级 2：RAG 检索结果（按相关性排序）
        for chunk in retrieval {
            if budget.can_fit(chunk.token_count) {
                messages.push(Message::code_chunk(chunk));
                budget.consume(chunk.token_count);
            }
        }

        // 优先级 3：相关文件的 AST 摘要（函数签名列表）
        for file in &task.related_files {
            if budget.remaining() < 2000 { break; }
            let summary = self.lsp.get_ast_summary(&file.path).await;
            messages.push(Message::ast_summary(summary));
            budget.consume(summary.token_count);
        }

        messages
    }
}
```

### 响应速度优化

| 优化点 | 方案 | 预期收益 |
|---|---|---|
| FIM 补全 | 使用 DeepSeek FIM 专用 API | 延迟降低 ~40% vs Chat API |
| 预热请求 | 启动时发送空 Keep-Alive 请求建立 TCP 连接 | 首次请求延迟降低 ~200ms |
| 流式渲染 | SSE 流式输出直接渲染到 Monaco，不等待完整响应 | 感知延迟降低 60%+ |
| 本地 Embedding | nomic-embed-code 本地运行，无网络延迟 | 索引查询 <50ms |
| 增量索引 | 文件系统 watcher，只重索引变更文件 | 后台索引不阻塞操作 |
| IPC 批处理 | 合并多个小 IPC 调用为批量调用 | 减少 Rust/JS 上下文切换 |

### 内存优化

```rust
// 向量索引按项目懒加载，切换项目时卸载
pub struct IndexerPool {
    loaded: LruCache<ProjectId, Arc<LanceDbIndex>>,  // LRU 最多保留 3 个项目
    max_projects: usize,
}

// Agent 历史消息滚动窗口，防止内存无限增长
pub struct ChatHistory {
    messages: VecDeque<Message>,
    max_messages: usize,  // 默认保留最近 50 条
    total_tokens: usize,
}
```

---

## 13. 部署方案

### 个人版（零服务器依赖）

```
用户工作站
└── CodeFlow Client (Tauri)
    ├── 直连 DeepSeek API / 内部模型 API
    ├── LanceDB 本地向量存储
    └── 无需任何后端服务
```

安装方式：
- Windows：`.msi` 安装包（NSIS，内嵌 WebView2 运行时）
- 通过 `winget install CodeFlow.CodeFlow` 安装

### 团队版（可选后端）

```
企业内网

用户工作站 × N                    Team Backend
└── CodeFlow Client    ←──────▶  ├── API Server (Axum)
    ├── 客户端直连模型              ├── PostgreSQL
    └── 配置/审计同步到后端         └── Redis

                                  ↑
                           Docker Compose /
                           K8s Helm Chart
```

**后端私有化部署：**

```yaml
# docker-compose.yml
version: '3.8'
services:
  api:
    image: codeflow/team-backend:latest
    ports: ["8080:8080"]
    environment:
      DATABASE_URL: postgres://...
      REDIS_URL: redis://redis:6379
      JWT_SECRET: ${JWT_SECRET}
    depends_on: [db, redis]

  db:
    image: postgres:16-alpine
    volumes: ["pgdata:/var/lib/postgresql/data"]

  redis:
    image: redis:7-alpine
    command: redis-server --maxmemory 256mb

volumes:
  pgdata:
```

**客户端连接团队后端：**

```json
// ~/.codeflow/config.json
{
  "team": {
    "backend_url": "https://codeflow.internal.company.com",
    "auth_type": "sso_ldap"
  }
}
```

---

## 14. 接口规范

### 模型 Provider 接口

所有对外提供的模型调用均遵循 OpenAI Chat Completions API 格式，方便接入任何兼容实现：

```
POST /v1/chat/completions
{
  "model": "deepseek-v4",
  "messages": [
    {"role": "system", "content": "..."},
    {"role": "user", "content": "..."}
  ],
  "stream": true,
  "temperature": 0.2,
  "max_tokens": 4096
}
```

### 客户端 IPC 事件规范

```typescript
// Agent 执行事件（Tauri Event Bus）
type AgentEvent =
  | { type: 'task_created';    task_id: string; agent: string; description: string }
  | { type: 'task_started';    task_id: string }
  | { type: 'task_completed';  task_id: string; output: TaskOutput }
  | { type: 'task_failed';     task_id: string; error: string }
  | { type: 'approval_required'; task_id: string; action: string; risk: string }
  | { type: 'checkpoint_created'; checkpoint_id: string; files: string[] }
  | { type: 'stream_chunk';    task_id: string; content: string }

// 前端响应人工审批
invoke('approve_task', { task_id: string, approved: boolean })
```

---

## 15. 测试策略

### 测试分层

| 层级 | 工具 | 覆盖目标 | 覆盖率目标 |
|---|---|---|---|
| 单元测试 | Rust `#[test]` / Vitest | 核心逻辑（路由、加密、分块） | ≥ 80% |
| 集成测试 | Rust `#[tokio::test]` | Agent 编排、工具调用、模型 Provider | ≥ 70% |
| E2E 测试 | Playwright + Tauri Driver | 完整用户流程 | 关键路径 100% |
| 性能测试 | criterion.rs | FIM 延迟、索引速度、上下文压缩 | 每次发布回归 |
| 安全测试 | cargo-audit + semgrep | 依赖漏洞、命令注入、路径穿越 | CI 门禁 |

### 关键 E2E 测试场景

```
场景 1: 内联编辑完整流程
  1. 打开项目文件
  2. 选中函数，Ctrl+K 触发 Inline Edit
  3. 输入修改指令
  4. 验证 diff 预览正确显示
  5. 点击应用，验证文件已正确修改
  6. 验证 checkpoint 已创建，可回滚

场景 2: Agent Mode 多文件任务
  1. 在 Chat 中发送复杂任务
  2. 验证 Planner 生成步骤列表
  3. 验证 Coder 修改了正确的文件
  4. 验证 Executor 运行测试并返回结果
  5. 验证最终汇总结果正确显示

场景 3: 内部模型接入
  1. 在设置中填写内网 API 地址（Mock Server）
  2. 点击测试连接，验证成功提示
  3. 切换对话使用内部模型
  4. 验证请求正确发送到 Mock Server
  5. 验证 API Key 加密存储于 Keychain
```

### CI/CD 流程

```yaml
# .github/workflows/ci.yml
jobs:
  test:
    runs-on: windows-latest  # Windows 优先
    steps:
      - cargo test --all
      - cargo clippy -- -D warnings
      - cargo audit
      - pnpm test              # Vitest 前端测试

  e2e:
    runs-on: windows-latest
    steps:
      - cargo tauri build
      - pnpm playwright test

  release:
    needs: [test, e2e]
    steps:
      - cargo tauri build --release
      - sign_installer          # 代码签名
      - upload_to_s3
```

---

## 附录 A：关键依赖版本

```toml
# Cargo.toml 核心依赖
[dependencies]
tauri            = "2.1"
tokio            = { version = "1", features = ["full"] }
reqwest          = { version = "0.12", features = ["stream", "json"] }
tower-lsp        = "0.20"
lancedb          = "0.6"
serde            = { version = "1", features = ["derive"] }
serde_json       = "1"
uuid             = { version = "1", features = ["v4"] }
portable-pty     = "0.8"
git2             = "0.19"
async-trait      = "0.1"
zeroize          = "1"
```

```json
// package.json 核心依赖
{
  "dependencies": {
    "@tauri-apps/api": "^2.1",
    "react": "^19.0",
    "monaco-editor": "^0.50",
    "@monaco-editor/react": "^4.6",
    "zustand": "^5.0",
    "react-query": "^5.0",
    "xterm": "^5.3"
  }
}
```

## 附录 B：性能基准目标（Benchmark）

| 场景 | 目标 | 测量方法 |
|---|---|---|
| 冷启动到可交互 | < 1500ms | Tauri window ready 事件 |
| FIM 首 Token | < 600ms P95 | criterion.rs 基准 |
| Chat 首 Token | < 800ms P95 | criterion.rs 基准 |
| 10万行代码库首次索引 | < 60s | 集成测试计时 |
| 增量重索引（单文件） | < 500ms | 文件 watcher 回调计时 |
| RAG 检索（召回20条） | < 80ms | criterion.rs 基准 |
| Checkpoint 创建 | < 200ms | 工具调用计时 |

---

*CodeFlow 技术方案 v0.8.0-draft · Platform / AI Infra Team*
*内部文档，请勿对外传播*
