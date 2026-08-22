# Internship & Project Retrospective 🎯

> **实习与项目复盘 Skill** —— 把"我好像做了点什么"的模糊记忆，变成能扛住面试官三层追问的求职材料 💪

[![Platform](https://img.shields.io/badge/platform-Claude_Code%20%7C%20Codex-6C5CE7)](https://claude.com/claude-code)
[![Language](https://img.shields.io/badge/language-%E4%B8%AD%E6%96%87-2ECC71)](#)
[![Evals](https://img.shields.io/badge/regression_scenarios-16-00B8D9)](references/evaluation-cases.md)

## 📋 这是什么

很多实习经历不是"没价值"，而是停在零散记忆里：讲不清自己到底负责了什么、指标没有口径、被追问两层就接不住……😵

这个 Skill 用一条结构化的复盘流水线，把真实经历整理成可信的因果链：

```
材料检查 → 方向确认 → 事实底稿 → 价值提炼 → 简历/面试材料 → 模拟面试 → 面后回写
```

实习、科研、竞赛、个人课程项目都能用 ✅

## 🧭 设计原则

| 原则 | 说明 |
|---|---|
| 🎚️ 包装强度可选 | 项目真实存在是底线；默认中等包装，用户明确要求时才启用激进包装 |
| 🔒 事实可追溯 | 不凭空创建不存在的项目或经历；增强说法保留证据映射，确认不了的标 `待核验/风险措辞` |
| 🗂️ 事实与表达分离 | 先建主张台账（已核验 / 用户陈述 / 合理推断 / 待核验 / 冲突），再谈怎么"说得好" |
| 👥 贡献边界清晰 | 严格区分"我负责 / 我参与 / 团队完成"，团队功劳绝不改写成个人战绩 |
| 📏 指标必须带口径 | 每个数字都要说清基线、样本、时间窗；离线 ≠ 灰度 ≠ 上线，不混着写 |
| ⚙️ 核验后台执行 | 你选择交付物和包装强度，事实核验、口径检查和贡献边界始终后台执行 |

## ✨ 核心能力

- 📥 **材料接收与方向确认（M0）**——逐文件登记读取状态（完整 / 部分 / 失败 / 模糊），先给你看一页"我对项目的当前理解"，确认方向再开工
- 📒 **事实底稿与主张台账（M1）**——每条关键主张都有五级证据状态、证据定位和可公开边界
- 🔍 **阶段复盘（M2–M4）**——按真实因果变化切阶段，逐阶段七镜头深挖，业务价值链和架构边界一次理清
- 🩺 **已有简历审计（M7-B）**——旧简历先逐条"体检"：保留 / 修改 / 降级 / 删除，给替换版本和追问风险，绝不直接覆盖
- 💎 **价值提炼与能力补强（M15/M16）**——整理数据、跑测试、写脚本这些"dirty work"也能提炼成站得住的能力信号；经历不够就生成补强计划，做完、有产物，才回写成新事实
- 📄 **可审计的简历条目（M7）**——可复制正文 + 独立审计映射双区块，每个动词和数字都能追溯到具体主张
- 🎤 **面试材料（M8–M10）**——技术面 / 主管面 / HR 面 / 交叉面角色化故事卡、五类追问树、国内实习敏感题安全答法
- 🔁 **训练闭环（M11/M14）**——逐题模拟（一次一问、轻量反馈）+ 面后回写，越用越顺

## 📦 安装

### Claude Code

```bash
git clone https://github.com/AAA-Pig-Feed-Wholesale/internship-project-retrospective.git
cp -r internship-project-retrospective ~/.claude/skills/
```

### Codex

把本仓库丢进 Codex 的 skills 目录即可（`agents/openai.yaml` 是平台接口元数据）。

## 🚀 使用方式

**不用记任何命令，直接说人话**，它会自动路由 👇

| 你说 | 它做 |
|---|---|
| 🗨️ "帮我复盘我的实习" | P3 完整复盘，分两批交付 |
| 🗨️ "把这段经历写成两条简历 bullet" | P2 简历生成（含审计映射） |
| 🗨️ "这是我现有的简历，帮我改" | M7-B 先逐条审计，再给替换版本 |
| 🗨️ "我做的都是整理数据、跑测试、写脚本" | M15 价值提炼，必要时上 M16 补强计划 |
| 🗨️ "帮我准备技术面 / 主管面 / HR 面" | P4 / P5 角色化材料包 |
| 🗨️ "完整准备求职，全都做" | P6 完整求职包，四批交付 |
| ⏰ "五分钟后面试，帮我检查这段介绍" | P1 急救：最高风险 + 回答骨架 + 最可能追问 |
| 🗨️ "陪我模拟面试" | M11 逐题训练，一次一问 |
| 🗨️ "面试完了，复盘这场" | M14 面后回写 |

第一次提交材料时，它会先输出**材料读取状态 + 当前项目理解 + 3–5 个确认问题**，方向确认后再生成正式材料（⏰ P1 急救除外）。生成简历、项目介绍或故事卡前，会让你选包装强度：**A 默认包装 / B 激进包装 / C 两版都要**。

## 📁 交付物落盘

选好的交付物会以 Markdown 文件写进工作区，聊天窗口只展示摘要和链接，事实底稿以文件为准 👇

```text
outputs/internship-project-retrospective/<project-slug>/
├── index.md                       # 项目索引、材料状态、选择和文件清单
├── 00-material-intake.md          # 材料检查与方向确认
├── 01-fact-base.md                # 事实底稿和主张台账
├── 02-retrospective.md            # 阶段复盘
├── 03-business-architecture.md    # 业务价值与架构边界
├── 04-technical-deep-dive.md      # 技术深挖与根因闭环
├── 05-resume-conservative.md      # 保守事实版（选择后生成）
├── 06-resume-enhanced.md          # 增强表达版（选择后生成）
├── 07-interview-pack.md           # 项目介绍、故事卡、行为题
├── 08-action-plan.md              # 补证据、补实验、补能力
├── 09-post-interview.md           # 面后回写
└── changelog.md                   # 版本和口径变更记录
```

没选的模块不会创建空文件；已有内容不静默覆盖，修改带版本号或日期后缀 🔒

## 🗂️ 仓库结构

```text
SKILL.md                            # 入口：约束、真实性内核、套餐路由
references/
  module-router.md                  # M0–M16 交付模块、7 个套餐、依赖补齐与分批规则
  material-intake.md                # 文件级材料检查与方向确认
  evidence-and-boundaries.md        # 主张台账、指标证据卡、会话事实锚点
  stage-maps.md                     # 各类项目的阶段映射
  business-and-behavior.md          # 业务证据链、行为面证据化
  llm-deep-dive.md                  # LLM / RAG / Agent / 训练项目深挖题库
  general-technical-deep-dive.md    # 软件 / 平台 / 数据 / 算法项目深挖题库
  resume-bullets.md                 # 简历条目生成契约与降级规则
  value-enhancement.md              # 价值提炼、保守/增强表达、能力补强
  interview-drill.md                # 角色路由、故事卡、追问树、敏感题
  example-deliverable.md            # 完整格式示例（虚构，带隔离声明）
  deliverable-schema.md             # 交付结构与落盘规则（条目级模块标注）
  evaluation-cases.md               # 固定回归场景与测试记录
  research-basis.md                 # 方法来源与取舍记录
agents/openai.yaml                  # Codex 平台元数据
```

## ✅ 质量保障

维护 **16 个固定回归场景**，覆盖材料读取失败、方向确认、拒绝夸大、已有简历审计、dirty work 提炼、表达版本选择、简历证据链、模块范围纪律与多轮口径漂移等行为要求 🧪

每个场景都定义了期望行为与禁止行为，在隔离上下文中以固定输入执行验证——包括"只做了评测脚本想写成主导 0 到 1"这种请求会被正面拒绝 🔥 测试记录见 [`references/evaluation-cases.md`](references/evaluation-cases.md)（`evals/` 运行配置为本地维护，不随仓库分发）。

## 📚 方法论来源

站在这些公开方法的肩膀上，做了取舍与整合（详见 [`references/research-basis.md`](references/research-basis.md)）：

- 🏢 Amazon 官方面试指南 —— STAR 只作为表达层，不当技术分析的替身
- 🚒 Google SRE《Postmortem Culture》 —— 无责归因 + 可验证行动项
- 🤖 Google《Rules of Machine Learning》 —— 先基线后复杂化
- 🧪 Anthropic 评测驱动开发 —— 先建回归场景，再改规则

## 🎯 适用范围

**✅ 适合**：基于真实项目的复盘、默认或激进简历包装、面试材料准备、逐题模拟训练、面后迭代。

**❌ 不适合**：凭空创建不存在的项目或经历、隐藏实质性事实冲突、替代代码仓库审计。真实项目的复杂度、价值、任务组合和岗位匹配度可以按选择进行包装，但证据不足的说法会标记风险 😉

