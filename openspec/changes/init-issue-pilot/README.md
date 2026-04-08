# init-issue-pilot

初始化 IssuePilot，支持扫描 GitHub issue、调用 agent 修复并自动创建 PR 的端到端流程

## 简介
`IssuePilot` 是一个面向 Git 仓库的自动化 Issue 修复助手。用户输入仓库地址后，系统会自动扫描可处理的 Issue，结合代码上下文、项目结构与测试反馈，调用 claude-agent-sdk 生成修复方案、修改代码、运行验证，并自动创建 Pull Request，帮助团队把从 “发现问题” 到 “提交修复” 的流程尽可能自动化。

## 功能
- 用户输入 GitHub 仓库地址
- 系统读取 open issues
- 按规则筛出适合自动修复的 issue
- 为每个 issue 创建隔离工作区
- 调用 claude-agent-sdk 让 agent 生成修复
- 本地跑测试/lint
- 成功后推送分支并创建 PR
- 在 PR 中附上修复说明、测试结果、issue 链接