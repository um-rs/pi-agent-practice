# 实践 08｜集成验收与演示小组版 Pi Agent 项目同步记录

- **小组编号与组织**：第 26 组 · [`WeLikeVibeCoding`](https://github.com/WeLikeVibeCoding)
- **组长（统一验收汇总人）**：刘力阁（`LiuLige`，GitHub：[`um-rs`](https://github.com/um-rs)）
- **小组仓库**：[`https://github.com/WeLikeVibeCoding/pi-hunnu-2026`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026)
- **实践 06 需求立项 Issue**：[`WeLikeVibeCoding/pi-hunnu-2026#1`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/issues/1)
- **核心功能与运行说明 PR**：[`WeLikeVibeCoding/pi-hunnu-2026#7`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/pull/7)
- **小组仓库运行说明文档**：`docs/07-handoff-usage-guide.md`
- **小组仓库复验核对清单**：`docs/08-acceptance-checklist.md`

---

## 一、固定版本基线与交付说明

| 版本节点 | 提交号 / 链接 | 说明 |
| :--- | :--- | :--- |
| **课程原版基线版本** | [`c3cc91632d0a1950fb122605b190233f2aa0006e`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/commit/c3cc91632d0a1950fb122605b190233f2aa0006e) | 课程版 Pi `1.5.2` 初始基线 |
| **实践 06 需求立项版本** | [`4349e62a2`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/commit/4349e62a2) | 合入原版实测现状分析与 `docs/06-feature-proposal.md` |
| **核心功能候选交付提交** | [`82356ab65`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/commit/82356ab65)（`PR #7`） | `.pi/extensions/handoff/` 完整实现、单测与运行说明，待组员交叉评审合入 `main` 后生成最终固定合并提交号 |

> **协作合规约定**：严格遵循实践 07 & 08 要求——作者本人不在组员评审前自行合并 `PR #7`，也不以主要实现者的自测代替非主要实现者的新目录独立复验。组员完成 `PR #7` 交叉评审并由非主要实现者（如任务 `#6` 负责人 `CirnoNine9`）在全新检出目录完成复验后，固定最终交付提交号并关闭需求 Issue `#1`。

---

## 二、原版 vs 小组版三类用例对照预核验汇总（组长开发者预检记录）

为确保非主要实现者在新检出目录能够一次无障碍复现，组长已在课程版 Pi `1.5.2` 真机环境完成全部三类用例预检（截图见 [`practice-06/images/`](../practice-06/images/) 与 [`practice-07/images/`](../practice-07/images/)）：

| 用例类别 | 相同输入 / 操作步骤 | 课程原版（`c3cc91632`）实际结果 | 小组交付版（`/handoff` 扩展）实际结果 |
| :--- | :--- | :--- | :--- |
| **1. 正常使用对比** | 读取含标识 `grp26-handoff-902` 的文件 → 查看足迹并导出 `.md` → 开启新会话并在不调用工具条件下询问文件名与标识 | `/session` 无文件列表；`/export *.md` 生成 349 KB HTML（首行 `<!DOCTYPE html>`）；`/new` 后模型无法回答前序文件名与标识 | `/handoff status` 列出 `handoff-demo.txt (read ×1)`；`/handoff save` 生成首行为 `# Pi 会话结构化交接单` 的脱敏 UTF-8 Markdown；`/handoff new` 后 **0 次工具调用**准确答出文件名与 `grp26-handoff-902` |
| **2. 边界情况** | 1) `/new` 空会话执行 `/handoff save`<br>2) `/handoff load .pi/handoff/not-exist.md`<br>3) `/handoff save ../outside-leak.md --force`<br>4) 含 `sk-...` 模拟密钥与深层子目录保存 | 原版无 `/handoff` 命令 | 1) 空会话弹出黄色提示，不生成空文件；<br>2) 缺失文件给出清晰报错不崩溃；<br>3) `../` 越界路径被安全拦截，工作区外无文件产生；<br>4) 子目录自动创建，密钥脱敏为 `***REDACTED***`，主目录脱敏为 `~` |
| **3. 回归验证** | `--version`、`-p`、`/session`、`/export *.jsonl`、`/export *.html`、`--no-extensions` | 均正常工作 | 版本号仍为 `1.5.2`；`.jsonl` 首行含 `"type":"session"`；`.html` 首行为 `<!DOCTYPE html>`；`--no-extensions` 启动时回退纯净基线 |

---

## 三、小组汇报演示脚本提纲（10–15 分钟展示参考）

1. **痛点现场重现（3 分钟）**：展示基线版 Pi 在多轮工具调用后 `/session` 看不到文件台账、`/export notes.md` 实为数百 KB HTML、`/new` 新会话彻底失忆的三项实测证据。
2. **小组版同输入演示（5 分钟）**：在固定交付版本下用同一 `handoff-demo.txt` 演示 `/handoff status` → `/handoff save`（展示脱敏后的清爽 Markdown）→ `/handoff new` 一键开启新会话并零工具调用回答前序标识。
3. **边界拦截与回归验证（3 分钟）**：现场演示空会话保护、`../` 工作区越界拦截，以及 `/export out.html` 与 `--no-extensions` 零回归。
4. **团队协作链路展示（3 分钟）**：展示小组仓库 Project 看板、需求 Issue `#1`、五人任务 Issues `#2`–`#6`、PR 交叉评审与非主要实现者新目录独立复验记录。
