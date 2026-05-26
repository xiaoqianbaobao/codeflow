# CodeFlow Windows MVP Design

## 1. Overview

This document defines the first implementable design for CodeFlow's Windows MVP client based on the approved product direction in `CodeFlow_PRD.md` and `CodeFlow_TechDesign.md`.

The goal of this phase is to deliver a locally runnable Windows desktop client that proves the main CodeFlow workflow end to end:

- open a local workspace
- browse and edit files
- configure a real model provider
- run streaming AI chat
- perform inline code edits with preview and apply
- complete one minimal agent workflow with user approval
- execute terminal commands and view output

This design intentionally focuses on the shortest path to a runnable MVP while preserving clean architecture boundaries for future expansion into RAG, MCP, deeper multi-agent orchestration, and enterprise features.

## 2. Scope

### In Scope

- Windows desktop client only
- Tauri v2 application shell
- React + TypeScript frontend
- Rust core services behind Tauri IPC
- Monaco-based editor experience
- workspace file tree
- AI chat panel with real model streaming
- inline edit flow with diff preview and apply
- minimal agent mode
- terminal panel with live output
- model configuration UI
- keyboard shortcut system

### Out of Scope

- macOS client
- team backend and team management
- codebase RAG
- MCP marketplace and plugin ecosystem
- long-term memory
- multi-model comparison
- full DAG-based multi-agent system
- audit backend, usage analytics backend, or enterprise control plane

## 3. Product Boundary

The MVP is defined as a local-first Windows AI coding desktop app. It must be useful as a real working prototype, not just a visual demo.

The top priority is local runnability over breadth. Every included feature must be runnable from the desktop application and must participate in at least one validated user workflow.

## 4. Primary Acceptance Criteria

The MVP is accepted when all of the following are true on Windows:

1. The app launches as a desktop client and opens a local workspace.
2. The user can browse files and open them in Monaco tabs.
3. The user can configure an OpenAI-compatible model provider and complete a real streaming chat round trip.
4. The user can select code, request an inline edit, review the result, and apply the change.
5. The user can enter agent mode, review a plan, approve an action, and complete one plan-to-change or plan-to-command loop.
6. The user can run a terminal command and see live output, exit status, and errors in the bottom panel.

## 5. Workspace Layout

The approved desktop layout follows a familiar IDE structure:

- left sidebar: workspace file tree and minimal navigation
- center area: Monaco editor tabs and editing surface
- right sidebar: unified chat and agent panel
- bottom panel: terminal, output, and problems tabs

### Rationale

- matches common IDE mental models and reduces user learning cost
- supports all P0 features without requiring a custom navigation model
- allows chat, agent approval, and coding context to coexist on one screen
- keeps terminal and execution feedback available without dominating the main layout

## 6. Architecture

The MVP uses a layered desktop architecture:

1. UI Layer: React views and interaction components
2. App State Layer: Zustand stores and client-side session state
3. Bridge Layer: Tauri IPC commands and event streaming
4. Core Layer: Rust services and orchestration
5. Integration Layer: local filesystem, terminal PTY, config storage, model provider

### Architecture Principle

Frontend components never call the model provider directly. All privileged operations go through Rust via Tauri IPC. This keeps secrets, file writes, command execution, and model integrations inside a controlled native boundary.

## 7. Frontend Design

### Main Areas

- workbench shell
- file tree panel
- editor tabs and Monaco editor area
- chat and agent panel
- bottom terminal/output/problems panel
- settings and model configuration page

### Frontend Responsibilities

- render the desktop workbench
- manage panel layout and focus state
- manage open tabs, editor selection, and session state
- capture user intent for chat, inline edit, and agent mode
- display streaming model output
- display plan, approval cards, diffs, errors, and terminal output
- bind shortcuts to supported actions

### Frontend Constraints

- frontend should remain presentation and state oriented
- no direct file mutation outside approved IPC calls
- no direct external model API requests
- no terminal execution logic in frontend

## 8. Rust Core Design

### Core Services

- `workspace_service`: workspace open, file listing, file read, file write
- `terminal_service`: PTY creation, command execution, output streaming, exit handling
- `model_service`: provider configuration, request building, streaming chat and edit calls
- `inline_edit_service`: edit prompt shaping, preview generation, apply flow
- `agent_orchestrator`: minimal planner and coder workflow, approval checkpoints
- `config_service`: persisted settings, provider config, user preferences

### Responsibilities

- isolate privileged operations from the webview layer
- provide stable commands for frontend consumption
- centralize validation and approval gates
- own file mutation and command execution
- normalize provider calls and streaming behavior

## 9. Model Layer

The first provider implementation supports one OpenAI-compatible endpoint abstraction.

### Required Config

- provider name
- base URL
- API key
- model name
- optional temperature and token-related parameters

### Why OpenAI-Compatible First

- supports DeepSeek-style hosted APIs and enterprise-compatible gateways
- minimizes first implementation cost
- keeps future providers behind the same interface

### Shared Model Service Rule

Chat, inline edit, and agent reasoning use the same model service abstraction. They differ only in request shaping, output handling, and approval requirements.

## 10. Core User Flows

### 10.1 AI Chat

1. User enters a request in the chat panel.
2. Frontend gathers available context such as current file, selected code, and open tabs.
3. Frontend calls a Rust IPC command such as `chat_stream`.
4. Rust model service sends the request to the configured provider.
5. Tokens stream back to the frontend.
6. Chat panel renders the response incrementally.

### 10.2 Inline Edit

1. User selects code in Monaco.
2. User requests an edit and enters the desired change.
3. Frontend calls a Rust IPC command such as `inline_edit_preview`.
4. Rust model service generates a proposed replacement or diff.
5. Frontend displays a diff preview.
6. User explicitly confirms.
7. Frontend calls `apply_edit`.
8. Rust writes the change to disk.

### 10.3 Minimal Agent Mode

1. User enters a task in agent mode.
2. Planner creates a short executable plan.
3. Coder produces a candidate change or command proposal.
4. Frontend displays plan steps and approval cards.
5. User approves the requested action.
6. Rust executes file writes or terminal commands.
7. Result is surfaced back into the chat and activity timeline.

### 10.4 Terminal

1. User or agent requests command execution.
2. Rust terminal service launches or reuses a PTY session.
3. Output streams back to the frontend.
4. Bottom panel shows stdout, stderr, and exit status.

## 11. Safety and Approval Model

The MVP defaults to human-in-the-loop for risky actions.

### Actions Requiring Approval

- any file write generated from agent mode
- any terminal command generated from agent mode
- applying an inline edit
- potentially destructive actions in future extensions

### Safety Rules

- preview before apply for inline edit
- explicit approval before file write or command execution
- preserve terminal history and command exit information
- preserve chat history across transient failures

## 12. Error Handling

### Model Failures

- preserve the current chat or edit session state
- show error state and retry affordance
- do not clear user input or streamed history on failure

### Inline Edit Failures

- never overwrite source content automatically
- surface preview failure or malformed diff clearly
- keep the editor unchanged until explicit confirmation succeeds

### Agent Failures

- stop at the failed step
- show which step failed and why
- do not continue execution after a failed approval or execution step

### Terminal Failures

- preserve stderr and exit code
- show command history for replay or investigation

## 13. Settings and Persistence

The app stores local settings for:

- provider config
- workspace preferences
- shortcut preferences when supported
- recent workspace metadata if needed

Secrets should remain in the native boundary and should not be exposed broadly through frontend state.

## 14. Directory Shape

This is the intended initial structure, not the final full product structure.

### Frontend

- `src/app`
- `src/features/workspace`
- `src/features/editor`
- `src/features/chat`
- `src/features/agent`
- `src/features/terminal`
- `src/features/settings`
- `src/state`
- `src/lib/ipc`

### Rust

- `src-tauri/src/commands`
- `src-tauri/src/services`
- `src-tauri/src/model`
- `src-tauri/src/agent`
- `src-tauri/src/terminal`
- `src-tauri/src/workspace`
- `src-tauri/src/config`

## 15. Testing Strategy

The first implementation phase should verify behavior at three levels:

### Frontend

- component rendering for major panels
- state transitions for tabs, chat session, and approval cards
- diff preview and apply interaction paths where practical

### Rust

- provider request shaping
- workspace read/write behavior
- terminal session management
- agent plan state transitions

### End-to-End

- open workspace
- open file in editor
- configure model provider
- send streaming chat request
- generate and apply inline edit
- approve one agent action
- run one terminal command

## 16. Implementation Priorities

The first implementation sequence should be:

1. scaffold Tauri + React + TypeScript workspace
2. establish workbench shell and layout
3. implement workspace browsing and Monaco editing
4. implement settings and provider configuration
5. implement Rust model service and streaming chat
6. implement inline edit preview and apply
7. implement terminal panel and PTY integration
8. implement minimal agent workflow
9. verify Windows local run and acceptance flows

## 17. Open Requirements for Execution

Before implementation can fully complete real model integration, the project will need:

- a valid OpenAI-compatible base URL
- a valid API key
- a chosen default model name

The implementation should still be designed so the UI and architecture can be built before secrets are supplied.

## 18. Notes

- The current working directory is not a Git repository, so this design document cannot be committed in the current state.
- Visual brainstorm assets were generated under `.superpowers/brainstorm/` for discussion only and should not be treated as product source files.
