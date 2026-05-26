# Imported Superpowers Skills

这个目录用于存放当前项目可复用的 Trae 自定义 skills。

## 当前来源

- 来源目录：`D:\workspace\superpowers-main\superpowers-main\skills`
- 导入方式：整体复制到当前项目的 `.trae/skills/`
- 当前用途：作为本项目内的项目级 skills，后续执行任务时优先判断是否适合先调用这些 skills

## 当前已导入的 skills

- `brainstorming`
- `dispatching-parallel-agents`
- `executing-plans`
- `finishing-a-development-branch`
- `receiving-code-review`
- `requesting-code-review`
- `subagent-driven-development`
- `systematic-debugging`
- `test-driven-development`
- `using-git-worktrees`
- `using-superpowers`
- `verification-before-completion`
- `writing-plans`
- `writing-skills`

## 维护约定

- 如果上游 `superpowers-main` 的 skills 更新，需要按目录级重新同步
- 默认保留原始 `SKILL.md`、脚本、参考资料与附属 prompt 文件
- 若当前项目需要项目特定 skill，建议新增到独立目录，避免直接改写上游导入内容
