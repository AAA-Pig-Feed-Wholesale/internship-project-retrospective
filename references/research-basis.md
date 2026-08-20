# 方法来源与取舍

本文件用于方法审计或后续更新，不要求每次复盘都加载。链接访问日期：2026-08-21。

## 起点素材

用户提供的帖子截图提出两层结构：先把 Agent/模型类项目拆成调研选型、数据、SFT、RL 等阶段，再对每阶段询问动机、输入输出、方案权衡、问题与解决、量化结果、重做优化。本 Skill 保留这一因果框架，但不把示例阶段强制套到所有项目，并补入证据台账、个人/团队边界、基线口径、失败归因、保密、面试伸缩与面后更新。

## 面试经验与叙事

- [Amazon 官方面试指南：STAR 与具体性](https://www.aboutamazon.com/news/workplace/amazon-interview-guide)：用于把事实组织成可听懂的行为故事；Skill 明确限制 STAR 只是表达层。
- [牛客：项目 0→1 周期、功能与数据需要互相对齐](https://www.nowcoder.com/discuss/624823)：支持按时间阶段保留功能、指标与发展脉络。
- [牛客：算法岗项目深挖](https://www.nowcoder.com/discuss/353157272232730624)：面试会追问数据规模、特征、指标、模型和选型依据。
- [牛客：Agent 项目复盘](https://www.nowcoder.com/feed/main/detail/8cff549df15e439ea89aa73f3e02a9a4)：支持“从问题到架构”的叙事，不以 RAG/Tool Calling/多 Agent 报菜名；失败和改动比名词更显真实。
- [牛客：Agent 开发面经汇总](https://www.nowcoder.com/discuss/877151327091027968)：补入工具失败/重试、资金安全、Prompt 幻觉、RAG 热更新、训练样本来源等追问。

论坛帖子只用于观察常见追问，不作为普遍事实或技术权威；其中说法必须结合用户自身证据。

## Skill 编写与验证

- [Anthropic：Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)：用于参考渐进披露、示例隔离、单层引用、长 reference 目录和 evaluation-driven development。它是跨平台方法参考，不替代 Codex 当前的本地 `skill-creator` 规范。
- [Anthropic：Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)：支持把程序性知识、脚本和资源做成按需加载的可组合能力。

本 Skill 保留十一个固定回归场景。结构验证只证明 frontmatter、命名和脚手架状态；行为质量必须用真实请求与禁止行为回归。

## 工程复盘

- [Google SRE：Postmortem Culture](https://sre.google/workbook/postmortem-culture/)：支持无责归因、关注系统性原因、可验证行动项、预防与缓解并重。
- [Atlassian：事件时间线](https://www.atlassian.com/incident-management/postmortem/timelines)：支持先还原时间线再判断因果。
- [Atlassian：Postmortem 模板](https://www.atlassian.com/incident-management/postmortem/templates)：支持摘要、时间线、根因、影响、经验和有 owner/期限的纠正行动。

Skill 把事故复盘原则迁移到项目失败分析，但不把所有项目问题都当作生产事故。

## ML / LLM 生命周期与评测

- [Google：Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml/)：支持可信 pipeline、先基线后复杂化、训练/服务一致性和可行动监控。
- [Google：ML Pipelines](https://developers.google.com/machine-learning/managing-ml-projects/pipelines)：支持数据、训练验证、部署和持续更新的全生命周期视图。
- [Anthropic：Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)：支持先定义具体、可测、相关的多维成功标准；按任务分布与边界案例建 eval；代码/人工/LLM 评分各有边界。
- [Anthropic：Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)：支持 evaluation-driven development，以及 Agent 最终结果和轨迹都需评估。
- [MLflow：LLM and Agent Evaluation](https://mlflow.org/docs/latest/genai/eval-monitor)：支持版本化评测集、trace、系统评测、人工反馈与生产监控闭环。
- [MLflow：Production Tracing and Monitoring](https://mlflow.org/docs/latest/genai/tracing/prod-tracing/)：支持生产用户暴露长尾问题、异步 trace、采样、在线质量评估与成本控制。
- [Hugging Face TRL](https://huggingface.co/docs/trl/en/quickstart)：确认 SFT、DPO、GRPO 是不同后训练路线；Skill 仅在真实发生时启用相应追问。

## 核心取舍

1. 事实层与表达层分离，防止为讲故事倒推事实。
2. 阶段数量可变，以真实因果变化而非模板完整度为准。
3. 同时覆盖业务价值、算法质量、系统指标、成本与安全，避免单指标叙事。
4. 先用简单基线；复杂架构必须由约束或失败证据解释。
5. 量化结果必须带 baseline、数据/流量、时间窗和副作用。
6. 面试模拟逐题进行，并把新发现回写成证据缺口或表达改进，形成长期闭环。
7. 业务深挖不等于虚构商业指标；没有上线或用户时，只输出有边界的代理证据和价值假设。
8. 简历正文与证据审计分层：正文可复制，证据 ID 和风险说明留在内部映射。
9. 示例只传递格式与颗粒度，使用文件头隔离，不在正文逐数标注以免污染格式学习。
10. 默认模拟反馈保持轻量；完整七维评分按需启用，避免长会话负担和伪精确。
11. 暂不加入 Git 贡献占比脚本；commit、author 或改动行数不能可靠代表个人贡献。若未来有重复需求，只采集候选时间线和工件证据。
12. 交付物拆为可选模块与预设套餐，依赖自动在后台补齐；用户选择输出而非执行步骤，事实核验等真实性内核不可关闭。深度是模块内限定词而非全局轴，避免路由矩阵过大；M14 面后回写不入套餐，由自然语言触发。
13. 行为验证发现两类执行断层：审计层与正文层脱节（待核验数字、归属动词不执行回简历正文）、叙事补全（M2 以确定语气填充台账外技术方案）。修复方式是把既有规则提升到 resume-bullets 输出契约区、在 M2 生成要点加台账约束，而非新增语义；复测确认两类失败由系统性降为偶发。
14. P4/P5 默认移除 M11：模拟面试是阻塞式交互流程，只在用户确认或明确点名时启动，P6 保留第 ④ 批确认后进入。示例文件补齐 C05–C09，使七镜头、故事卡与审计映射的每个动作可追溯到主张——示例写于台账约束之前而未随之更新，曾与规则矛盾并被人工评审发现（回归场景不覆盖示例自洽性，此为已知检查盲区）。
