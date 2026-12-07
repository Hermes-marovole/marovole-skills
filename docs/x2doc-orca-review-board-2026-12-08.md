# Orca 对话审查看板插件 `orca-review-board` 源码审计与取舍评估 - X2Doc 整理

> 来源：https://x.com/Astronaut_1216/status/2129544266590695804
> 作者：叫我阿杭（`@Astronaut_1216`）
> 原帖日期：2026-12-06（UTC 11:51）
> 整理时间：2026-12-08
> 开源仓库：https://github.com/ahang008/orca-review-board （`v0.1.0`，MIT，commit `8b6d07c`）
> 来自翡冷翠

---

## TL;DR

- **真痛点，不是伪需求**：虽然评论区有人质疑「Orca 实验性功能里不是早就有仪表板了吗」，但核查 Orca 官方文档（`orca.dev/docs/model/agents-sessions`）与 2026-12-06 当天新开的官方 Issue（`stablyai/orca#58480`）证实：官方 Agent Dashboard 已**停止对新用户开放**，且旧用户即便开了也缺少「隐藏 Bot 子 worker」与「点开查看不误消、需手动确认完成」的持久化中间态。
- **工程完成度远超一般「发布帖 demo」，但仍处于 v0.1.0 首发期**：本机 Orca `1.4.295` 只读浅克隆实跑三道官方门禁全部通过——`validate` 0 错、`test` **34/34 通过（199.69ms）**、`check` **3/3 面板场景 0 issues / 0 warnings**，5 条轮询 CLI 命令全部 `ok=True`。但仓库系 2026-12-06 当天新建（仅 1 个 commit、62 Stars），不是久经生产考验的成熟插件。
- **发现一个已在开源 PR 中实锤的崩溃 Bug（PR #1，尚未合并）**：`src/worker.ts` 第 230/397/403 行的后台刷新与发布未捕获 Promise 异常，一旦宿主 `orca.storage` 或 `orca.panels.post` 偶发 reject，Orca 会判定 worker 致命退出；连续崩溃 4 次后插件直接进入 `errored` 状态从侧栏与底栏消失（贡献者 `pstanton237` 一天内触发两次）。
- **隐私干净，但「仅 6 项权限」存在运行模型落差**：全仓源码审计零外网请求（无 `fetch`/`http`/`net`/`dns`），确实 100% 本地运行；但 `orca-plugin.json` 声明为 `execution: "trusted-worker"`（以当前用户权限运行独立 Node 进程），实际绕过声明的 6 项宿主 API，每 15 秒并发 `execFile` 5 条 `orca` CLI，且点击「去查看」时调用 `orca computer get-app-state / click` 走 macOS 无障碍树模拟点击原生标签页。
- **本机取舍结论**：本机 Orca `1.4.295` 当前已有 **19 个活跃 chat 会话全停在 `done` 状态**，且只装了 2 个官方主题插件，该插件与当前多 Agent 协作流直接互补。**结论：值得装、不换栈，但建议等 PR #1 合并或本地先打 3 行 `.catch()` 补丁后以 `orca plugin dev load` 试用，再决定是否长期安装。**

---

## 原帖核心内容与上下文链路

- **主帖快照（2026-12-08 fxtwitter 接口实测）**：`33,013` 浏览、`377` 赞、`56` 转发、`25` 回复、`601` 收藏、`3` 引用。**收藏/赞比达 `1.59`（601 / 377）**，属于典型的「实操工具收藏帖」而非情绪帖。
- **作者核心主张**（`@Astronaut_1216`，叫我阿杭，33,159 粉）：
  - 宣称开源 Orca 必备插件 `ahang008/orca-review-board`，「能 100 倍提升你和 Agent 的协作效率」，解决 Teamily 与 Orca 的共性问题——多 Agent 并行运行时缺少统一审核窗口。
  - 描述其个人工作流：在 Orca 每个工作区放一个主控 Agent，由 Bot 按任务式指挥派活给各区主控；将对话分为「进行中 / 待我审查 / 已完成（默认隐藏）」三态；「谁派的活归谁审，主控等子 agent 的过程中绝不提前打扰你让你审核，只有真等你验收或拍板的才会放在待审里面」。
  - 给出两种安装方式：在 Orca 对话里让 Agent 安装，或终端执行 `orca plugin install ahang008/orca-review-board` 确认权限启用。
- **关联线索**：
  - 引用前帖（`https://x.com/Astronaut_1216/status/2129453499306094924`，`2026-12-06 05:50 UTC`，60,114 浏览 / 233 收藏）预告该插件，并转发雪踏乌云 `@Pluvio9yte` 的 X Article《万字长文，Orca保姆级从 0 到 1 教程》（`https://x.com/Pluvio9yte/status/2128488283781116005`，`2026-12-03`，455,038 浏览 / 4,150 收藏）。
  - 作者补充回复两条：一条引流 Teamily AI 福利群（`2129557458330988669`），一条补发 Orca 官方仓库 `stablyai/orca`（`2129557478363058226`，截至 2026-12-08 为 `163,121` Stars / `10,484` Forks / MIT）。
  - **评论区关键质疑**（`@dora770702` 小哆啦，`2129585530509885615`）：*「但是本來就有儀表板了不是嗎？就在實驗性功能裡面，我看你沒有打開」*。

---

## 核心对账：评论区「官方已有仪表板」为什么挡不住它

查证 Orca 官方文档与 Issue 后，评论区的质疑只说对了一半，反而暴露出官方看板目前的两处结构性缺口：

| 维度 | Orca 官方 Agent Dashboard（实测文档 & Issue） | `orca-review-board` v0.1.0（源码实测） |
|---|---|---|
| **可用性** | 官方文档 `orca.dev/docs/model/agents-sessions` 明确写明：**已不再向新用户提供实验开关**；旧用户若关闭，下次打开 Settings 开关即永久消失 | 任意 Orca `>= 1.4.248` 用户可直接安装到右侧栏 + 底栏，`Cmd+Option+R` 呼出 |
| **状态模型** | `Needs You` / `Working` / `Done` / `Idle`（30 分钟无完成回报自动归 Idle）；点击卡片跳终端，无持久化「人工验收签收」中间态 | `进行中` → `待我审查`（持久化，点开看、重启 Orca 均不消失）→ `已完成`（需手动点「确认完成」，默认隐藏） |
| **多 Agent / Bot 噪声过滤** | `stablyai/orca#58480`（2026-12-06，Orca `1.4.291` 实测）证实：Bot 派出的子 worker 会与用户自己的会话混刷在同一看板，且无「隐藏 Bot worker」开关；`#46232` 报告 Bot 的 Needs You 条目不会进 Needs You 列 | 解析 `parentPaneKey`、`worker-list`、`run-list`、`inbox` 信封与 `agent launch` 委托链：Bot/主控派出的子任务完成后归上游审，主控在子任务跑完前锁定在「进行中（等 N 个子任务）」 |
| **交互入口** | 独立页/弹窗看板 + 实时终端预览，偏终端会话（PTY） | 右侧栏内嵌，支持「看全文」（Markdown 展开，上限 4,000 字）、「回复」（仅 `chat` 会话）、「去查看」直跳 |

---

## 一手源码审计与本机实测（Orca 1.4.295）

### 1. 本机实跑门禁结果（只读浅克隆，未安装进 live 环境）

- **克隆路径与版本**：`~/Workspace/playground/orca-review-board`，commit `8b6d07c`（`2026-12-06T06:52:26Z` 创建，全仓 1 个 commit）。
- **本机环境**：`/usr/local/bin/orca` `1.4.295`（满足 `engines.orca >= 1.4.248`），`runtimeState: ready`；当前仅启用 2 个官方主题插件，本机有 **19 个活跃 chat 会话全部处于 `done` 状态**。
- **三道官方插件门禁实测**：
  1. `orca plugin validate . --json` → **`ok: true`, `valid: true`, `errors: []`**，`needsApproval: true`，`execution: "trusted-worker"`。
  2. `orca plugin inspect . --json` → `fileCount: 16`，`totalBytes: 223289`，`contentHash: 2feb393dba7e0b0d49f907635e035b1ba48ce8439813a78c40123ace57ab788c`。
  3. `orca plugin test . --json` → **`34/34` 全部通过（`fail: 0`，耗时 `199.69ms`）**，覆盖 `src/panel.test.tsx`、`src/state.test.ts`（1,587 行单测）、`src/worker.test.ts`。
  4. `orca plugin check . --json` → **`ok: true`, `valid: true`**，`empty` / `review_queue` / `with_completed_enabled` 三个 UI 渲染场景均为 **`issues: [], warnings: []`**。
- **5 条核心轮询命令本机实测**：`orca agent list --json`、`orca worktree ps --limit 200 --json`、`orca orchestration inbox --limit 100 --full --json`、`orca orchestration worker-list --limit 100 --full --json`、`orca orchestration run-list --full --json` 在本机 Orca `1.4.295` 上全部返回 `ok=True`。

### 2. 源码四层结构拆解

| 文件 | 行数 / 体积 | 职责与核心机制 |
|---|---|---|
| `src/state.ts` | 853 行 / 31.4 KB | 纯函数三态状态机：首次运行默认把历史 `done` 种子化进「已完成」避免刷屏；`QUICK_REPLY_GRACE_MS = 20s` 防止快捷回复后在 Orca 状态翻转前误弹回待审；`CHILD_HANDOFF_GRACE_MS = 45s` 防子任务刚交接的抖动；`isAgentReviewedTurn` 严格保底人类在常驻会话里的直接提问，防止被中途插队的 Agent 消息吞掉；7 天未见记录自动清理。 |
| `src/orcaCli.ts` | 1,378 行 / 56.5 KB | 并发执行 5 条 `orca` CLI 采集全量会话与编排关系，做 3 轮 fixpoint 传播反推 `structworker_*` / `dispatch:*` / `run:*` / `bot:*` 归属；对近期非 Bot 会话额外按缓存最多做 4 次 `agent read` 探针识别 `agent launch` 委托；「去查看」按 `bot chats open` → `terminal switch` → `workspace.open` + `orca computer get-app-state / click` 逐级跳转。 |
| `src/worker.ts` | 426 行 / 15.2 KB | 监听 `agent.status.changed` 与 `workspace.changed`（400ms 防抖）+ 每 15 秒兜底轮询；用 `serial()` 串行化 `orca.storage` 读写；同步底栏徽章计数与可选系统通知；响应 6 个面板 RPC（`board.get` / `card.complete` / `card.reopen` / `card.open` / `card.reply` / `card.detail`）。 |
| `src/panel.tsx` | 601 行 / 18.7 KB | Orca 原生 `components` 面板（非 iframe HTML），默认只展示「待我审查」（`blocked`/`waiting` 标红置顶「需你拍板」）和「进行中」，支持按工作区筛选、展开 Markdown 全文与快捷回复。 |

### 3. 隐私审计与权限边界

- **外网调用审计**：全仓 `src/` 检索 `fetch(` / `http:` / `https:` / `net.` / `dns.` 结果为 **0 命中**，确实不外发任何对话或遥测数据。
- **权限描述的话术落差**：README 称「清单仅申请 6 项必要本地能力」，但 `orca-plugin.json` 第 12 行声明了 `"execution": "trusted-worker"`。按 `orca plugin inspect` 官方说明，这意味着插件以当前操作系统用户权限运行独立 Node.js 进程，可直接 `execFile` 调用本地 `orca` CLI（包括 `orca agent read/send` 和 `orca computer click`）。因此它能读对话正文、发回复、模拟点击 Orca 窗口标签页，实际权限远超清单里列出的 6 项宿主 API；安装前必须按可信本地代码来审，而不是只看那 6 项列表。

---

## 水分、已知缺陷与真实边界

1. **「100 倍提效」无实测依据**：典型 X 社媒抓眼球文案；该仓库是 2026-12-06 发布的 `v0.1.0` 首发单提交版本（62 Stars），并非经过长期生产打磨的成熟项目。
2. **已实锤的后台崩溃 Bug（PR #1 未合入）**：社区贡献者 `pstanton237` 于 `2026-12-07` 提交了 PR #1（`https://github.com/ahang008/orca-review-board/pull/1`，截至 2026-12-08 仍为 `open`）。核对 `src/worker.ts` 源码属实：
   - 第 230 行：`void serial(() => refreshInternal(true)).finally(...)`
   - 第 397 行：`void serial(async () => publish(await loadStore()))`
   - 第 403 行：`void serial(async () => publish(await loadStore()))`
   三处均缺少 `.catch()`，一旦 `orca.storage.get/set` 或 `orca.panels.post` 偶发 reject，就会产生未处理异常，Orca 直接杀掉 worker；累计 4 次后插件被标为 `errored`，右侧栏标签与底栏徽章直接消失，只能手动 `orca plugin restart`。
3. **仅原生 `chat` 会话支持侧栏直接回复**：`src/orcaCli.ts` 第 1341 行明示 `if (session.kind !== 'chat') return { ok: false, message: '终端类智能体请点击「去查看」后在终端中回复' }`。如果你在 Orca 里主要开 PTY 终端跑 Claude Code / Codex，侧栏只能当提醒清单与跳转入口，无法原地回复。
4. **「去查看」依赖无障碍 GUI 点击，存在抢焦与匹配脆弱性**：因为 Orca 插件宿主 API 尚未提供「聚焦指定 chat tab」的原生接口，插件在切工作区后退而调用 `orca computer get-app-state --app com.stablyai.orca` 扫无障碍树按标题前缀（24 / 12 / 8 字符）找 `sortable` / `outline row` 再 `orca computer click`。遇到超长标题截断（`…`）时会追加 `--restore-window` 重试，偶尔会抢窗口焦点。
5. **15 秒并发 5 条 CLI 轮询开销**：`POLL_INTERVAL_MS = 15_000` 每次并发起 5 个 `orca` CLI 子进程（加最多 4 个 `agent read` 探针），加上 `agent.status.changed` 事件触发的 400ms 防抖刷新，多 Agent 密集吐字时会产生频繁子进程开销。
6. **硬编码作者个人中文指挥单格式**：`src/orcaCli.ts` 第 410 行写死了 `/任务式指挥单/` 与 `发起方` 正则。若用 Orca 官方 `orca orchestration` 编排则无影响；但若团队有自定义非官方派活 prompt 且未写 `orchestration send --to`，归属归并会退化。
7. **全文展开上限 4,000 字**：`readLatestReply` 为规避 Orca 16 KiB 单文本渲染限制在 4,000 字截断，长方案仍需点「去查看」进原对话看完整版。

---

## 关键信息与资源

| 类型 | 名称 | 链接 | 说明 |
|---|---|---|---|
| X 主帖 | 叫我阿杭 `@Astronaut_1216` 发布帖 | https://x.com/Astronaut_1216/status/2129544266590695804 | 2026-12-06，33K 浏览 / 377 赞 / 601 收藏 |
| 开源插件 | `ahang008/orca-review-board` | https://github.com/ahang008/orca-review-board | MIT，`v0.1.0`，commit `8b6d07c`，62 Stars，34 项单测全过 |
| 关键 PR | PR #1 修复后台刷新崩溃 | https://github.com/ahang008/orca-review-board/pull/1 | 2026-12-07 开启（open），修复 worker 未捕获 rejection 导致 4 错下线 |
| 官方文档 | Orca Agents & Sessions 文档 | https://orca.dev/docs/model/agents-sessions | 证实官方 Agent Dashboard 实验功能已不再对新用户开放 |
| 官方 Issue | `stablyai/orca#58480` | https://github.com/stablyai/orca/issues/58480 | 2026-12-06，证实官方看板缺少隐藏 Bot worker 能力 |
| 背景教程 | 雪踏乌云 Orca 万字教程 | https://x.com/Pluvio9yte/status/2128488283781116005 | 2026-12-03，455K 浏览 / 4,150 收藏，主帖引用源 |
| 同类旧档 | `herd-skill` vs `/swarm` 核查 | [x2doc-herd-skill-vs-antigravity-swarm-2026-11-26.md](./x2doc-herd-skill-vs-antigravity-swarm-2026-11-26.md) | 另一条多 Agent 编排路线对照 |

---

## 我的吸收判断（取舍表）

| 评估项 | 结论 | 依据与动作 |
|---|---|---|
| **是否替换现有工具栈** | **不换栈** | 继续保持 Hermes + Orca 主力流；该插件是 Orca 原生右侧栏补丁，零迁移成本，不与任何现有 skill 冲突。 |
| **是否在本机 Orca 启用** | **推荐试用（带 PR #1 补丁）** | 本机 Orca `1.4.295` 已有 19 个活跃 chat 会话全停在 `done`，且未装任何审查看板。等 PR #1 合并后再 `orca plugin install ahang008/orca-review-board`，或在 `~/Workspace/playground/orca-review-board` 本地补上 `.catch()` 后用 `orca plugin dev load` 先跑两天验证资源占用与跳转稳定性。 |
| **最值得直接借的 3 个工程机制** | **值得沉淀** | ① **三态分离 + 人工显式签收**（把「已读」与「已验收」彻底解耦，点开看不错消）；② **谁派的活归谁审的拓扑归并**（多跳子任务未全收口前主控锁定在「进行中」，消灭人类收件箱里的中间态噪声，可直接借鉴到我们自己的 Hermes / Kanban 通知路由）；③ **`orca plugin` 四件套质检流**（`validate` + `test` + `check` + `defineCheck` 渲染快照，未来我们若自写 Orca 插件——比如把 Obsidian/灵知任务板塞进 Orca——可直接复用这套脚手架）。 |
| **是否需要新建/改写 Skill** | **暂不改 skill** | 现有 `orca-cli` 与 `orchestration` 已覆盖 Orca 操作；只有确定高频自研 Orca 插件时再沉淀模板。 |
| **对个人 IP（AI × Product × FDE）的价值** | **高（精准命中「验收台」主轴）** | 多 Agent 时代最真实的瓶颈不是「AI 写得不够快」，而是「人同时开 10 个 Agent 后的验收失控（Agent ADHD）」。它完美对应我们的思想签名：**不用学写代码，学会像产品经理一样指挥 AI——第三步「验收结果」必须是一个独立的持久化验收台，而不是聊天窗里的一个绿勾。** |

---

## 可执行下一步

- [ ] 如决定立即在本机试用：先确认合并 PR #1（或在 `~/Workspace/playground/orca-review-board` 的 `src/worker.ts` 第 230/397/403 行补上 `.catch()`），再由你确认授权执行 `orca plugin install ahang008/orca-review-board` 或 `orca plugin dev load ~/Workspace/playground/orca-review-board`（`trusted-worker` 插件未经你点头不自动安装）。
- [ ] 如进入自媒体排产：见 `raw-sparks.md` 归档与聊天中的 30 秒编导判断单，回复代号 `[A]/[B]/[C]/[D]` 即可开工。

---

*来自翡冷翠*
