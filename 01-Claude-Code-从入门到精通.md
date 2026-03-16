# Claude Code 从入门到精通：资深开发者指南

> 面向有经验的开发者，系统性掌握 Claude Code 的核心能力与工作模式。
> 最后更新：2026-03

---

## 一、Claude Code 是什么

Claude Code 是 Anthropic 推出的 **agentic coding 环境**——它不是聊天机器人，而是一个能够读文件、跑命令、改代码、自主解决问题的 AI 编程代理。你描述意图，它负责探索、规划和实现。

核心理念：**你是架构师，Claude 是执行者。**

---

## 二、安装与基础配置

### 2.1 安装

```bash
npm install -g @anthropic-ai/claude-code
```

### 2.2 认证

```bash
claude    # 首次运行，按提示完成 OAuth 认证
```

### 2.3 核心 CLI 参数速览

| 参数 | 作用 | 示例 |
|------|------|------|
| `claude` | 启动交互式会话 | `claude` |
| `-p` / `--print` | 非交互模式（headless） | `claude -p "解释这个项目"` |
| `--continue` | 继续最近会话 | `claude --continue` |
| `--resume` | 选择历史会话恢复 | `claude --resume` |
| `-w` / `--worktree` | 在隔离 worktree 中启动 | `claude -w feature-auth` |
| `--model` | 指定模型 | `claude --model opus` |
| `--output-format` | 输出格式 | `claude -p "..." --output-format json` |
| `--allowedTools` | 自动授权工具 | `claude -p "..." --allowedTools "Read,Edit,Bash"` |

---

## 三、CLAUDE.md——你的项目宪法

CLAUDE.md 是 Claude 每次会话开始时自动读取的配置文件，相当于给 AI 设定项目级的"工作章程"。

### 3.1 创建

```bash
claude
> /init    # 自动分析项目结构，生成初始 CLAUDE.md
```

### 3.2 加载层级

| 位置 | 作用域 | 典型用途 |
|------|--------|---------|
| `~/.claude/CLAUDE.md` | 全局（所有项目） | 个人偏好、通用习惯 |
| `./CLAUDE.md` | 项目根目录 | 团队共享规范（提交到 git） |
| `./subdir/CLAUDE.md` | 子目录 | 子模块/微服务专属规则 |

### 3.3 写好 CLAUDE.md 的原则

**写什么：**
- Claude 猜不到的 Bash 命令（如 `pnpm test:unit -- --watch`）
- 与默认不同的代码风格（如 "使用 ES modules 而非 CommonJS"）
- 测试运行方式和偏好的测试框架
- 仓库规范（分支命名、PR 约定、commit 格式）
- 架构决策和常见坑

**不写什么：**
- Claude 能从代码中推断出的东西
- 语言的标准约定
- 详细的 API 文档（用链接代替）
- 经常变动的信息
- 显而易见的要求（如 "写干净的代码"）

### 3.4 示例

```markdown
# 代码规范
- 使用 TypeScript strict mode
- 组件使用 function component + hooks，禁止 class component
- import 按 external → internal → types 顺序排列

# 工作流
- 改完代码后务必运行 `pnpm typecheck`
- 单测优先跑单个文件：`pnpm test -- path/to/test.ts`
- commit 格式：`feat|fix|refactor|docs: 简短描述`

# 架构
- API 层在 src/api/，使用 tRPC
- 数据库操作统一走 src/db/，使用 Drizzle ORM
- 参考 @docs/architecture.md 了解整体设计
```

### 3.5 引用外部文件

```markdown
参考 @README.md 了解项目概况
Git 工作流：@docs/git-workflow.md
个人覆盖：@~/.claude/my-overrides.md
```

**关键提示**：如果 CLAUDE.md 太长，Claude 会忽略其中的规则。定期精简，像维护代码一样维护它。可以用 `IMPORTANT` 或 `YOU MUST` 强调关键规则。

---

## 四、核心工作流：探索 → 规划 → 实现 → 提交

这是 Anthropic 官方推荐的四步法，也是最高效的工作模式。

### 第一步：探索（Plan Mode）

```
[Plan Mode]  读 src/auth/ 目录，理解当前的会话管理和登录流程。
             同时看一下环境变量是怎么处理 secrets 的。
```

进入 Plan Mode 后，Claude 只读文件、回答问题，不做任何修改。

### 第二步：规划（Plan Mode）

```
[Plan Mode]  我要加 Google OAuth 支持。需要改哪些文件？
             会话流程是什么样的？制定一个详细的实现计划。
```

按 `Ctrl+G` 可以在编辑器中直接修改计划再继续。

### 第三步：实现（Normal Mode）

```
[Normal Mode]  按照计划实现 OAuth 流程。
               为 callback handler 写测试，跑测试，修复失败项。
```

### 第四步：提交

```
写一个描述性的 commit message 并开 PR。
```

**何时跳过规划**：如果你能一句话描述要做的 diff（比如修个 typo、加一行 log），直接做就好。规划适用于多文件修改、不确定方案、或你不熟悉的代码区域。

---

## 五、提示词工程：写好 Prompt 的核心技巧

### 5.1 提供验证标准

这是**单一最高杠杆**的技巧——让 Claude 能自我验证。

| 差 | 好 |
|---|---|
| "实现一个邮件验证函数" | "写一个 validateEmail 函数。测试用例：`user@example.com` → true，`invalid` → false，`user@.com` → false。实现后跑测试。" |
| "让 dashboard 好看一点" | "[粘贴截图] 实现这个设计。完成后截图对比原图，列出差异并修复。" |
| "构建失败了" | "构建失败，错误信息：[粘贴]。修复它，确认构建成功。修根因，别压制错误。" |

### 5.2 范围明确

| 差 | 好 |
|---|---|
| "给 foo.py 加测试" | "给 foo.py 写测试，覆盖用户已登出的边缘情况，不要用 mock。" |
| "修复登录 bug" | "用户反馈 session 过期后登录失败。检查 src/auth/ 的 token 刷新逻辑。先写一个能复现问题的失败测试，然后修复。" |

### 5.3 指向参考模式

```
看一下首页已有的 widget 实现方式，HotDogWidget.php 是个好例子。
按同样的模式实现一个日历 widget，支持选月份和翻页选年份。
用已有的库，不要引入新依赖。
```

### 5.4 提供丰富上下文

- **`@` 引用文件**：`@src/auth/session.ts` 比描述路径更精准
- **粘贴图片**：直接拖拽或粘贴截图到 prompt
- **给 URL**：文档和 API 参考链接
- **管道输入**：`cat error.log | claude` 直接送数据
- **让 Claude 自己拉取**：告诉它用 Bash、MCP 工具或读文件来获取需要的上下文

### 5.5 让 Claude 面试你

对于大型功能，先让 Claude 问你问题：

```
我想做 [简要描述]。用 AskUserQuestion 工具深入面试我。

问技术实现、UI/UX、边缘情况、顾虑和权衡。
别问显而易见的问题，深挖我可能没考虑到的难点。

面试完成后，把完整需求规格写到 SPEC.md。
```

面试完成后，**开一个新会话**来执行 SPEC.md——新会话有干净的上下文，专注于实现。

---

## 六、会话管理：你最重要的资源

> **核心约束：Claude 的上下文窗口会满，满了之后性能下降。管理上下文是第一要务。**
>
> **2026 年 3 月更新**：Opus 4.6 / Sonnet 4.6 已支持 **1M tokens 上下文窗口**（Max、Team、Enterprise 计划），较之前 200K 大幅提升。但 1M 窗口并不意味着不需要管理——上下文越长注意力越分散，合理管理仍是关键。（来源：[What's new in Claude 4.6](https://platform.claude.com/docs/en/about-claude/models/whats-new-claude-4-6)）

### 6.1 关键操作

| 操作 | 快捷键/命令 | 场景 |
|------|------------|------|
| 打断 Claude | `Esc` | 发现方向不对，立即停止 |
| 回退 | `Esc Esc` 或 `/rewind` | 恢复代码和/或对话到任意检查点 |
| 撤销 | "撤回刚才的改动" | 让 Claude revert |
| 清空上下文 | `/clear` | 切换无关任务时 **必须** 用 |
| 压缩上下文 | `/compact` | 上下文使用率高时，可指定保留重点 |
| 侧边快问 | `/btw` | 快速查看一个细节，不污染主上下文 |
| 重命名会话 | `/rename` | 如 `oauth-migration`，方便后续恢复 |
| 恢复会话 | `claude --continue` | 继续最近会话 |
| 选择恢复 | `claude --resume` | 从历史列表选择 |

### 6.2 黄金法则

1. **不相关的任务之间一定 `/clear`**
2. **纠正两次还不对→ `/clear` 后用更好的 prompt 重新开始**
3. **用 subagent 做探索性调研，避免主上下文膨胀**
4. **勤 commit，至少每小时一次**

### 6.3 用 Subagent 做调研

```
用 subagent 调查我们的认证系统如何处理 token 刷新，
以及是否有现成的 OAuth 工具可以复用。
```

Subagent 在独立上下文中运行，读大量文件后只返回总结，不会污染你的主会话。

---

## 七、五大核心系统

掌握这五个系统，就能释放 Claude Code 的全部潜力。

### 7.1 权限系统

```bash
# 查看和配置权限
/permissions

# 允许安全命令自动执行
# 在 settings.json 中配置 allowedTools
```

两种减少权限打断的方式：
- **白名单**：允许你确认安全的工具（如 `npm run lint`、`git commit`）
- **沙箱模式**：`/sandbox` 启用 OS 级隔离

### 7.2 Hooks：确定性自动化

Hooks 在 Claude 工作流的特定节点自动执行脚本——不像 CLAUDE.md 是"建议性的"，Hooks 是**确定性的**，保证每次都执行。

```
帮我写一个 hook，每次编辑文件后自动运行 eslint。
```

```
帮我写一个 hook，阻止对 migrations 目录的写入。
```

配置在 `.claude/settings.json` 中，用 `/hooks` 查看已配置的 hooks。

### 7.3 MCP（Model Context Protocol）

```bash
claude mcp add    # 连接外部工具
```

MCP 让 Claude 能与外部系统对话：Notion、Figma、数据库、监控系统等。

### 7.4 Skills（技能）

Skills = 可复用的领域知识 + 工作流，按需加载，不膨胀每次会话的上下文。

```markdown
# .claude/skills/api-conventions/SKILL.md
---
name: api-conventions
description: REST API 设计规范
---
# API 规范
- URL 路径用 kebab-case
- JSON 属性用 camelCase
- 列表接口必须分页
- URL 路径中做版本号 (/v1/, /v2/)
```

调用方式：输入 `/api-conventions` 或 Claude 自动识别并加载。

**注意**：传统的 `.claude/commands/` 自定义命令已与 Skills 统一，新建推荐用 `.claude/skills/`。

### 7.5 Subagent（子代理）

在 `.claude/agents/` 中定义专门的子代理：

```markdown
# .claude/agents/security-reviewer.md
---
name: security-reviewer
description: 代码安全审查
tools: Read, Grep, Glob, Bash
model: opus
---
你是高级安全工程师。审查代码中的：
- 注入漏洞（SQL、XSS、命令注入）
- 认证和授权缺陷
- 代码中的密钥或凭据
- 不安全的数据处理

提供具体行号引用和修复建议。
```

使用：`用 subagent 做一次安全审查。`

---

## 八、模型选择策略

| 模型 | 适用场景 | 切换方式 |
|------|---------|---------|
| **Sonnet** | 日常编码、快速迭代、简单任务 | `/model sonnet` |
| **Opus** | 复杂架构决策、难 debug、大型重构规划 | `/model opus` |
| **Haiku** | 快速问答、简单补全 | `/model haiku` |

**Opusplan 混合模式**：用 Opus 做规划，用 Sonnet 做执行——兼顾质量和速度。

---

## 九、常见反模式与规避

| 反模式 | 症状 | 解决方案 |
|--------|------|---------|
| **厨房水槽会话** | 一个会话里混了多个无关任务 | 不同任务之间 `/clear` |
| **反复纠正** | 纠正了两三次还是不对 | `/clear`，写更好的初始 prompt |
| **CLAUDE.md 过度臃肿** | Claude 忽略你的规则 | 精简到只留"删掉会出错"的内容 |
| **信任但不验证** | 看着对但有边缘情况 bug | 始终提供验证手段（测试/截图/脚本） |
| **无限探索** | 让 Claude "调查"但不限范围 | 限定范围或用 subagent |

---

## 十、日常效率技巧

### CLI 工具集成

安装 `gh`（GitHub CLI）让 Claude 能直接操作 PR、Issue：

```
看一下 PR #234 的 review comments，逐个解决。
```

Claude 也擅长学习新 CLI 工具：

```
用 'sentry-cli --help' 学习 sentry 工具，然后用它查最近 24 小时的错误。
```

### Writer/Reviewer 模式

| 会话 A（Writer） | 会话 B（Reviewer） |
|-----------------|-------------------|
| "实现 API 限流中间件" | |
| | "Review @src/middleware/rateLimiter.ts，找边缘情况、竞态条件、和现有中间件的一致性问题。" |
| "根据 review 反馈修改：[粘贴 B 的输出]" | |

### GitHub App 自动 Review

```
/install-github-app
```

安装后 Claude 会自动 review 你的 PR。

---

## 附：常用内置命令速查

| 命令 | 功能 |
|------|------|
| `/init` | 生成 CLAUDE.md |
| `/compact` | 压缩上下文 |
| `/clear` | 清空上下文 |
| `/model` | 切换模型 |
| `/rewind` | 回退到检查点 |
| `/btw` | 侧边快问 |
| `/permissions` | 管理权限 |
| `/hooks` | 查看 hooks |
| `/rename` | 重命名会话 |
| `/context` | 查看上下文使用情况 |
| `/plugin` | 浏览插件市场 |

---

*本指南基于 Claude Code 2026 年 3 月最新文档编写。更多信息参见 [code.claude.com/docs](https://code.claude.com/docs)。*
