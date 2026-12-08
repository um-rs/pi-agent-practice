# 实践 06｜Pi Agent 已有功能分析与小组需求设计个人同步报告

- **小组编号与角色**：第 26 组（组长：刘力阁 `LiuLige`）
- **GitHub 登录名**：`um-rs`
- **小组仓库地址**：[`https://github.com/WeLikeVibeCoding/pi-hunnu-2026`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026)
- **小组需求分析原始文档**：[`docs/06-feature-proposal.md`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/blob/main/docs/06-feature-proposal.md)
- **小组仓库需求 Issue**：[`WeLikeVibeCoding/pi-hunnu-2026#1`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/issues/1)
- **课程版 Pi 基线提交号**：`c3cc91632d0a1950fb122605b190233f2aa0006e`（版本 `1.5.2`）
- **本人贡献说明**：作为第 26 组组长，负责在课程版基线提交上执行原版对比实测与截图取证、结合源码核查既有命令等价能力、汇总撰写小组需求分析报告 `docs/06-feature-proposal.md`、在小组仓库开启 Issues 并提交需求立项 Issue `#1`，同时制定全组 5 名成员的实践 07 协作分工方案。

---

## 一、任务一：课程原版基线运行与现状分析

在 `WeLikeVibeCoding/pi-hunnu-2026` 基线提交 `c3cc91632d0a1950fb122605b190233f2aa0006e`（Pi `1.5.2`）下，围绕“多阶段编码与多人协作中的会话结构化交接与新会话低成本续接”场景开展实测：

| 用户想完成什么 | 原版如何操作，实际结果是什么 | 哪些需求还无法完成，遇到了什么问题 |
| :--- | :--- | :--- |
| **盘点当前分支读写过哪些文件、跑过哪些命令** | 在完成 `read handoff-demo.txt`（含随机验证标识 `grp26-handoff-902`）后运行 `/session`；仅展示会话路径、UUID 与 `Messages: Total: 5, Tools: 1 calls`、`Tokens: Input: 10,926` 等汇总数字。 | 不输出任何具体文件路径、读写次数、失败状态或 Shell 命令清单，已 `read` 但未修改的关键参考文件在 `git status` 中也无法追踪。 |
| **导出精简脱敏、可纳入 Git 评审的 Markdown 交接单** | 执行 `/export /tmp/p6-baseline-note.md`，提示导出成功，但落盘文件大小为 `349,746` 字节，首行为 `<!DOCTYPE html>`；若用 `.jsonl` 则导出底层全量原始事件流。 | 原版无结构化工程交接单导出能力，且不会自动脱敏会话中出现的 API Key / Token 与个人主目录路径。 |
| **开启 `/new` 干净会话并低成本承接上一阶段上下文** | 执行 `/new`（`✓ New session started`）后不调用工具询问上一会话读取的文件名与标识，模型明确答复缺少交接上下文，无法确认。 | `-c` / `/fork` 会携带旧会话上万 Token 的原始 `toolResult`；`/new` 则完全失忆；`/compact` 强依赖在线模型请求且只原地改写当前会话。 |

### 既有命令与内置扩展核对结论

经核对 `packages/coding-agent/src/core/slash-commands.ts`、`session-export.ts` 与 `.pi/extensions/import-repro.ts`：
- `/session`、`/export`、`/compact`、`/new`、`/fork`、`/clone`、`/resume` 及内置 `/ir` 扩展均未提供**“本地确定性提取文件/命令工作台账 → 脱敏落盘 Markdown 交接单 → 一键注入全新 `/new` 会话”**的能力。

### 基线实测证据截图

![基线实测图 1：/session 仅展示数字统计，/export .md 后缀实为 349KB HTML](images/06-baseline-session-export.png)

![基线实测图 2：/new 开启新会话后完全丢失前序交接文件与验证标识](images/06-baseline-new-no-handoff.png)

---

## 二、任务二：`/handoff` 结构化会话交接扩展方案与五人分工

### 1. 功能设计与架构路线
采用项目级 Pi 官方扩展接口（`.pi/extensions/handoff/`），**零侵入核心 `packages/` 源码**，注册 `/handoff` 命令（`status` / `save` / `load` / `new` / `clear` / `help`）：
- `extractor.ts`：遍历 `sessionManager.getBranch()` 提取当前有效分支诉求、`read`/`write`/`edit` 文件台账（含错误标记）、Shell 命令与最新结论（自动忽略 `/tree` 废弃分支）；
- `redact.ts`：自动脱敏 `sk-*`、`ghp_*`、`github_pat_*`、`Bearer`、键值凭据及本机 `/Users/<name>` / `C:\Users\<name>` 路径（统一替换为 `~`）；
- `formatter.ts` & `storage.ts`：校验工作区相对路径安全边界（拦截 `../` 越界与超大二进制文件），自动创建嵌套子目录，输出标准 UTF-8 Markdown 并封装 `handoff-context` 上下文消息；
- `index.ts`：注册斜杠命令、子命令补全与会话启动状态栏同步钩子。

### 2. 第 26 组五人协作分工表（对应小组仓库 Issues `#2`–`#6`）

| 任务 Issue | 负责人 | 任务分工内容 |
| :--- | :--- | :--- |
| [`#2`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/issues/2) | 刘力阁（`um-rs`） | 实现 `.pi/extensions/handoff/` 核心模块、`/handoff` 命令闭环、基础单测与开发者真机验证 |
| [`#3`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/issues/3) | 罗伟城（`xiangsi-max`） | 实机评审核心功能 PR，补充连接串/URL 参数增强脱敏规则与状态栏优化 |
| [`#4`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/issues/4) | 付国瑞（`fugory`） | 补充分支过滤、`isError` 标记、越界路径与 UTF-8 编码独立边界单元测试 |
| [`#5`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/issues/5) | 李首冲（`seteor-re`） | 完善跨平台固定版本运行说明与交接场景演示指南并实跑复核 |
| [`#6`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/issues/6) | 钟潇（`CirnoNine9`） | 非主要实现者新目录检出固定交付提交号，独立复验正常/边界/回归三类用例并输出实践 08 报告 |

### 3. 三条验收标准摘要
1. **正常使用**：完成文件读取后运行 `/handoff status` 与 `/handoff save`，生成首行为 `# Pi 会话结构化交接单` 的脱敏 UTF-8 Markdown；运行 `/handoff new` 后不调用工具追问，模型直接准确答出原文件名与验证标识。
2. **边界情况**：空会话保存防误写提示、缺失文件与 `../` 越界路径安全拦截、嵌套子目录自动创建与模拟密钥 `***REDACTED***` 脱敏全部符合预期。
3. **回归验证**：`--version`（`1.5.2`）、`-p`、`/session`、`/export *.jsonl`、`/export *.html`、`--no-extensions` 均与原版一致。
