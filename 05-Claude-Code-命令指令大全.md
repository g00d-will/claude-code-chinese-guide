# Claude Code 命令指令大全

> 涵盖所有内置命令、CLI 参数、快捷键、特殊输入模式，
> 按使用频率和功能模块分类，附使用场景与技巧。
> 基于 2026 年 3 月最新文档。

---

## 目录

1. [模块一：会话控制命令（最高频）](#模块一会话控制命令最高频)
2. [模块二：上下文与记忆管理](#模块二上下文与记忆管理)
3. [模块三：模型与思维控制](#模块三模型与思维控制)
4. [模块四：权限与安全](#模块四权限与安全)
5. [模块五：项目初始化与配置](#模块五项目初始化与配置)
6. [模块六：Git 与代码协作](#模块六git-与代码协作)
7. [模块七：Skill、Plugin、Agent 管理](#模块七skillpluginagent-管理)
8. [模块八：MCP 外部集成](#模块八mcp-外部集成)
9. [模块九：Bundled Skills（内置高级技能）](#模块九bundled-skills内置高级技能)
10. [模块十：CLI 启动参数大全](#模块十cli-启动参数大全)
11. [模块十一：键盘快捷键大全](#模块十一键盘快捷键大全)
12. [模块十二：特殊输入模式](#模块十二特殊输入模式)
13. [模块十三：信息查看与调试](#模块十三信息查看与调试)
14. [模块十四：界面与显示](#模块十四界面与显示)
15. [模块十五：账户与平台](#模块十五账户与平台)

---

## 模块一：会话控制命令（最高频）

这些是你每天使用最多的命令，掌握它们就掌握了 Claude Code 80% 的操作。

### `/clear`

**别名**：`/reset`、`/new`

**功能**：清空当前对话历史，释放上下文空间，开始全新对话。

**使用场景**：
- 切换到不相关的任务时（**最重要的使用场景**）
- 上下文窗口接近满时
- 纠正了两三次还不对时，用更好的 prompt 重新开始

**原理**：Claude 的上下文窗口是有限的。随着对话积累，旧内容会干扰新任务的执行质量。`/clear` 彻底重置上下文，让下一个任务从干净的状态开始。

**技巧**：
```
场景：你刚做完一个 bug 修复，现在要开始一个新功能
操作：/clear
然后开始新功能的 prompt

场景：Claude 纠正了两次还是不对
操作：/clear
写一个更具体的初始 prompt（融入前两次的教训）
```

---

### `/compact [instructions]`

**功能**：压缩当前对话，保留关键信息，释放上下文空间。可附带指令指定保留重点。

**使用场景**：
- 上下文快满了但还想继续当前任务
- 长时间调试/开发中，需要释放空间但保留进展

**原理**：Claude 会把长对话总结为精简版本，优先保留代码变更、文件状态、关键决策等。你可以通过 instructions 参数控制保留什么。

**技巧**：
```
/compact                         # 默认压缩
/compact 保留所有修改过的文件列表     # 指定保留内容
/compact 保留数据库 schema 变更和测试命令  # 保留特定技术上下文
```

也可以在 CLAUDE.md 中配置默认压缩策略：
```markdown
# 压缩时始终保留：修改过的文件列表、失败的测试名、数据库 schema
```

---

### `/rewind`

**别名**：`/checkpoint`

**快捷键**：`Esc` + `Esc`（连按两下 Escape）

**功能**：打开回退菜单，可恢复对话和/或代码到之前的任意检查点。也可以选择从某条消息开始压缩总结。

**使用场景**：
- Claude 的修改出了问题，想回到之前的状态
- 想尝试不同的实现方案
- 只想回退代码但保留对话上下文

**原理**：Claude 在每次执行操作前自动创建检查点（类似游戏存档）。检查点会跟踪对话状态和代码状态，支持独立恢复。

**技巧**：
```
操作方式：
1. 按 Esc + Esc 打开回退菜单
2. 选择要回到的检查点
3. 选择恢复类型：
   - 只恢复对话
   - 只恢复代码
   - 两者都恢复
   - 从选中消息开始总结（部分压缩）

高级：检查点跨会话持久化，关闭终端后重新打开还能回退。
注意：只跟踪 Claude 做的改动，外部修改不在检查点中。
```

---

### `/resume [session]`

**别名**：`/continue`

**CLI 等价**：`claude --continue`（继续最近会话）、`claude --resume`（选择会话）

**功能**：恢复之前的对话会话。无参数时打开会话选择器，有参数时按 ID 或名称精确恢复。

**使用场景**：
- 下班前中断的任务，第二天继续
- 切换不同的工作流（每个工作流一个会话）
- 长期项目的持续开发

**技巧**：
```
/resume                    # 打开会话选择器
/resume oauth-migration    # 按名称恢复
/resume abc123             # 按 ID 恢复

搭配 /rename 使用效果最佳：
/rename oauth-migration    # 先命名
# ... 干别的事 ...
/resume oauth-migration    # 后续恢复
```

---

### `/rename [name]`

**功能**：给当前会话命名。名称会显示在 prompt 栏和 `/resume` 列表中。不带参数时自动从对话内容生成名称。

**使用场景**：
- 并行多个工作流时区分会话
- 为重要会话加书签

**技巧**：
```
/rename feature-auth          # 手动命名
/rename                       # 自动生成名称
/rename [TODO] payment-refactor  # 加状态标记
```

---

### `/fork [name]`

**功能**：在当前对话的当前位置创建一个分叉。新分叉继承所有历史但后续各走各的路。

**使用场景**：
- 想探索两种不同的实现方案
- 当前对话要保留，但想试一个冒险的改动

---

### `/btw <question>`

**功能**：在不添加到对话历史的情况下问一个侧边问题。回答以弹出层形式展示，按 Space/Enter/Esc 关闭。

**使用场景**：
- Claude 正在执行任务时快速查一个细节
- 不想污染主上下文的快速提问

**原理**：`/btw` 能看到完整的当前对话（所以能回答关于已有上下文的问题），但不能使用任何工具（不能读文件、跑命令），回答也不会进入对话历史。复用父对话的 prompt cache，成本很低。

**技巧**：
```
/btw 那个配置文件叫什么来着？
/btw refreshToken 的过期时间设的多少？
/btw 这个函数是在哪个 PR 里加的？

注意：/btw 与 subagent 是相反的——
- /btw：看得到上下文，但没有工具
- subagent：有工具，但上下文是空的
```

---

## 模块二：上下文与记忆管理

### `/context`

**功能**：可视化当前上下文使用情况。以彩色网格展示，并给出优化建议。

**使用场景**：
- 感觉 Claude 开始"忘事"或质量下降时
- 想了解上下文被什么占满了
- 检查 Skills 是否超出字符预算

**技巧**：
```
/context
→ 如果超过 70%，考虑 /compact
→ 如果超过 90%，考虑 /clear
→ 如果提示 Skills 被排除，设置 SLASH_COMMAND_TOOL_CHAR_BUDGET 环境变量
```

---

### `/memory`

**功能**：编辑 CLAUDE.md 记忆文件、启用/禁用 auto-memory、查看自动记忆条目。

**使用场景**：
- 查看和编辑项目级/全局 CLAUDE.md
- 管理 Claude 自动学习的记忆条目

**原理**：CLAUDE.md 是 Claude 每次会话加载的持久化上下文。Auto-memory 让 Claude 自动从对话中提取有用信息写入 CLAUDE.md。

---

### `/init`

**功能**：分析当前项目结构，自动生成初始 CLAUDE.md 文件。

**使用场景**：
- 在新项目中首次使用 Claude Code
- 想让 Claude 基于项目自动推断规范

**原理**：分析 package.json、目录结构、配置文件等，检测构建系统、测试框架、代码模式，生成 CLAUDE.md 草稿。

**技巧**：
```
/init 之后务必手动审查和精简生成的 CLAUDE.md。
自动生成的内容通常偏多，需要删掉显而易见的规则。
```

---

### `/export [filename]`

**功能**：将当前对话导出为纯文本。可指定文件名直接保存，或打开对话框选择复制/保存。

**使用场景**：
- 保存重要的调研/规划对话供日后参考
- 分享对话给同事

---

## 模块三：模型与思维控制

### `/model [model]`

**功能**：切换 AI 模型。支持左右方向键调整 effort level。更改立即生效。

**可选模型**：
- `sonnet`（Claude Sonnet 4.6）——日常编码
- `opus`（Claude Opus 4.6）——复杂任务
- `haiku`（Claude Haiku 4.5）——快速问答

**快捷键**：`Alt+P`（Windows/Linux）或 `Option+P`（macOS）

**技巧**：
```
/model opus      # 切到 Opus 做复杂规划
/model sonnet    # 切回 Sonnet 做日常编码
/model haiku     # 用 Haiku 做简单补全

在 /model 选择界面中，左右方向键调整 effort level
```

---

### `/effort [low|medium|high|max|auto]`

**功能**：设置模型的"努力程度"。`low`/`medium`/`high` 跨会话持久化。`max` 仅限当前会话且需要 Opus 4.6。`auto` 重置为默认。

**使用场景**：
- 简单任务设 `low` 节省 token
- 复杂架构决策设 `high` 或 `max`
- 日常开发保持 `medium`

**原理**：控制 Claude 的推理深度。低 effort 跳过深度思考直接回答，高 effort 触发更多内部推理步骤。

---

### `/fast [on|off]`

**功能**：切换 Fast Mode。开启后 Claude 会使用更快的响应策略。

---

### `/plan`

**功能**：直接进入 Plan Mode。

**快捷键**：`Shift+Tab` 或 `Alt+M` 在 Plan Mode 和 Normal Mode 之间切换。

**使用场景**：
- 做调研和规划时，防止 Claude 修改代码
- 分析问题、制定方案的阶段

**原理**：Plan Mode 下 Claude 只能读文件和回答问题，不能写文件或执行命令。这保证了探索阶段的安全性。

---

## 模块四：权限与安全

### `/permissions`

**别名**：`/allowed-tools`

**功能**：查看和管理工具权限。设置哪些工具/命令可以自动执行，哪些需要确认。

**使用场景**：
- 减少频繁的权限确认弹窗
- 为特定命令设置自动授权
- 查看当前的权限配置

**技巧**：
```
/permissions
→ 添加允许规则：Bash(npm run *)、Bash(git *)
→ 添加拒绝规则：Bash(rm -rf *)

权限语法：
- Bash(npm run *)    → 允许所有 npm run 开头的命令
- Read               → 允许所有文件读取
- Skill(deploy *)    → 允许 deploy 技能
```

---

### `/sandbox`

**功能**：启用/关闭沙箱模式（OS 级别的文件系统和网络隔离）。

**使用场景**：
- 在处理不信任的代码时
- 想让 Claude 更自由操作但限制影响范围

**原理**：沙箱通过操作系统级别的容器化限制 Claude 的文件系统和网络访问权限。在沙箱内，Claude 可以更自由地操作而不用担心意外破坏。

---

### `/hooks`

**功能**：查看当前配置的所有 Hooks。

**使用场景**：
- 检查哪些自动化规则在生效
- 调试 Hook 不触发的问题

---

## 模块五：项目初始化与配置

### `/config`

**别名**：`/settings`

**功能**：打开设置界面。可调整主题、模型、输出风格等。

---

### `/statusline`

**功能**：配置 Claude Code 的状态栏显示。可描述你想要的内容，或无参数时自动配置。

**使用场景**：
- 在状态栏显示上下文使用率、当前模型、token 消耗
- 显示 git 分支、时间等信息

**技巧**：
```
/statusline 显示上下文使用百分比、当前模型和 token 使用量

也可以通过 CLI 配置：
claude config set statusLine '上下文: {context_percent}% | {model}'
```

---

### `/keybindings`

**功能**：打开或创建键绑定配置文件。

---

### `/terminal-setup`

**功能**：配置终端键绑定（如 Shift+Enter）。在 VS Code、Alacritty、Warp 等终端中需要运行此命令。

**原理**：Shift+Enter 在 iTerm2/WezTerm/Ghostty/Kitty 中开箱即用，但其他终端需要安装键绑定映射。

---

### `/add-dir <path>`

**功能**：给当前会话添加额外的工作目录。

**使用场景**：
- 需要同时操作多个相关项目
- Monorepo 中需要访问其他 package

---

## 模块六：Git 与代码协作

### `/diff`

**功能**：打开交互式 diff 查看器。显示未提交的改动和每轮 Claude 操作的 diff。用左右箭头切换视图，上下箭头浏览文件。

**使用场景**：
- 审查 Claude 做的改动
- 在提交前确认所有修改

---

### `/pr-comments [PR]`

**功能**：获取并显示 GitHub PR 的评论。自动检测当前分支对应的 PR，或手动指定 PR 号/URL。需要安装 `gh` CLI。

**使用场景**：
```
/pr-comments           # 当前分支的 PR
/pr-comments 187       # 指定 PR 号
/pr-comments https://github.com/org/repo/pull/187
```

---

### `/install-github-app`

**功能**：为仓库安装 Claude GitHub Actions App。引导你选择仓库并配置集成。

**效果**：安装后 Claude 会自动 review 你在该仓库的 PR。

---

### `/security-review`

**功能**：分析当前分支上待提交的改动，检查安全漏洞。审查 git diff，识别注入、认证问题、数据暴露等风险。

---

## 模块七：Skill、Plugin、Agent 管理

### `/skills`

**功能**：列出所有可用的 Skills。

---

### `/plugin`

**功能**：管理 Claude Code 插件。浏览市场、安装、卸载。

**使用场景**：
```
/plugin                  # 打开插件管理界面
/plugin install code-review@claude-code-marketplace  # 安装插件
```

---

### `/reload-plugins`

**功能**：重新加载所有活跃插件，应用待生效的变更。不需要重启。

---

### `/agents`

**功能**：管理 Subagent 配置。列出所有已配置的 subagent，按来源分组。

---

### `/<skill-name> [arguments]`

**功能**：调用自定义 Skill 或 Bundled Skill。

**原理**：Skills 是定义在 `.claude/skills/` 中的 SKILL.md 文件，Claude 可以自动加载（当相关时）或你手动调用。`$ARGUMENTS` 占位符会被你传入的参数替换。

**技巧**：
```
/fix-issue 1234              # 调用自定义 skill，传入 issue 号
/api-conventions              # 加载 API 规范 skill
/deploy staging               # 调用部署 skill
```

---

## 模块八：MCP 外部集成

### `/mcp`

**功能**：管理 MCP（Model Context Protocol）服务器连接和 OAuth 认证。

**使用场景**：
- 连接外部工具（数据库、Jira、Figma 等）
- 查看已连接的 MCP 服务器状态
- 处理 OAuth 认证

**CLI 等价**：
```bash
claude mcp add <name>        # 添加 MCP 服务器
claude mcp list              # 列出已连接的服务器
claude mcp remove <name>     # 移除服务器
```

---

## 模块九：Bundled Skills（内置高级技能）

这些是 Claude Code 自带的高级技能，以 Prompt 驱动（非固定逻辑），能生成子代理、读文件、适应你的代码库。

### `/batch <instruction>`

**功能**：编排大规模并行代码变更。先调研代码库，把任务拆分为 5-30 个独立单元，展示计划。批准后为每个单元生成一个独立 agent，在隔离的 git worktree 中工作，各自实现、测试、开 PR。

**使用场景**：
```
/batch 把 src/ 中所有 Solid 组件迁移到 React
/batch 给所有公开函数添加 JSDoc 注释
/batch 把 PropTypes 替换为 TypeScript 类型
```

**原理**：自动创建多个隔离 worktree → 每个 worktree 一个 agent → 并行执行 → 各自开 PR。

---

### `/simplify [focus]`

**功能**：审查你最近修改的文件，查找代码复用、质量和效率问题，然后修复。并行启动三个 review agent，汇总发现并应用修复。

**使用场景**：
```
/simplify                            # 全面审查
/simplify focus on memory efficiency # 聚焦特定方面
/simplify focus on error handling    # 聚焦错误处理
```

---

### `/debug [description]`

**功能**：通过读取会话调试日志来排查当前 Claude Code 会话的问题。可附加描述以聚焦分析。

**使用场景**：
- Claude Code 本身行为异常时
- 某个工具或 Hook 不按预期工作时

---

### `/loop [interval] <prompt>`

**功能**：在会话保持打开期间，按间隔反复执行一个 prompt。适合轮询部署状态、看护 PR 等。

**使用场景**：
```
/loop 5m 检查部署是否完成
/loop 10m 看一下 PR review 有没有新评论
/loop 1m 监控测试运行状态
```

---

### `/claude-api`

**功能**：加载 Claude API 参考材料。根据项目语言（Python/TypeScript/Java/Go/Ruby/C#/PHP/cURL）加载对应的 SDK 文档和 Agent SDK 参考。当代码中 import `anthropic` 或 `@anthropic-ai/sdk` 时也会自动激活。

---

## 模块十：CLI 启动参数大全

这些参数在启动 Claude Code 时使用（`claude [flags]`）。

### 核心参数

| 参数 | 简写 | 功能 | 示例 |
|------|------|------|------|
| `--print` | `-p` | 非交互模式（headless），输出结果后退出 | `claude -p "解释这个项目"` |
| `--continue` | `-c` | 继续当前目录最近的会话 | `claude -c` |
| `--resume` | `-r` | 按 ID 或名称恢复指定会话 | `claude -r "auth-refactor"` |
| `--worktree` | `-w` | 在隔离的 git worktree 中启动 | `claude -w feature-auth` |
| `--model` | | 指定模型 | `claude --model opus` |
| `--name` | `-n` | 设置会话名称 | `claude -n "my-feature"` |
| `--verbose` | | 详细日志 | `claude --verbose` |
| `--version` | `-v` | 显示版本号 | `claude -v` |

### 输入输出控制

| 参数 | 功能 | 示例 |
|------|------|------|
| `--output-format` | 输出格式：`text`/`json`/`stream-json` | `claude -p "..." --output-format json` |
| `--json-schema` | JSON Schema 约束输出结构 | `claude -p "..." --json-schema '{...}'` |
| `--input-format` | 输入格式：`text`/`stream-json` | `claude -p --input-format stream-json` |
| `--include-partial-messages` | 包含流式部分消息 | 需要 `--output-format stream-json` |

### System Prompt 控制

| 参数 | 功能 | 示例 |
|------|------|------|
| `--system-prompt` | **替换**整个 system prompt | `claude --system-prompt "You are..."` |
| `--system-prompt-file` | 从文件**替换** system prompt | `claude --system-prompt-file ./prompt.txt` |
| `--append-system-prompt` | **追加**到默认 system prompt 末尾 | `claude --append-system-prompt "Always use TS"` |
| `--append-system-prompt-file` | 从文件**追加**到 system prompt | `claude --append-system-prompt-file ./rules.txt` |

**技巧**：大多数情况下用 `--append-system-prompt`。只有需要完全控制 prompt 时才用 `--system-prompt`。

### 权限与安全

| 参数 | 功能 | 示例 |
|------|------|------|
| `--allowedTools` | 允许自动执行的工具 | `--allowedTools "Read,Edit,Bash(git *)"` |
| `--disallowedTools` | 完全禁用的工具 | `--disallowedTools "Bash(rm *)"` |
| `--tools` | 限制可用工具集 | `--tools "Bash,Edit,Read"` |
| `--dangerously-skip-permissions` | 跳过所有权限确认⚠️ | 仅在沙箱中使用 |
| `--allow-dangerously-skip-permissions` | 允许此选项但不立即激活 | 与 `--permission-mode` 组合 |
| `--permission-mode` | 指定权限模式 | `claude --permission-mode plan` |
| `--permission-prompt-tool` | MCP 工具处理权限弹窗 | 非交互模式用 |

### 会话管理

| 参数 | 功能 | 示例 |
|------|------|------|
| `--fork-session` | 恢复时创建新 session ID（不覆盖原会话） | `claude --resume abc --fork-session` |
| `--session-id` | 使用指定的 session UUID | `claude --session-id "550e8400-..."` |
| `--no-session-persistence` | 不保存会话到磁盘 | headless 一次性任务 |
| `--from-pr` | 恢复与特定 PR 关联的会话 | `claude --from-pr 123` |

### 资源控制

| 参数 | 功能 | 示例 |
|------|------|------|
| `--max-turns` | 限制 agent 执行轮次 | `claude -p --max-turns 3 "..."` |
| `--max-budget-usd` | 限制 API 花费上限（美元） | `claude -p --max-budget-usd 5.00 "..."` |
| `--effort` | 设置 effort level | `claude --effort high` |
| `--fallback-model` | 主模型过载时的回退模型 | `claude -p --fallback-model sonnet "..."` |

### 集成与扩展

| 参数 | 功能 | 示例 |
|------|------|------|
| `--add-dir` | 添加额外工作目录 | `claude --add-dir ../apps ../lib` |
| `--mcp-config` | 加载 MCP 配置文件 | `claude --mcp-config ./mcp.json` |
| `--strict-mcp-config` | 只使用指定的 MCP 配置 | 与 `--mcp-config` 搭配 |
| `--plugin-dir` | 加载插件目录 | `claude --plugin-dir ./my-plugins` |
| `--agent` | 指定当前会话的 agent | `claude --agent my-custom-agent` |
| `--agents` | 动态定义 subagents（JSON） | `claude --agents '{...}'` |
| `--chrome` | 启用 Chrome 浏览器集成 | `claude --chrome` |
| `--no-chrome` | 禁用 Chrome 集成 | `claude --no-chrome` |
| `--ide` | 连接 IDE | `claude --ide` |
| `--settings` | 加载额外设置文件 | `claude --settings ./settings.json` |
| `--setting-sources` | 指定设置源 | `claude --setting-sources user,project` |

### 远程与协作

| 参数 | 功能 | 示例 |
|------|------|------|
| `--remote` | 在 claude.ai 上创建远程会话 | `claude --remote "Fix the login bug"` |
| `--remote-control` / `--rc` | 启动交互式会话并允许远程控制 | `claude --rc "My Project"` |
| `--teleport` | 将远程会话转移到本地终端 | `claude --teleport` |
| `--teammate-mode` | Agent Teams 队友显示模式 | `claude --teammate-mode tmux` |

### 调试

| 参数 | 功能 | 示例 |
|------|------|------|
| `--debug` | 开启调试模式 | `claude --debug "api,hooks"` |
| `--disable-slash-commands` | 禁用所有命令和技能 | 排查冲突时用 |
| `--betas` | 包含 beta headers | `claude --betas interleaved-thinking` |

### 子命令

| 命令 | 功能 |
|------|------|
| `claude update` | 更新到最新版本 |
| `claude auth login` | 登录（支持 `--email` 和 `--sso`） |
| `claude auth logout` | 登出 |
| `claude auth status` | 查看认证状态 |
| `claude agents` | 列出所有 subagent |
| `claude mcp` | 管理 MCP 服务器 |
| `claude remote-control` | 启动远程控制服务器 |
| `claude config set` | 设置配置项 |

---

## 模块十一：键盘快捷键大全

### 通用控制

| 快捷键 | 功能 | 说明 |
|--------|------|------|
| `Esc` | 打断 Claude | 立即停止当前操作，保留上下文 |
| `Esc` + `Esc` | 回退/总结 | 打开 rewind 菜单 |
| `Ctrl+C` | 取消输入或生成 | 标准中断 |
| `Ctrl+D` | 退出会话 | EOF 信号 |
| `Ctrl+G` | 在编辑器中打开 | 用默认编辑器编辑 prompt 或回复 |
| `Ctrl+L` | 清屏 | 保留对话历史 |
| `Ctrl+O` | 切换详细输出 | 显示工具使用细节 |
| `Ctrl+R` | 反向搜索历史 | 交互式搜索之前的命令 |
| `Ctrl+B` | 后台运行 | 把当前命令移到后台（tmux 用户按两次） |
| `Ctrl+F` | 杀死所有后台 agent | 3 秒内按两次确认 |
| `Ctrl+T` | 切换任务列表 | 显示/隐藏终端状态区的任务列表 |
| `Shift+Tab` / `Alt+M` | 切换权限模式 | 在 Auto-Accept / Plan / Normal 间切换 |
| `Alt+P` / `Option+P` | 切换模型 | 不清空 prompt 直接切换 |
| `Alt+T` / `Option+T` | 切换 extended thinking | 需要先运行 `/terminal-setup` |
| `Ctrl+V` / `Cmd+V` | 粘贴图片 | 粘贴剪贴板中的图片 |

### 文本编辑

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+K` | 删除到行尾（保存到粘贴板） |
| `Ctrl+U` | 删除整行（保存到粘贴板） |
| `Ctrl+Y` | 粘贴已删除的文本 |
| `Alt+Y` | 循环粘贴历史（在 `Ctrl+Y` 后使用） |
| `Alt+B` | 向后移动一个词 |
| `Alt+F` | 向前移动一个词 |

### 多行输入

| 方式 | 快捷键 | 适用终端 |
|------|--------|---------|
| 反斜杠转义 | `\` + `Enter` | 所有终端 |
| macOS 默认 | `Option+Enter` | macOS |
| Shift+Enter | `Shift+Enter` | iTerm2/WezTerm/Ghostty/Kitty（原生支持） |
| 控制序列 | `Ctrl+J` | 所有终端 |
| 粘贴模式 | 直接粘贴 | 用于粘贴代码块 |

---

## 模块十二：特殊输入模式

### `!` Bash 模式

在输入前加 `!` 可以直接执行 Bash 命令，不经过 Claude 解释或审批。命令和输出会加入对话上下文。

```
! npm test
! git status
! ls -la
```

**特性**：
- 支持 Tab 自动补全（基于之前的 `!` 命令历史）
- 支持 `Ctrl+B` 后台运行
- 按 `Esc`/`Backspace`/`Ctrl+U`（空 prompt 时）退出 Bash 模式

### `@` 文件引用

在 prompt 中输入 `@` 触发文件路径自动补全。

```
看一下 @src/auth/session.ts 的实现
```

### Vim 模式

输入 `/vim` 启用。支持完整的 Vim 编辑体验：

**模式切换**：`Esc`（Normal）、`i`/`I`/`a`/`A`/`o`/`O`（Insert）

**Normal 模式导航**：`h`/`j`/`k`/`l`、`w`/`e`/`b`、`0`/`$`/`^`、`gg`/`G`、`f{char}`/`t{char}`

**Normal 模式编辑**：`x`/`dd`/`D`、`dw`/`de`/`db`、`cc`/`C`、`cw`/`ce`/`cb`、`yy`/`Y`/`yw`、`p`/`P`、`>>`/`<<`、`J`、`.`

**文本对象**：`iw`/`aw`、`i"`/`a"`、`i(`/`a(`、`i{`/`a{`

---

## 模块十三：信息查看与调试

### `/cost`

**功能**：显示当前会话的 token 使用统计。

### `/usage`

**功能**：显示计划使用限额和速率限制状态。

### `/stats`

**功能**：可视化每日使用量、会话历史、连续使用记录、模型偏好。

### `/insights`

**功能**：生成一份分析报告，包含项目活跃区域、交互模式、摩擦点。

### `/doctor`

**功能**：诊断并验证 Claude Code 安装和设置是否正确。

### `/debug [description]`

**功能**：通过读取会话调试日志排查问题。

### `/release-notes`

**功能**：查看完整的版本变更日志。

### `/status`

**功能**：打开状态页，显示版本、模型、账户和连接信息。

---

## 模块十四：界面与显示

### `/theme`

**功能**：更改颜色主题。包含亮色/暗色变体、色盲友好主题和使用终端调色板的 ANSI 主题。

### `/color [color|default]`

**功能**：设置当前会话的 prompt 栏颜色。

**可用颜色**：`red`、`blue`、`green`、`yellow`、`purple`、`orange`、`pink`、`cyan`、`default`

**使用场景**：
```
/color red          # 标记高风险操作会话
/color green        # 标记安全的只读操作
/color default      # 重置
```

### `/copy`

**功能**：将 Claude 最后一条回复复制到剪贴板。有代码块时显示交互式选择器。

### `/vim`

**功能**：在 Vim 和 Normal 编辑模式之间切换。

---

## 模块十五：账户与平台

### `/login` / `/logout`

**功能**：登录/登出 Anthropic 账户。

### `/extra-usage`

**功能**：配置额外用量，在达到速率限制时继续工作。

### `/privacy-settings`

**功能**：查看和更新隐私设置。仅 Pro/Max 计划用户可用。

### `/upgrade`

**功能**：打开升级页面。

### `/passes`

**功能**：分享免费试用（如果账户有资格）。

### `/feedback [report]`

**别名**：`/bug`

**功能**：提交关于 Claude Code 的反馈或 bug 报告。

### `/desktop`

**别名**：`/app`

**功能**：在 Claude Code Desktop 应用中继续当前会话。仅 macOS/Windows。

### `/mobile`

**别名**：`/ios`、`/android`

**功能**：显示下载 Claude 移动应用的二维码。

### `/install-slack-app`

**功能**：安装 Claude Slack 应用。

### `/stickers`

**功能**：订购 Claude Code 贴纸。（是的，这是真的。）

### `/remote-control`

**别名**：`/rc`

**功能**：让当前会话可以从 claude.ai 远程控制。

### `/remote-env`

**功能**：配置 `--remote` 启动的远程会话的默认环境。

### `/tasks`

**功能**：列出和管理后台任务。

### `/exit`

**别名**：`/quit`

**功能**：退出 CLI。

---

## 附录：命令速查索引（字母排序）

| 命令 | 模块 | 一句话说明 |
|------|------|-----------|
| `/add-dir` | 配置 | 添加额外工作目录 |
| `/agents` | Agent | 管理 subagent 配置 |
| `/batch` | Bundled Skill | 大规模并行代码变更 |
| `/btw` | 会话控制 | 不污染上下文的快速问答 |
| `/chrome` | 配置 | 配置 Chrome 集成 |
| `/claude-api` | Bundled Skill | 加载 Claude API 参考 |
| `/clear` | 会话控制 | 清空上下文 |
| `/color` | 界面 | 设置 prompt 栏颜色 |
| `/compact` | 上下文 | 压缩对话 |
| `/config` | 配置 | 打开设置界面 |
| `/context` | 上下文 | 可视化上下文使用 |
| `/copy` | 界面 | 复制回复到剪贴板 |
| `/cost` | 信息 | token 使用统计 |
| `/debug` | Bundled Skill | 排查会话问题 |
| `/desktop` | 平台 | 在桌面应用中继续 |
| `/diff` | Git | 交互式 diff 查看 |
| `/doctor` | 调试 | 诊断安装问题 |
| `/effort` | 模型 | 设置 effort level |
| `/exit` | 基础 | 退出 |
| `/export` | 会话控制 | 导出对话 |
| `/extra-usage` | 账户 | 配置额外用量 |
| `/fast` | 模型 | 切换 fast mode |
| `/feedback` | 平台 | 提交反馈 |
| `/fork` | 会话控制 | 分叉当前对话 |
| `/help` | 基础 | 显示帮助 |
| `/hooks` | 安全 | 查看 hooks |
| `/ide` | 配置 | 管理 IDE 集成 |
| `/init` | 配置 | 生成 CLAUDE.md |
| `/insights` | 信息 | 生成使用分析报告 |
| `/install-github-app` | Git | 安装 GitHub App |
| `/install-slack-app` | 平台 | 安装 Slack App |
| `/keybindings` | 配置 | 配置键绑定 |
| `/login` | 账户 | 登录 |
| `/logout` | 账户 | 登出 |
| `/loop` | Bundled Skill | 定时循环执行 prompt |
| `/mcp` | MCP | 管理外部集成 |
| `/memory` | 上下文 | 编辑 CLAUDE.md |
| `/mobile` | 平台 | 下载移动应用 |
| `/model` | 模型 | 切换模型 |
| `/passes` | 账户 | 分享免费试用 |
| `/permissions` | 安全 | 管理权限 |
| `/plan` | 模型 | 进入 Plan Mode |
| `/plugin` | Plugin | 管理插件 |
| `/pr-comments` | Git | 查看 PR 评论 |
| `/privacy-settings` | 账户 | 隐私设置 |
| `/release-notes` | 信息 | 版本变更日志 |
| `/reload-plugins` | Plugin | 重载插件 |
| `/remote-control` | 远程 | 允许远程控制 |
| `/remote-env` | 远程 | 配置远程环境 |
| `/rename` | 会话控制 | 重命名会话 |
| `/resume` | 会话控制 | 恢复会话 |
| `/rewind` | 会话控制 | 回退到检查点 |
| `/sandbox` | 安全 | 启用沙箱模式 |
| `/security-review` | Git | 安全审查改动 |
| `/simplify` | Bundled Skill | 代码质量审查 + 修复 |
| `/skills` | Skill | 列出技能 |
| `/stats` | 信息 | 使用统计 |
| `/status` | 信息 | 状态信息 |
| `/statusline` | 配置 | 配置状态栏 |
| `/stickers` | 彩蛋 | 订购贴纸 |
| `/tasks` | 后台 | 管理后台任务 |
| `/terminal-setup` | 配置 | 配置终端键绑定 |
| `/theme` | 界面 | 更改主题 |
| `/upgrade` | 账户 | 升级计划 |
| `/usage` | 信息 | 查看使用限额 |
| `/vim` | 界面 | 切换 Vim 模式 |

---

*本文档基于 Claude Code 2026 年 3 月官方文档编写。*
*参考：[Built-in Commands](https://code.claude.com/docs/en/commands) | [CLI Reference](https://code.claude.com/docs/en/cli-reference) | [Interactive Mode](https://code.claude.com/docs/en/interactive-mode)*
