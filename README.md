# Claude Code 中文使用指南

> 从入门到架构师级的完整知识体系 — 基于 Opus 4.6 / Sonnet 4.6，1M 上下文窗口

[![Claude Code](https://img.shields.io/badge/Claude%20Code-v2.x-E07A5F?style=flat-square&logo=anthropic&logoColor=white)](https://docs.anthropic.com/en/docs/claude-code)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)
[![Docs](https://img.shields.io/badge/文档-8%20篇-2D3142?style=flat-square)]()
[![Prompts](https://img.shields.io/badge/实战%20Prompt-200%2B-D4956A?style=flat-square)]()

## 这是什么

一套面向**资深开发者与团队 Lead** 的 Claude Code 深度中文文档，涵盖 8 篇系统性指南、200+ 可直接复用的实战 Prompt，以及从日常开发到架构师级并行协作的完整工作流。

所有内容基于 Anthropic 官方文档校验，过期指令均标注弃用版本与替代方案，确保信息准确可靠。

## 文档总览

| 编号 | 文档 | 定位 | 关键内容 |
|:---:|------|------|---------|
| 01 | [从入门到精通](01-Claude-Code-从入门到精通.md) | 基础指南 | 安装配置、CLAUDE.md、核心工作流、会话管理、模型选择 |
| 02 | [高级技巧：并行开发与大型代码库](02-Claude-Code-高级技巧-并行开发与大型代码库.md) | 进阶指南 | Git Worktree、Agent Teams、Headless 模式、Hooks、MCP 集成 |
| 03 | [最佳实践：日常开发场景 Prompt 指南](03-最佳实践-日常开发场景Prompt指南.md) | 15 个场景 | Bug 修复、代码审查、测试生成、重构、文档编写等 |
| 04 | [最佳实践：并行开发与大型代码库 Prompt 指南](04-最佳实践-并行开发与大型代码库Prompt指南.md) | 10 个场景 | 跨模块重构、数据库迁移、微服务拆分、性能优化等 |
| 05 | [命令指令大全](05-Claude-Code-命令指令大全.md) | 60+ 命令 | 15 个模块分类、CLI 参数、键盘快捷键、完整速查索引 |
| 06 | [趣味词汇与 Spinner 状态词大全](06-Claude-Code-趣味词汇与状态词大全.md) | 187 个状态词 | 分类详解、彩蛋词汇、自定义方法 |
| 07 | [AI 驱动的架构师级开发](07-AI驱动的架构师级开发-深度实践指南.md) | 深度实践 | Meta-Prompting、Fan-Out 并行、质量保障体系、避坑大全 |
| 08 | [用 AI 写 Prompt：Meta-Prompting 实战](08-用AI写Prompt-Meta-Prompting与计划文档生成实战.md) | 高阶技巧 | 8 个实战场景、5 种 Prompt 模式、计划文档生成、防御体系 |

## 快速开始

**安装 Claude Code：**

```bash
npm install -g @anthropic-ai/claude-code
```

**启动你的第一个会话：**

```bash
cd your-project
claude
```

**推荐阅读顺序：**

```
01 基础入门 → 03 日常 Prompt → 05 命令速查 → 02 高级技巧 → 07/08 架构师级
```

## 适合谁读

- **刚接触 Claude Code 的开发者** — 从 01 开始，快速上手核心工作流
- **已有使用经验，想提效的开发者** — 直接看 03/04 的场景化 Prompt
- **团队 Tech Lead** — 重点看 02 的并行开发和 07 的架构师级实践
- **对 Prompt 工程感兴趣的人** — 08 篇讲述如何让 AI 帮你写 Prompt

## 核心亮点

**实战导向** — 每个 Prompt 都来自真实开发场景，可直接复制使用

**版本追踪** — 弃用指令标注具体版本和日期（如 `ultrathink` → `/effort max`），不删除历史信息

**官方校验** — 关键信息附 Anthropic 官方文档链接，确保准确性

**体系完整** — 从 `claude` 一行命令到多 Agent 并行架构，覆盖全链路

## PDF 电子书

仓库包含一份排版精美的 PDF 电子书 [`Claude-Code-中文使用指南.pdf`](Claude-Code-中文使用指南.pdf)，特性：

- Claude/Anthropic 品牌风格设计
- 可点击的两级书签导航（章节 + 小节）
- 目录页内链跳转
- 169 页，适合离线阅读或打印

## 版本信息

- **文档版本：** v0.1（2026 年 3 月）
- **适用 Claude Code 版本：** v2.x+
- **模型基准：** Opus 4.6 / Sonnet 4.6（1M tokens 上下文窗口）
- **最大输出：** 128K tokens（Opus 4.6）

## 贡献

欢迎提 Issue 和 PR。如果发现内容过期或有误，请附上官方文档链接以便核实。

## License

[MIT](LICENSE)

---

**Compiled by Will** · WeChat: g00d_will · Powered by Claude Opus 4.6
