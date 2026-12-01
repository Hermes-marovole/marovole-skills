# Google AI Agent 开发教程（64分钟合集 + GEMINI.md 20章合成手册）- X2Doc 整理

> 来源：https://x.com/laopai1990/status/2127407973098266888
> 作者：@laopai1990（Patrick 老派）
> 原帖时间：2026-11-30 ｜ 整理时间：2026-12-01
> 来自翡冷翠

---

## TL;DR

- 原帖是一段 **63 分 45 秒**的合集视频（1080p，已存档），把 Google 官方 ADK（Agent Development Kit）系列教程的 **7 集**拼在一起，主讲人 Annie，加了中英双语字幕。内容是搭建 Agent 系统（Agent Harness）的工程方法论：设计模式、评估体系、图工程、循环失败模式、记忆架构、单 Agent/团队/工作流三种构建方式。
- 原帖给的章节表**不准确**：视频实际是 7 集拼接，不是 5 章连续内容。实测分界（基于逐字稿时间戳）在下方"实测章节表"。
- 附带链接是一份 Google Doc：**《Building Reliable AI Agents with Gemini Neon 4》**（下称 GEMINI.md），20 章、约 2.4 万字节，是把 Google **8 个官方视频**的逐字稿按主题重合成的工程手册——不是 Google 官方出品，是第三方整理（文末自己写明"synthesized from cleaned captions … of eight videos"）。全文已存档本地。
- "Gemini 4 Neon" 是占位名，文档自己都写明"replace it with the actual model identifier"——这套方法论与模型、框架无关。
- 对我们（Hermes/灵知/个人 Agent 栈）最有复用价值的不是 ADK 代码细节，而是四层架构（Learn/Guard/Review/Score）、评估的 outcome+trajectory 双层口径、记忆分层（结构化事实进 SQL、语义进向量库、原始媒体不进记忆）、以及 17 条反模式清单——几乎全部能对照我们现有 skill 体系。

## 原始素材存档位置

| 素材 | 位置 |
|---|---|
| 视频 1080p 原片（783 MB, 63:45） | `~/HermesWork/google-agent-tutorial/v1080.mp4` |
| 逐字稿（带时间戳，mlx-whisper large-v3-turbo，英文） | `~/HermesWork/google-agent-tutorial/transcript-timestamped.txt` |
| 逐字稿 JSON（含每段起止时间） | `~/HermesWork/google-agent-tutorial/a.json` |
| GEMINI.md 全文（Markdown 原格式导出） | `~/HermesWork/google-agent-tutorial/GEMINI-full.md` |
| 原帖元数据 | `~/HermesWork/google-agent-tutorial/tw.json` |

转写为机器转写未经人工校对，个别术语有误（"curious"=queries，"REC"=RAG，"reg"=RAG，"80k"=ADK，"classical"=Cloud SQL，"ADK2" 原文如此），引用前对照上下文校读。

## 实测章节表（基于逐字稿时间戳）

| 起 | 止 | 内容 | 对应 GEMINI.md 章节 |
|---|---|---|---|
| 00:00 | 07:54 | **Ep1：AI Agent 设计模式**——单 Agent / 顺序 / 并行三种模式，旅行规划例，ADK Web 演示 | §2 架构选型 |
| 07:54 | 21:19 | **Ep2：Agent 评估体系**——comparator vs checker、code vs LLM-as-judge、自定义 metric、adk eval/PyTest/CI | §10 评估策略、§11 CI/CD |
| 21:19 | 31:32 | **Ep3：为什么 AI 总在谈图**——workflow 图 vs 数据图、GraphRAG、BigQuery Graph、退款案例 | §5 图工程 |
| 31:32 | 37:38 | **Ep4：图工程实操**——fanout/join/router 三概念、马拉松配速案例、"可预测工作进函数，推理进模型" | §5 图工程 |
| 37:38 | 42:32 | **Ep5：循环工程四种死法**——失控循环/自我打分/不可验证目标/复杂度过载 | §6 循环工程 |
| 42:32 | 54:20 | **Ep6：多模态 Agent 记忆架构**——事实进 SQL、理解进向量库、原始音视频不进记忆、异步提取 | §9 记忆 |
| 54:20 | 63:45 | **Ep7：三种构建方式**——单 Agent / Agent 团队 / 图工作流，客服退款案例贯穿 | §2、§3、§7 |

原帖章节表把 Ep3/Ep4 合并成"21:10 图工程"、把 Ep5 写成"从零构建 Agent 循环"、把 Ep6 写成"记忆系统四个层级"——实际 Ep5 讲的是循环**失败模式**不是构建教程，Ep6 讲的是**两层**（事实/理解）加一层**排除**（原始感知）不是"四个层级"。注意分辨。

## Ep1–Ep7 核心内容

### Ep1：设计模式（00:00–07:54）
- **单 Agent**：一个综合 prompt + 工具集，靠模型推理决定步骤顺序。简单灵活，但任务一复杂（"找旧金山深夜寿司+最快路线"）多步逻辑就不可靠——AI 非确定性，无法保证每次按剧本走。
- **顺序 Agent**：流水线，前一个 sub-agent 的输出是下一个的输入。通过 **shared session state**（共享草稿本）通信，后一个 agent 用花括号引用前一个的结果——这就是一种短期记忆。高可控、高可预测，但不灵活。
- **并行 Agent**：博物馆/音乐会/餐厅三个 finder 并发跑，再加一个聚合 agent 合成最终方案。显著降延迟，代价是成本和合成复杂度。

### Ep2：评估体系（07:54–21:19）
- 先问"什么算成功"：给一群人订晚餐，高评分餐厅未必满足素食/过敏/预算/时间约束。**两个评估问题：结果对不对（outcome）+ 步骤对不对（trajectory）**。
- **Comparator**（对照参考答案）vs **Checker**（直接检查需求是否满足）：参考答案无法穷举所有可接受方案，checker 对"任何满足约束的方案"都能放行。
- **code vs LLM judge** 是另一个正交维度：是非型事实用确定性代码，需要解释判读的（如"解释是否清晰"）用 LLM+rubric。
- 自定义 metric 实操：Python checker 逐人检查饮食/过敏/预算/距离/辣度/时间，`everyone_eats` 分数 = 满足人数/总人数；**先用已知答案测试 checker 本身**（3/6 人满足应得 0.5 且 fail、残缺答案必须 fail），再拿它评 agent。
- 接入链路：`adk eval` CLI → ADK Web 注册 metric → PyTest → CI/CD 必过门禁，不过不部署。一次运行不构成可靠性，关键 case 要重复测通过率。

### Ep3：为什么谈图（21:19–31:32）
- 两张图：**workflow 图**组织工作（步骤间关系），**数据图**组织信息（记录间关系），查询把两者连起来。
- "告诉 agent 等待人工审批"不保证它会等——等待必须在**应用层**实现，不能靠 prompt。
- RAG 的局限：向量相似命中的段落不一定包含任务所需的全部事实；GraphRAG 沿连接扩取上下文——订单→支付（无未结争议）→客户→退款历史（12 个月 1 次），**关系本身给出了检索另一条记录的理由**。
- 演示用 BigQuery Graph + GQL；代价是关系需要定义维护，沿连接扩取会增加时间/成本/噪音。

### Ep4：图工程实操（31:32–37:38）
- 反例开刀：一个巨型 prompt 让 agent"查天气、分析赛道、评估体能、出配速策略"——输出自信、具体、全是编的，因为根本没有天气 API。**当每一步都在一次模型调用里，什么也 fetch 不了、什么也测不了、什么也信不过。解法不是更好的 prompt，是结构。**
- 工程演进线：prompt engineering（对模型说什么）→ context engineering（模型周围放什么）→ loop engineering（计划-行动-检查循环）→ **graph engineering（多件工作的布线）**。
- 三概念：**fanout**（互不依赖的输入并行取）、**join**（等最慢分支、按键名打包成 dict，不需要写聚合 agent）、**router**（封闭集合+数据里有信号→确定性 if；开放自由文本→LLM 路由）。
- 金句："**Predictable work goes in functions, and reasoning goes in the model**"——马拉松案例全程只有 1 次 LLM 调用（策略节点），其余全是确定性逻辑，零 token。
- 形状依赖输入时（如 deep research）用 ADK 的 dynamic workflow，运行时决定图形状。

### Ep5：循环工程四种死法（37:38–42:32）
1. **失控循环**：没有退出条件，烧的是 token 不是内存——设最大迭代/时限/token/成本上限。
2. **自我打分**（unverified autonomy）：让 agent 评自己的作业等于让小孩改自己的卷子——上下文污染+确认偏误。用独立 evaluator（A 评 B）或 LLM-as-judge。
3. **不可验证目标**："写得更好"无法判定完成——目标必须 non-debatable（少于 10 词、零编译错误）。
4. **复杂度过载**：单循环做不出 50 页带图表 PDF——大任务进图，循环只做图里小节点的内部机制。

### Ep6：记忆架构（42:32–54:20）
- 三类记忆分开存：**事实**（确切、有 ID 有日期、可增删改）进 SQL；**理解**（模式、偏好、"你压力大时爱穿深色"）进向量库/memory bank；**原始感知**（摄像头帧、音频波形）**不进记忆**——存的是从中提取的意义，原始媒体的去留是另一个独立的存储决策（回放/审计/训练）。
- 反模式：把一切都倒进向量库。相似性检索适合模糊问题，对"我周四有什么安排"这种必须精确的问题是危险的。
- 写入时机：事实**立即同步写**（用户说"加进愿望清单"就要立刻落库）；理解**异步提取**——不能从一句"今天可能喜欢黄色"就改写长期画像，要等强信号（用户解释原因/跨会话重复），且提取比数据库写重得多，**必须离开实时语音的热路径**。
- 会话生命周期：开始时装载两类记忆，过程中同步写事实+排队异步提取，结束后提取-去重-合并-过期。

### Ep7：三种构建方式（54:20–63:45）
- 客服退款案例贯穿：单 Agent（一个模型+工具集+循环，灵活适应）→ Agent 团队（coordinator 派 shipping/billing specialist，各自有独立指令/工具/上下文；**handoff 丢细节会导致错误决策**）→ 图工作流（可执行流程图：代码装数据→agent 团队调查→确定性检查（重复请求/退款金额由代码算不由模型算）→分支：通过则执行/例外走人工/缺信息问客户并循环回调查→确认后模型只负责写回复）。
- 关键对比：检查函数如果做成 agent 的工具，就要经过模型选择才执行——费 token 且不可靠；做成图的节点则**保证顺序和结构**。

## GEMINI.md 手册要点（第三方合成，20章）

全文在 `~/HermesWork/google-agent-tutorial/GEMINI-full.md`，这里只列增量信息（视频中没有的）：

- **第 1 章核心公式**：`Agent system = Model + Tools + State + Control flow + Guardrails + Evals`；分派规则：确定性工作→函数，模糊推理→模型，强制顺序→workflow，迭代改进→有界循环，不可逆操作→验证+确认+审计。
- **第 3 章四层架构**：Learn（只给相关上下文，别把整本手册塞 system prompt）/ Guard（schema 校验、密钥扫描、token/成本预算、工具白名单、服务端鉴权）/ Review（独立上下文评审、生成与批判分离）/ Score（评整个 harness 不只评最终答案：工具选择、参数、顺序、handoff 质量、成本延迟、跨次一致性、回归）。
- **第 4 章工具设计**：窄接口优于宽接口（`create_refund` 要求 `eligibility_token` + `idempotency_key`，而不是 `manage_order(order_id, action, options)`）；模型不该自己算退款金额、不该自己验证权限、不该自称操作成功。
- **第 7 章 handoff 必须结构化**：`facts`/`evidence`/`uncertainties`/`requested_next_action` 字段，不用自由文本摘要。
- **第 11 章防 agent 作弊门禁**：新测试必须先对旧实现失败；测试变更需单独审批；拦截 skip 标签/弱化断言/关 linter；门禁配置放在 agent 写权限之外。
- **第 14/15 章两份现成 prompt 模板**：agent 系统 prompt（输出契约：status/facts_used/next_action/uncertainties/success_evidence 的 JSON）+ 独立评审 prompt（verdict/blocking_issues/non_blocking_issues，"do not silently repair the result"）。
- **第 16 章六阶段路线图**：基线（单 agent+只读工具+20-30 eval case）→ 安全动作 → workflow → 专业化拆分 → 记忆 → 生产加固。
- **第 17 章 17 条反模式**、第 18 章生产 checklist、第 19 章十行操作口诀，适合直接打印贴墙。
- **第 20 章列了 8 个源视频**（均为 YouTube）：Graph Engineering with ADK、Why everyone is talking about graphs、4 ways loop engineering fails、Building a custom evaluation、3 ways to design your agentic system、AI Agent Memory Architecture、How Google engineers build AI agents in production、AI agent design patterns。

## 关键信息与资源

| 类型 | 名称 | 链接/位置 | 价值 |
|---|---|---|---|
| 视频原片 | 7集合集 1080p | `~/HermesWork/google-agent-tutorial/v1080.mp4` | 一手素材，带中英字幕 |
| 手册 | GEMINI.md 20章 | `~/HermesWork/google-agent-tutorial/GEMINI-full.md`（源：https://docs.google.com/document/d/1hf0lKt1NqZoJ8pdXcOgArjJULEgaFw5a/edit） | 可直接喂给 agent 做架构评审参照 |
| 逐字稿 | 时间戳版 | `~/HermesWork/google-agent-tutorial/transcript-timestamped.txt` | 检索引用 |
| 框架 | Google ADK | 视频中全程演示（adk web / adk eval / PyTest 集成） | 评估管线的参考实现 |
| 源视频 | 8 个 YouTube 链接 | 见 GEMINI.md 第 20 章 | 需要原始英文版时可溯 |

## 我的吸收判断

- **可信度分层**：Ep1–Ep7 是 Google 官方 ADK 团队出品（Annie 主讲），内容是框架使用教学，口径中立、无明显夸大，"trade-off"每次都讲两面，可信度高。GEMINI.md 是第三方二次合成，架构建议合理但**不是 Google 官方立场**；原帖"谷歌出了一个教程""已经有人整理成 20 章"的表述把这两层混在一起了。
- **可复用能力**：这套方法论与我们的 Hermes skill 体系几乎逐条同构——progressive disclosure（§8）就是我们的 skill 三阶段加载；"独立评审上下文"对应我们的事实核查 subagent 红线；"门禁配置放在 agent 写权限之外"对应凭证/live config 不动红线。可直接对照补强的是：**eval 的 outcome+trajectory 双层口径**（我们目前多评 outcome）和 **release gate 的量化标准**（critical 100%/overall ≥95%/side_effect_errors=0/p95 延迟/成本上限），灵知 Admin/verifier 管线可借用。
- **不值得抄的部分**：ADK/BigQuery Graph/Memory Bank 是 Google 云栈绑定，我们不换栈；Ep1-3 的代码演示依赖 adk web UI，不迁。
- **对自媒体的价值**：选题潜力中等——"Google 官方 Agent 工程方法论"适合一条 60-85s 硬数字题（63 分钟官方教程 + 20 章手册 + 17 条反模式），但偏 dev 向，与主 IP「像产品经理一样指挥 AI」的非技术受众有距离；更有价值的是把 GEMINI.md 作为自家 agent 架构的评审参照直接用起来。
- **待验证/风险**：转写为机器转写；"Gemini 4 Neon" 为占位名，真实模型名未出现；GEMINI.md 作者身份不明（Google Doc 无署名），引用时不能称"Google 官方手册"。

## 可执行下一步

- [ ] 把 GEMINI.md 的 §18 生产 checklist 对照灵知 Agent Harness 跑一次差距评估（重点：eval 双层口径、side_effect_errors=0 门禁）
- [ ] 如需引用原文数字，回查 `transcript-timestamped.txt` 对应时间戳校读转写错误

---

*来自翡冷翠*
