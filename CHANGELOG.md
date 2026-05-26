# Changelog

This file tracks the current `Unreleased` change summary for this project.

## [Unreleased]

### 新增
- Added `CHANGELOG.md` to keep an `Unreleased` change summary in version control before formal commit history exists.
- Added `docs/progress/2026-05-26.md` to record today's design, planning, and bootstrap progress.
- Added the approved Windows MVP design spec at `docs/superpowers/specs/2026-05-26-codeflow-windows-mvp-design.md`.
- Added the repository bootstrap and logging implementation plan at `docs/superpowers/plans/2026-05-26-repository-bootstrap-and-logging.md`.
- Established persistent repository tracking files and rules for future progress and change logging.

### 变更
- Expanded `README.md` with a brief getting-started flow and contribution guidance so changelog and daily progress updates have an explicit entry point.
- Refined `.gitignore` to allow more environment example templates while keeping real secret files ignored.
- Extended `.gitattributes` to classify common extensionless and config text files such as `LICENSE`, `Dockerfile`, and `.editorconfig`.
- Clarified repository documentation expectations around `README.md`, `CHANGELOG.md`, and dated progress logs.
- Tightened ignore rules for root-level cache and log directories to avoid unintentionally ignoring nested project content.
- Updated repository status wording to state that `origin` is configured and awaiting the first push.
- Consolidated the current pre-commit documentation updates into `Unreleased` until the repository has an actual commit history.

### 修复
- 当前无修复项。

### 说明
- Repository bootstrap is in progress: the local Git working tree exists, documentation baseline, design, and planning artifacts are ready, `origin` is configured and awaiting the first push, and the application scaffold has not been created yet.
