# 操作日志（Log）

> 只追加、不改写。每次 ingest / query 落页 / lint 整理 记一行，格式：
> `- YYYY-MM-DD | <op> | <来源或触发> | 改动页面（新建 + / 更新 ~ / 归档 x）`
> 作用：知道“什么时候因为什么改了哪些页”，lint 据此判断哪些 raw 还没被消化。细节看 `git log`。

- 2026-11-25 | init | 建仓 | + profile/context, + profile/goals, + profile/principles, + decisions/memory-system-architecture, + decisions/arr-rebuttal-strategy, + topics/skill-self-evolution-loop-architecture, + topics/academic-rebuttal-audit
- 2026-11-26 | ingest | ARR Rebuttal 补充实验定稿 | ~ topics/academic-rebuttal-audit, raw daily/2026-11-26
- 2026-11-26 | ingest | 源码核查 OpenCode/Codex/OpenClaw/Hermes | + topics/coding-agent-vs-general-agent-design-differences（替换同日早先版本）
- 2026-11-27 | ingest | skill loop 换 develop agent 对照实验 | + topics/skill-loop-develop-agent-benchmark, ~ 同页多次补坑（判官配错、缓存统计、Hermes 压缩失败）
- 2026-11-27 | ingest | skill 自进化框架网页层 | + decisions/skill-autodev-web-thin-shell, raw daily/2026-11-27
- 2026-11-27 | restructure | 讨论“记忆会不会越积越多” | 改用 LLM Wiki 模式：+ index.md（合并 learning/decisions/reviews 三个子索引）, + log.md, ~ AGENTS.md, ~ scripts/memory_status.py（升级为 lint）, + decisions/llm-wiki-memory-model
- 2026-11-27 | ingest | 本机跑 skill loop 整条链路（网页建任务，sensitivity-analysis v34） | ~ topics/skill-self-evolution-loop-architecture（第 3 节补模型侧三个上限、网关流式非标准事件、预检盲区）, raw daily/2026-11-27
- 2026-11-28 | ingest | skill loop 整条链路本机跑通（基线 73.66 → r001 83.34），develop 上游中断续会话机制 | ~ topics/skill-self-evolution-loop-architecture（第 3 节补"上游中断续会话"）, + raw daily/2026-11-28
- 2026-11-29 | ingest | skill-autodev 完整离线 + 端到端验收 | ~ topics/skill-self-evolution-loop-architecture（补模型可调度性与依赖入口预检）, + raw daily/2026-11-29
- 2026-11-29 | ingest | skill-autodev 网页前端逐项回归 | ~ topics/skill-self-evolution-loop-architecture（补真实浏览器回归与网关错误呈现）, ~ raw daily/2026-11-29
- 2026-11-30 | ingest | 干净检出验证部署依赖 | 更新 Skill 自进化闭环架构的运行器和模型网关迁移检查，补当日 raw 与索引
- 2026-11-30 | ingest | 代提交的 Git 署名排查 | 当日 raw 与 Coding Agent 运行契约页补充作者、提交者和推送账号的区别
- 2026-11-30 | ingest | develop agent 用量与效果归因 | 在已有实验页区分请求次数、历史长度、检查能力和实际执行，补当日 raw 与索引
- 2026-11-30 | ingest | 对齐开发动作与逐请求计量 | 在实验页补充同输入复查和错误反例的验证方法，更新 raw 与索引
- 2026-11-30 | ingest | 单项开关验证机制 | 在已有实验页补充同一错答的规则开关对照与按真实产物统计告警的方法，更新 raw 与索引
- 2026-11-30 | decide | 讨论自用且可面试展示的插件方向 | + decisions/2026-11-30-contextdock-plugin, raw daily/2026-11-30, ~ index.md
- 2026-11-30 | ingest | ContextDock v0.1 在指定项目目录完成最小闭环 | ~ decisions/2026-11-30-contextdock-plugin, raw daily/2026-11-30, ~ index.md
- 2026-12-01 | ingest | 对照缓存、工具请求和交付版式 | 更新已有实验页与索引，只记通用核验方法
- 2026-12-01 | ingest | 原生工具集与客户端重试的测量口径 | 补充既有实验页、当日 raw 与索引
- 2026-12-01 | ingest | 反序客户端对照与上游拒绝定位 | 更新既有实验页、索引与当日 raw；仅保留通用方法
- 2026-12-01 | decide | 评估多模态对话情绪识别论文是否投稿 ICME 2027 | + decisions/2026-12-01-icme-2027-submission, raw daily/2026-12-01, ~ index.md
- 2026-12-01 | review | 对照论文 PDF 与 rebuttal 制定 ICME 转投补充清单 | ~ decisions/2026-12-01-icme-2027-submission, raw daily/2026-12-01
- 2026-12-01 | review | 针对 RdNm 复审意见拟写 AC confidential comment | ~ raw daily/2026-12-01
- 2026-12-01 | ingest | skill-autodev 源码分析与安全边界审计 | ~ topics/skill-self-evolution-loop-architecture, raw daily/2026-12-01
- 2026-12-01 | ingest | 五个 Agent 行业一页纸补测与 OpenCode 接入归因 | ~ topics/skill-loop-develop-agent-benchmark, raw daily/2026-12-01
- 2026-12-02 | learn | 区分未来跟踪计划与已披露事实，纠正日期红线的归因 | ~ topics/skill-loop-develop-agent-benchmark, index.md, raw daily/2026-12-02
- 2026-12-02 | learn | 跨日重跑分开核验制作日、披露日与未来跟踪日 | ~ topics/skill-loop-develop-agent-benchmark, index.md, raw daily/2026-12-02
- 2026-12-02 | decide | 五个 Agent 实验后的统一 Agent 选择，取消场景拆分 | + decisions/2026-12-02-agent-selection, index.md, raw daily/2026-12-02
- 2026-12-02 | learn | 记录模型协议适配的工具回传、流式结束和用量验收办法 | ~ topics/skill-self-evolution-loop-architecture, raw daily/2026-12-02, index.md

- 2026-12-02：补充模型适配器与网关内部调用的职责、路由与证据边界；更新闭环架构、index，追加 daily raw。
