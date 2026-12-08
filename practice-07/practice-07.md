# 实践 07｜使用 GitHub Projects 协作开发 Pi Agent 个人作业报告

- **小组编号与角色**：第 26 组（组长：刘力阁 `LiuLige`）
- **GitHub 登录名**：`um-rs`
- **小组仓库地址**：[`https://github.com/WeLikeVibeCoding/pi-hunnu-2026`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026)
- **实践 06 需求立项 Issue**：[`WeLikeVibeCoding/pi-hunnu-2026#1`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/issues/1)
- **我负责的任务 Issue**：[`WeLikeVibeCoding/pi-hunnu-2026#2`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/issues/2)（`实践课7：[任务] 实现会话交接扩展核心模块与 /handoff 命令闭环`）
- **我发起的功能实现 PR**：[`WeLikeVibeCoding/pi-hunnu-2026#7`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/pull/7)（分支 `feat/session-handoff`，提交 [`82356ab65`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/commit/82356ab65)）

---

## 一、小组任务拆解与协作分工（Issues `#1`–`#6`）

围绕需求立项 [`#1`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/issues/1)，我在小组仓库开启 Issues 功能并按全组 5 名成员拆解指派了独立可追溯的任务 Issue：

| Issue 编号 | 任务标题 | 指派负责人 | 当前状态与说明 |
| :--- | :--- | :--- | :--- |
| [`#1`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/issues/1) | `实践课6：Pi Agent已有功能分析与需求设计 [第26组]` | `um-rs` | 需求立项与原版实测基线文档已合入 `main` |
| [`#2`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/issues/2) | `实践课7：[任务] 实现会话交接扩展核心模块与 /handoff 命令闭环` | `um-rs` | **本人负责**：已通过 [`PR #7`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/pull/7) 完整交付，进入 `In review` 等待组员实跑评审 |
| [`#3`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/issues/3) | `实践课7：[任务] 增强交接卡片敏感信息脱敏规则与状态栏交互并评审核心 PR` | `xiangsi-max` | 已指派：评审 `PR #7` 并补充增强脱敏规则 PR |
| [`#4`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/issues/4) | `实践课7：[任务] 补充 /handoff 边界场景自动化单元测试与异常路径复核` | `fugory` | 已指派：补充独立 Vitest 边界单元测试 PR |
| [`#5`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/issues/5) | `实践课7：[任务] 编写小组版 Pi 固定版本运行说明与交接场景演示指南` | `seteor-re` | 已指派：跨平台运行文档完善与实跑复核 PR |
| [`#6`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/issues/6) | `实践课7：[任务] 新目录独立检出复验三类验收用例并输出实践08验收记录` | `CirnoNine9` | 已指派：非主要实现者新目录独立复验与实践 08 报告 PR |

---

## 二、本人技术实现详解（`.pi/extensions/handoff/`）

从默认分支 `main` 创建工作分支 `feat/session-handoff`，通过 Pi 官方 `ExtensionAPI` 实现零核心侵入的结构化会话交接扩展：

1. **`types.ts` & `extractor.ts`（活动分支确定性提取）**：
   - 调用 `ctx.sessionManager.getBranch()` 严格遍历当前有效分支（自动过滤 `/tree` 废弃分支）；
   - 建立 `toolCallId -> toolResult.isError` 索引表，分类提取 `read` / `write` / `edit` 涉及文件的相对路径、读写次数与异常标记，以及 `bash` / `powershell` / `!` 执行命令与助手阶段结论。
2. **`redact.ts`（敏感凭据与主目录路径自动脱敏）**：
   - 自动掩码 `sk-*`、`ghp_*`、`github_pat_*`、`Bearer` 与键值形式密码/令牌为 `***REDACTED***`；
   - 自动将 `/Users/<name>` 与 `C:\Users\<name>` 替换为 `~`，保障交接单可安全入库共享。
3. **`formatter.ts` & `storage.ts`（Markdown 序列化与工作区安全边界）**：
   - 输出首行为 `# Pi 会话结构化交接单` 的 UTF-8 Markdown 与内联预览卡片；
   - 支持嵌套子目录自动创建，严格拦截 `../` 工作区越界读写、空文件、二进制文件与 > `64 KB` 超大文件加载。
4. **`index.ts`（斜杠命令与真机联调迭代修复）**：
   - 注册 `/handoff`（`status` / `save` / `load` / `new` / `clear` / `help`）与 `session_start` / `session_tree` 状态栏恢复钩子；
   - **真机联调发现并修复的两项工程细节**：
     1) **单回车提交流畅度**：在 `getArgumentCompletions` 中当用户输入已完全匹配子命令名（如 `/handoff status`）时返回 `null` 收起补全弹窗，避免用户按两次回车；
     2) **会话切换上下文生命周期**：在 `/handoff new` 调用 `ctx.newSession({ withSession })` 时，将 `setStatus` 与 `notify` 移入 `withSession(nextCtx)` 回调使用新会话的 `ReplacedSessionContext`，彻底消除会话替换后的旧 `ctx` 失效报错。

---

## 三、单元测试与课程版 Pi `1.5.2` 真机验证证据

### 1. 自动化单元测试与类型检查
- 执行 `./node_modules/.bin/vitest run .pi/extensions/handoff/handoff.test.ts`：**4/4 测试用例全部通过（165ms）**；
- 执行 `./node_modules/.bin/tsc --strict --noEmit`：**0 类型诊断错误**。

### 2. 真机运行截图（正常、边界、回归）

#### （1）正常使用：`/handoff status` 预览与 `/handoff save` 嵌套子目录脱敏落盘
![实测 1：/handoff status 工作足迹预览与 /handoff save 脱敏落盘](images/07-s1-normal-status-save.png)

#### （2）正常使用：`/handoff new` 一键切换新会话后 **0 工具调用**准确回答前序交接信息
![实测 2：/handoff new 一键切换新会话并零工具调用回答前序标识](images/07-s2-normal-handoff-new-carryover.png)

#### （3）边界情况：空会话防误写、缺失文件加载提示与 `../` 越界路径安全拦截
![实测 3：空会话保护、缺失文件提示与 ../ 工作区越界拦截](images/07-s3-boundary-guards.png)

#### （4）回归验证：`/session`、`/export *.jsonl` 与 `/export *.html` 原有功能零破坏
![实测 4：/session、/export .jsonl 与 .html 原有功能回归验证](images/07-s4-regression-checks.png)
