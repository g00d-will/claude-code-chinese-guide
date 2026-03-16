# Claude Code 最佳实践：并行开发与大型代码库 Prompt 指南

> 基于《高级技巧：并行开发与大型代码库实战》，提供完整的 Prompt 工程方法论、
> 真实场景示例、以及大规模操作的避坑指南。

---

## 目录

1. [应用场景与完整 Prompt 示例](#一应用场景与完整-prompt-示例)
2. [如何为高级场景编写提示词](#二如何为高级场景编写提示词)
3. [避坑指南：大规模操作的注意事项](#三避坑指南大规模操作的注意事项)

---

## 一、应用场景与完整 Prompt 示例

### 场景 1：Worktree 多任务并行开发

**背景**：你需要同时推进三个独立的功能，互不阻塞。

**启动三个并行会话**：

```bash
# 终端 1：认证功能
claude -w feature-oauth

# 终端 2：支付重构
claude -w refactor-payment

# 终端 3：性能优化
claude -w perf-optimization
```

**每个会话的 Prompt**：

会话 1（认证功能）：
```
当前在 feature-oauth 分支的 worktree 中。

任务：实现 Google OAuth 登录。

步骤：
1. 读 src/auth/ 理解现有认证架构
2. 安装 passport-google-oauth20
3. 实现 OAuth 回调处理（参考 @src/auth/localStrategy.ts 的模式）
4. 写集成测试
5. 跑全量 auth 相关测试
6. commit 并推到远程

每步完成后运行 pnpm typecheck 验证。
```

会话 2（支付重构）：
```
当前在 refactor-payment 分支的 worktree 中。

任务：将 Stripe SDK 从 v10 升级到 v14。

步骤：
1. 用 subagent 调查 src/payments/ 中所有 Stripe API 调用
2. 列出 v10 到 v14 的 breaking changes 和对应代码
3. 逐个修改，每改一个调用点就跑对应的测试
4. 全部改完后跑支付模块的全量测试
5. commit 并推到远程

注意：不要改变任何支付流程的业务逻辑。
```

会话 3（性能优化）：
```
当前在 perf-optimization 分支的 worktree 中。

任务：优化首页 API 响应时间。

步骤：
1. 用 subagent 分析 src/api/home.ts 的所有数据库查询
2. 找出 N+1 查询、缺失索引、不必要的 JOIN
3. 优化查询（用 eager loading 替代 lazy loading）
4. 添加必要的数据库索引
5. 写一个简单的性能测试脚本对比前后
6. 跑功能测试确认不影响正确性
7. commit 并推到远程
```

---

### 场景 2：Agent Teams 前后端联动开发

**背景**：需要新增一个"活动管理"模块，包含前端页面和后端 API。

```
我要用 Agent Teams 实现一个"活动管理"模块。

整体需求：
- 管理员可以创建、编辑、删除活动
- 活动有标题、描述、开始/结束时间、参与人数上限
- 前端需要列表页和编辑页

任务分配：
- Teammate A（后端）：
  1. 在 src/db/schema.ts 中添加 events 表定义
  2. 生成数据库迁移
  3. 在 src/api/events.ts 中实现 CRUD 端点
  4. 参考 @src/api/products.ts 的模式
  5. 写 API 集成测试

- Teammate B（前端）：
  1. 在 src/pages/ 中创建 EventList 和 EventEdit 页面
  2. 参考 @src/pages/ProductList.tsx 的模式
  3. 调用 Teammate A 实现的 API
  4. 写组件测试

- Teammate C（E2E）：
  1. 等 A 和 B 完成后
  2. 写端到端测试覆盖：创建活动 → 编辑 → 删除
  3. 运行全量 E2E 测试

完成后，每个 teammate review 其他人的代码。
```

---

### 场景 3：大规模代码迁移（Fan-Out）

**背景**：把项目中 200+ 个文件从 CommonJS 迁移到 ES Modules。

**第一步：调研与规划（交互模式）**

```
[Plan Mode]
分析项目中所有使用 CommonJS 的文件：
1. 统计有多少文件用 require()
2. 按复杂度分类：
   - 简单（只有 require/module.exports）
   - 中等（有动态 require 或条件导出）
   - 复杂（有 __dirname/__filename 或 require.resolve）
3. 列出每类的代表文件和迁移策略
4. 输出完整文件列表到 migration-files.txt
```

**第二步：小批量验证（交互模式）**

```
从 migration-files.txt 中取前 3 个"简单"类型的文件，
逐个迁移为 ES Modules。

迁移规则：
- require() → import
- module.exports → export / export default
- __dirname → import.meta.dirname
- __filename → import.meta.filename

每个文件改完后运行：
1. pnpm typecheck
2. pnpm test -- [相关测试文件]

如果有测试失败，修复后再继续下一个。
```

**第三步：全量并行执行（Headless 脚本）**

```bash
#!/bin/bash
# esm-migration.sh

# 读取分类后的文件列表
SIMPLE_FILES=$(grep "^SIMPLE:" migration-files.txt | cut -d: -f2)
MEDIUM_FILES=$(grep "^MEDIUM:" migration-files.txt | cut -d: -f2)
COMPLEX_FILES=$(grep "^COMPLEX:" migration-files.txt | cut -d: -f2)

# 1. 并行处理简单文件（4个并发）
echo "$SIMPLE_FILES" | xargs -P 4 -I {} \
  claude -p "将 {} 从 CommonJS 迁移到 ES Modules。
规则：require→import, module.exports→export, __dirname→import.meta.dirname。
迁移后运行 pnpm typecheck 确认类型正确。
成功返回 OK，失败返回 FAIL:原因。" \
  --allowedTools "Read,Edit,Bash(pnpm typecheck)" \
  --output-format json

# 2. 串行处理中等复杂度文件（需要更多上下文）
echo "$MEDIUM_FILES" | while read file; do
  claude -p "将 $file 从 CommonJS 迁移到 ES Modules。
这个文件有动态 require 或条件导出，需要特别注意：
- 动态 require：改为 dynamic import()
- 条件导出：改为具名导出 + 重新组织
迁移后运行 pnpm typecheck 和相关测试。" \
    --allowedTools "Read,Edit,Bash(pnpm *)" \
    --output-format json
done

# 3. 复杂文件留给交互模式处理
echo "以下复杂文件需要手动处理："
echo "$COMPLEX_FILES"
```

---

### 场景 4：跨仓库重构协调

**背景**：你的微服务架构中，需要统一 3 个服务的错误响应格式。

```
我需要统一 3 个微服务的 API 错误响应格式。

目标格式：
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "人类可读的错误描述",
    "details": [具体的字段错误]
  }
}

用 3 个 worktree 分别处理：

Worktree 1（user-service）：
claude -w unify-errors-user
→ "读 user-service/src/middleware/errorHandler.ts
   改为统一的错误格式。更新所有 controller 中的错误抛出方式。
   运行 user-service 的测试确认通过。"

Worktree 2（order-service）：
claude -w unify-errors-order
→ 同样的处理方式

Worktree 3（payment-service）：
claude -w unify-errors-payment
→ 同样的处理方式

最后在一个新的会话中验证三个服务的错误格式一致性。
```

---

### 场景 5：CI/CD 自动化流水线

**背景**：在 GitHub Actions 中集成 Claude Code 做自动 code review。

**GitHub Actions 配置**：

```yaml
# .github/workflows/ai-review.yml
name: AI Code Review
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: AI Review
        run: |
          gh pr diff ${{ github.event.pull_request.number }} | \
          claude -p "你是一个资深代码审查员。
          审查以下 PR diff，关注：
          1. 安全漏洞（注入、XSS、权限绕过）
          2. 性能问题（N+1 查询、内存泄漏、不必要的计算）
          3. 逻辑错误（边缘情况、竞态条件）
          4. 代码规范（参考我们项目的 CLAUDE.md）

          输出格式：
          - 🔴 Blocker: [描述]（文件:行号）
          - 🟡 Warning: [描述]（文件:行号）
          - 🔵 Suggestion: [描述]（文件:行号）

          如果没有发现问题，输出 ✅ LGTM" \
          --output-format json | jq -r '.result' > review.txt

      - name: Post Review Comment
        run: gh pr comment ${{ github.event.pull_request.number }} -F review.txt
```

**Prompt 说明**：
- 角色设定 + 审查维度明确
- 输出格式结构化（方便机器解析和人类阅读）
- 有"无问题"的默认输出

---

### 场景 6：自动测试生成流水线

**背景**：为缺少测试的模块批量生成测试。

```bash
#!/bin/bash
# generate-tests.sh

# 1. 找出没有测试的源文件
claude -p "分析 src/ 目录，找出所有没有对应测试文件的 .ts 文件。
规则：src/foo.ts 对应的测试是 src/__tests__/foo.test.ts。
输出没有测试的文件列表，每行一个。" \
  --output-format json | jq -r '.result' > untested-files.txt

# 2. 按文件重要性排序（导出的函数越多越重要）
claude -p "读 untested-files.txt 中的文件列表。
按文件重要性排序（导出的函数/类越多越重要）。
输出排序后的列表。" \
  --output-format json | jq -r '.result' > sorted-untested.txt

# 3. 为 top 10 文件生成测试
head -10 sorted-untested.txt | xargs -P 2 -I {} \
  claude -p "给 {} 写全面的单元测试。
要求：
- 每个导出函数至少 3 个测试（正常 + 边缘 + 错误）
- 用真实的测试数据
- mock 外部依赖但不 mock 内部逻辑
- 放在对应的 __tests__/ 目录下

写完后运行测试确认通过。
成功返回 OK:[测试文件路径]，失败返回 FAIL:[原因]。" \
  --allowedTools "Read,Edit,Write,Bash(pnpm test *)"
```

---

### 场景 7：数据库 Schema 大规模重构

**背景**：需要将单体数据库拆分为领域化的 schema。

```
[Plan Mode]
当前数据库有 45 张表全在 public schema 里。
我要按领域拆分为 4 个 schema：
- auth（用户、角色、权限相关）
- commerce（订单、商品、支付相关）
- content（文章、评论、标签相关）
- system（配置、日志、审计相关）

分析所有表和外键关系，制定拆分方案：
1. 每张表应该归属哪个 schema
2. 跨 schema 的外键如何处理
3. 应用层代码哪些地方需要改
4. 迁移脚本的执行顺序（考虑外键约束）

输出完整的迁移计划。
```

```
按计划执行 schema 拆分。

分 4 步执行，每步完成后验证：

第一步：创建新 schema + 移动表（不改代码）
→ 验证：数据库连接正常，所有查询能跑

第二步：更新 ORM schema 定义
→ 验证：pnpm typecheck 通过

第三步：更新应用层的查询和引用
→ 验证：pnpm test 通过

第四步：清理旧的引用和注释
→ 验证：全量测试 + lint
```

---

### 场景 8：Hooks 自动化流水线

**背景**：为团队配置一套完整的代码质量 hooks。

```
帮我配置一套完整的 Claude Code hooks：

1. PostToolUse hook（文件编辑后）：
   - 对 .ts/.tsx 文件自动运行 eslint --fix
   - 对 .py 文件自动运行 black + isort
   - 对 .css/.scss 文件自动运行 prettier

2. PreToolUse hook（文件写入前）：
   - 阻止对 src/generated/ 目录的直接修改
   - 阻止对 .env 和 .env.* 文件的修改
   - 阻止对 package-lock.json 的直接修改（应该通过 npm install）

3. PostToolUse hook（Bash 命令后）：
   - 如果运行了 npm install 或 pnpm add，自动更新 lock file
   - 如果运行了数据库迁移，自动 dump schema

把配置写入 .claude/settings.json。
然后用 /hooks 确认配置正确。
```

---

### 场景 9：Monorepo 全局重构

**背景**：Monorepo 中 8 个 package 都需要从 Jest 迁移到 Vitest。

```
[Plan Mode]
分析 monorepo 中所有 package 的 Jest 配置和测试文件：
1. 每个 package 有多少测试文件
2. 用了哪些 Jest 特有的 API
3. 有没有自定义的 Jest transformer 或 matcher
4. 按迁移难度排序

输出迁移计划。
```

**并行执行脚本**：

```bash
#!/bin/bash
# jest-to-vitest.sh

PACKAGES=(
  "packages/shared"      # 最简单，先验证
  "packages/utils"
  "packages/ui-components"
  "packages/api-client"
  "packages/auth"
  "packages/analytics"
  "packages/admin"
  "packages/app"         # 最复杂，最后处理
)

# 先在最简单的 package 上验证迁移方案
claude -p "将 ${PACKAGES[0]} 从 Jest 迁移到 Vitest。
步骤：
1. 替换 jest.config.ts → vitest.config.ts
2. 更新 package.json 中的 scripts 和 devDependencies
3. 全局替换 Jest API → Vitest API（jest.fn→vi.fn, jest.mock→vi.mock 等）
4. 处理特殊语法差异
5. 运行 vitest 确认所有测试通过
报告迁移结果和遇到的问题。" \
  --allowedTools "Read,Edit,Bash(pnpm *),Bash(npx *)"

# 验证通过后，对中间难度的 packages 并行处理
echo "${PACKAGES[@]:1:5}" | tr ' ' '\n' | xargs -P 3 -I {} \
  claude -p "将 {} 从 Jest 迁移到 Vitest。
使用与 packages/shared 相同的迁移方案。
如果遇到 shared 没有的情况，自行判断最佳迁移方式。
迁移后运行 vitest 确认测试通过。
成功返回 OK，失败返回 FAIL:原因。" \
  --allowedTools "Read,Edit,Bash(pnpm *),Bash(npx *)"

# 最复杂的 package 用交互模式手动处理
echo "请在交互模式下处理: ${PACKAGES[-1]}"
```

---

### 场景 10：MCP 驱动的全栈工作流

**背景**：从 Jira issue 到代码实现的完整自动化。

```
连接了 Jira MCP 和 GitHub MCP。

完整工作流：
1. 从 Jira 获取 PROJ-1234 的需求详情
2. 分析需求，确定需要修改的文件
3. 创建 feature 分支
4. 实现功能
5. 写测试并确认通过
6. commit 并推到远程
7. 用 gh 创建 PR，描述中引用 Jira issue
8. 在 Jira 上把 issue 状态改为 "In Review"

开始执行。
```

---

## 二、如何为高级场景编写提示词

### 2.1 并行任务的 Prompt 设计原则

#### 原则一：明确隔离边界

并行任务最大的风险是**文件冲突**。Prompt 必须划清每个任务操作的文件范围。

```
❌ 差（没有隔离）：
"Teammate A 做前端，Teammate B 做后端"

✅ 好（明确边界）：
"Teammate A 只修改 src/pages/ 和 src/components/ 下的文件。
 Teammate B 只修改 src/api/ 和 src/services/ 下的文件。
 共享类型定义在 src/types/events.ts，由 Teammate B 先定义，A 等 B 完成后使用。"
```

#### 原则二：定义依赖顺序

```
❌ 差（没有依赖管理）：
"三个 teammate 各做各的"

✅ 好（有依赖链）：
"执行顺序：
 1. Teammate A 先完成数据库 schema 和类型定义
 2. Teammate B 等 A 完成后，基于类型定义开发 API
 3. Teammate C 等 B 完成后，基于 API 开发前端
 4. 最后 D 写 E2E 测试"
```

#### 原则三：每个并行任务独立可验证

```
❌ 差（验证耦合）：
"全部做完后跑一次测试"

✅ 好（每个任务独立验证）：
"Teammate A 完成后：运行 pnpm test:unit -- src/db/
 Teammate B 完成后：运行 pnpm test:api
 Teammate C 完成后：运行 pnpm test:components
 全部完成后：运行 pnpm test:e2e"
```

---

### 2.2 Fan-Out 脚本的 Prompt 设计

#### 要素一：清晰的成功/失败报告格式

```
✅ 好的 headless prompt：
"将 {file} 中的 moment.js 迁移到 dayjs。
迁移后运行 pnpm test -- {file 对应的测试}。

报告格式：
- 成功：OK|{file}|{修改行数}
- 失败：FAIL|{file}|{错误类型}|{错误信息前 100 字符}"
```

这样做的好处：你可以用脚本批量解析结果，统计成功率，对失败的单独处理。

#### 要素二：限制工具权限

```bash
# ✅ 好：精确限制
--allowedTools "Read,Edit,Bash(pnpm test *),Bash(pnpm typecheck)"

# ❌ 差：过于宽泛
--allowedTools "Read,Edit,Bash"
# 这让 Claude 可以执行任意 Bash 命令，在无人值守模式下有风险
```

#### 要素三：幂等性设计

```
✅ 好的 prompt（幂等）：
"检查 {file} 是否已经使用 ES Modules 语法。
 如果已经是，返回 SKIP|{file}。
 如果不是，执行迁移，返回 OK|{file}。"

❌ 差的 prompt（非幂等）：
"把 {file} 中的 require 替换为 import。"
→ 如果脚本中断后重跑，已迁移的文件会被重复处理
```

---

### 2.3 大型代码库的 Prompt 层次结构

对于大型项目，你的 Prompt 需要形成一个层次结构：

```
Layer 1: CLAUDE.md（持久化的全局 Prompt）
  → 项目级别的规范，每次会话自动加载
  → 内容：代码风格、测试命令、架构规则

Layer 2: Skills（领域知识 Prompt）
  → 特定领域的知识和工作流，按需加载
  → 内容：API 规范、数据库约定、部署流程

Layer 3: Hooks（确定性 Prompt）
  → 必须执行的自动化规则
  → 内容：lint、format、安全检查

Layer 4: 会话 Prompt（一次性）
  → 当前任务的具体指令
  → 内容：做什么、怎么验证
```

**关键理解**：把"不变的"放到高层（CLAUDE.md/Skills/Hooks），把"变化的"放到低层（会话 Prompt）。这样你的会话 Prompt 可以很短，因为 Claude 已经知道项目规范了。

```
有了好的 CLAUDE.md 和 Skills 之后，会话 prompt 可以简短到：
"给 /api/events 加分页支持。参考 products 的实现。写测试。"

Claude 会自动应用 CLAUDE.md 中的：
- 代码风格
- 测试框架
- commit 格式
- 分页的实现模式（如果在 Skills 中定义了的话）
```

---

### 2.4 Headless Prompt 的结构化输出

在 CI/CD 和自动化场景中，Claude 的输出需要能被脚本解析。

**方法一：JSON Schema 约束**

```bash
claude -p "分析 src/ 中所有使用已废弃 API 的文件" \
  --output-format json \
  --json-schema '{
    "type": "object",
    "properties": {
      "files": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "path": {"type": "string"},
            "deprecated_apis": {
              "type": "array",
              "items": {"type": "string"}
            },
            "severity": {"enum": ["high", "medium", "low"]},
            "suggested_fix": {"type": "string"}
          },
          "required": ["path", "deprecated_apis", "severity"]
        }
      },
      "total_count": {"type": "integer"}
    },
    "required": ["files", "total_count"]
  }'
```

**方法二：在 Prompt 中指定输出格式**

```bash
claude -p "检查所有 API 端点的输入验证覆盖情况。

输出格式（严格遵守）：
ENDPOINT|方法|路径|验证状态|缺失的验证
示例：
PASS|POST|/api/users|完整|无
FAIL|PUT|/api/orders/:id|不完整|缺少 id 格式验证,缺少 body schema

每行一个端点，用 | 分隔。第一行是标题行。" \
  --output-format json
```

---

### 2.5 复杂重构的 Prompt 编排

大型重构需要多个 Prompt 按特定顺序编排：

```
═══════════════════════════════════════════
  重构编排：Session-based → JWT 认证迁移
═══════════════════════════════════════════

Phase 1: 调研（Plan Mode，Opus 模型）
┌─────────────────────────────────────────┐
│ /model opus                              │
│ [Plan Mode]                              │
│ 深度分析当前 session 认证的所有使用点。   │
│ 输出：影响范围报告 + 迁移风险评估        │
└─────────────────────────────────────────┘
         ↓ 输出保存到 MIGRATION-PLAN.md

Phase 2: 基础设施（Normal Mode，Sonnet）
┌─────────────────────────────────────────┐
│ /model sonnet                            │
│ 实现 JWT 基础设施：                      │
│ - token 生成/验证工具函数               │
│ - 中间件                                │
│ - 刷新机制                              │
│ 只做基础设施，不接入业务代码             │
│ → 验证：基础设施的单元测试通过           │
└─────────────────────────────────────────┘
         ↓ commit: "feat: add JWT infrastructure"

Phase 3: 双轨运行（Normal Mode，Sonnet）
┌─────────────────────────────────────────┐
│ 修改认证中间件支持 Session 和 JWT 双轨   │
│ 新请求用 JWT，旧 session 继续有效        │
│ → 验证：两种认证方式都能登录             │
└─────────────────────────────────────────┘
         ↓ commit: "feat: support dual auth (session + JWT)"

Phase 4: 逐步迁移（Fan-Out，Headless）
┌─────────────────────────────────────────┐
│ 对每个使用 session 的端点并行迁移         │
│ 用 claude -p 批量处理                    │
│ → 验证：每个端点的测试通过               │
└─────────────────────────────────────────┘
         ↓ commit: "refactor: migrate endpoints to JWT"

Phase 5: 清理（Normal Mode，Subagent Review）
┌─────────────────────────────────────────┐
│ 删除 session 相关代码                    │
│ 用 subagent review 确认没有遗漏          │
│ → 验证：全量测试 + 安全审计              │
└─────────────────────────────────────────┘
         ↓ commit: "chore: remove session auth code"
```

---

## 三、避坑指南：大规模操作的注意事项

### 3.1 并行开发的文件冲突

#### 问题：多个 worktree/teammate 修改了同一个文件

**预防**：

```
✅ 在 prompt 中明确文件边界：
"你只能修改以下文件：
 - src/api/events.ts（新建）
 - src/services/eventService.ts（新建）
 - src/db/schema.ts（只添加 events 表，不改其他表）

 禁止修改：
 - src/api/index.ts（路由注册由另一个 teammate 统一做）
 - src/types/（类型定义由 A 先完成）"

✅ 用 Hooks 阻止意外修改：
"写一个 PreToolUse hook：
 当前在 worktree feature-backend 中时，
 阻止对 src/pages/ 和 src/components/ 目录的写入。"
```

**发生冲突后的处理**：

```
合并 feature-auth 分支时有冲突。

冲突文件：src/db/schema.ts

帮我解决：
1. 用 git diff 看冲突内容
2. 保留两边的新增内容（两个分支分别加了不同的表）
3. 确保最终 schema 包含所有新表
4. 运行 pnpm typecheck 和 pnpm test 验证
```

---

### 3.2 Fan-Out 脚本的容错

#### 问题：批量处理 200 个文件，第 87 个失败了怎么办

**设计可恢复的脚本**：

```bash
#!/bin/bash
# resilient-migration.sh

RESULTS_DIR="./migration-results"
mkdir -p "$RESULTS_DIR"

cat files.txt | while read file; do
  result_file="$RESULTS_DIR/$(echo $file | tr '/' '_').json"

  # 跳过已成功的文件（幂等性）
  if [ -f "$result_file" ] && grep -q '"status":"OK"' "$result_file"; then
    echo "SKIP: $file (already done)"
    continue
  fi

  # 执行迁移
  claude -p "将 $file 从 CommonJS 迁移到 ES Modules。
  如果文件已经是 ESM 格式，返回 {\"status\":\"SKIP\",\"reason\":\"already ESM\"}。
  成功返回 {\"status\":\"OK\",\"changes\":改动行数}。
  失败返回 {\"status\":\"FAIL\",\"error\":\"错误描述\"}。" \
    --output-format json \
    --allowedTools "Read,Edit,Bash(pnpm typecheck)" \
    > "$result_file"

  echo "$(jq -r '.result.status' "$result_file"): $file"
done

# 汇总结果
echo "=== 迁移汇总 ==="
echo "成功: $(grep -l '"OK"' $RESULTS_DIR/*.json | wc -l)"
echo "跳过: $(grep -l '"SKIP"' $RESULTS_DIR/*.json | wc -l)"
echo "失败: $(grep -l '"FAIL"' $RESULTS_DIR/*.json | wc -l)"
echo ""
echo "失败文件："
grep -l '"FAIL"' $RESULTS_DIR/*.json | while read f; do
  echo "  $(basename $f .json | tr '_' '/'): $(jq -r '.result.error' $f)"
done
```

---

### 3.3 Headless 模式的成本控制

#### 问题：200 个 `claude -p` 调用的 token 成本失控

**预防措施**：

```
1. 限制每次调用的上下文
   → --allowedTools 只给必要的工具
   → 避免让 Claude 读不必要的文件

2. 先小批量测试成本
   → 先跑 3 个文件，计算平均 token 消耗
   → 估算总成本是否可接受

3. 简化 prompt
   ❌ "请全面分析这个文件的代码质量，考虑可维护性、
       可读性、性能、安全性、测试覆盖等方面..."
   ✅ "将 require 替换为 import。运行 typecheck。返回 OK 或 FAIL。"

4. 用 Haiku 处理简单任务
   claude -p "..." --model haiku
   → 简单的文本替换和格式调整用 Haiku 就够了

5. 设置超时和预算
   → 用 bash 的 timeout 命令限制单次调用时间
   timeout 120 claude -p "..." --allowedTools "..."
```

---

### 3.4 Agent Teams 的常见陷阱

#### 问题一：Teammate 之间的沟通成本过高

```
✅ 减少沟通的方法：
- 在 prompt 中预定义好接口契约
- 让 Teammate B 直接读 Teammate A 的输出文件，而非等待消息
- 用共享的类型定义文件作为"契约"

✅ 好的 prompt：
"Teammate A 先定义 src/types/events.ts（类型契约）。
 Teammate B 和 C 基于这个类型文件各自工作。
 不需要等 A 的实现完成，只要类型定义好了就可以开始。"
```

#### 问题二：Teammate 做了重复工作

```
✅ 预防方法：
"每个 teammate 工作前先检查共享的 TODO.md 文件。
 认领任务前在 TODO.md 中标记自己的名字。
 完成后更新状态。"
```

#### 问题三：Token 成本过高

```
✅ 控制成本：
- 2-3 个 teammate 就够了（超过 4 个效率不再线性增长）
- 简单子任务用标准 subagent 而不是 teammate
- 明确每个 teammate 的结束条件，避免无限探索
```

---

### 3.5 大型代码库探索的上下文爆炸

#### 问题：让 Claude 理解整个代码库，上下文瞬间满了

```
❌ 绝对不要这样做：
"读一下整个 src/ 目录，理解项目架构"

✅ 分层探索：
第一轮（主会话，5 分钟）：
"只看顶层目录结构和 README。
 给我一个 50 字的项目概述。"

第二轮（subagent，各自独立）：
"用 subagent 调查 src/auth/——只关注认证流程。"
"用 subagent 调查 src/api/——只关注端点列表和路由。"
"用 subagent 调查 src/db/——只关注 schema 和关系。"

第三轮（主会话，汇总）：
"根据 subagent 的报告，给我画一个模块关系图（文本版）。
 标出哪些模块之间有直接依赖。"
```

---

### 3.6 迁移脚本的回滚策略

```
大规模迁移前的安全网：

1. 确保在 git 分支上操作
   git checkout -b migration/cjs-to-esm

2. 每个 phase 结束后 commit
   → 方便按 phase 回滚

3. Fan-Out 前做 git stash 快照
   git stash push -m "pre-migration-snapshot"

4. 在 CLAUDE.md 中加回滚指令
   "如果迁移失败且无法修复，运行：
    git checkout -- [file] 恢复单个文件
    git reset --hard HEAD~1 回退最近一个 commit"

5. 对关键路径加保护 hook
   "写一个 hook：阻止删除 src/core/ 中的任何文件"
```

---

### 3.7 CI/CD 集成的安全注意事项

```
IMPORTANT 安全清单：

1. 在 CI 中永远使用 --allowedTools 限制权限
   ❌ 不限制 → Claude 可以执行任意命令
   ✅ 只给 Read,Grep,Glob → 只做分析不做修改

2. 不要在 CI prompt 中包含密钥
   ❌ "连接数据库 postgresql://user:pass@host/db"
   ✅ "使用环境变量 DATABASE_URL 连接数据库"

3. CI 中的 Claude 输出需要审查
   → 自动 review 的结果发到 PR comment 让人看
   → 不要自动 merge 基于 Claude 的判断

4. 限制 CI 中的 Claude 运行时间
   → 设置 timeout 避免失控
   → 监控 token 消耗

5. Pin Claude Code 版本
   → CI 中使用固定版本，不要用 latest
   npm install -g @anthropic-ai/claude-code@x.y.z
```

---

### 3.8 MCP 集成的常见问题

```
问题：MCP 连接不稳定或响应慢

应对策略：
1. 在 prompt 中加容错：
   "尝试从 Jira 获取 issue 详情。
    如果 MCP 调用失败，根据我给的描述继续工作。"

2. 用 CLI 工具作为备选：
   "优先用 Jira MCP 获取 issue。
    如果失败，用 curl 调 Jira REST API。"

3. 缓存频繁查询的结果：
   "把从 Figma 获取的设计 token 保存到 design-tokens.json。
    后续直接读这个文件，不要每次都查 Figma。"
```

---

### 3.9 Worktree 的磁盘空间问题

```
问题：多个 worktree 占用大量磁盘空间

预防：
1. 控制活跃 worktree 数量在 3-4 个
2. 完成后及时清理：
   "任务完成了。把改动 merge 到 main，然后删除这个 worktree。"
3. 监控磁盘使用：
   du -sh .claude/worktrees/*/
4. 定期清理：
   git worktree prune  # 清理已删除的 worktree 引用
```

---

## 附录：高级场景 Prompt 速查

| 场景 | Prompt 模板 |
|------|-----------|
| Worktree 并行 | `claude -w [分支名]` → `"当前在 [分支] worktree 中。任务：[描述]。步骤：[1,2,3]。验证：[测试命令]。"` |
| Agent Teams | `"用 Agent Teams。Teammate A 做 [任务A]（文件范围：[路径]）。Teammate B 做 [任务B]。依赖：B 等 A 完成 [什么] 后开始。"` |
| Fan-Out | `claude -p "[单文件任务描述]。成功返回 OK，失败返回 FAIL:原因。" --allowedTools "[精确工具列表]"` |
| CI Review | `gh pr diff N \| claude -p "审查 [维度列表]。输出格式：[结构化格式]。" --output-format json` |
| 大型重构 | `Phase 1(Plan+Opus) → Phase 2(基础设施) → Phase 3(双轨运行) → Phase 4(Fan-Out迁移) → Phase 5(清理+Review)` |
| Monorepo | `"分析所有 package 的 [问题]。按 [指标] 排序。先在最简单的 package 验证方案。"` |

---

*本指南基于《Claude Code 高级技巧：并行开发与大型代码库实战》编写，配合使用效果更佳。*
