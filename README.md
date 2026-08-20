# internship-project-retrospective

一个用于深度复盘实习 / 科研 / 比赛 / 个人项目，并生成可核验求职材料的 Claude Code / Codex Skill。

## 它做什么

把零散的项目经历还原成一条可信因果链：`业务问题 → 个人任务 → 技术决策 → 证据结果 → 反思迭代`，按需输出：

- **事实底稿与主张台账**：每条主张标注 已核验 / 用户陈述 / 合理推断 / 待核验 / 冲突 五级状态
- **阶段复盘**：按真实因果变化切阶段，逐阶段七镜头（动机/边界/决策/执行/问题/结果/反思）
- **可审计的简历 bullet**：可复制正文 + 独立审计映射，每个动词和数字可追溯到证据
- **面试材料**：技术面/主管面/HR面/交叉面角色化故事卡、五类追问树、国内实习敏感题安全答法
- **训练闭环**：逐题模拟面试（默认轻反馈）与面后回写

核心纪律：不虚构、不夸大、团队成果与个人贡献分清、每个数字带口径。真实性内核不可关闭——用户选择交付物，不能选择跳过核验。

## 安装

### Claude Code

```bash
git clone <本仓库地址>
cp -r internship-project-retrospective ~/.claude/skills/
```

### Codex

将仓库放入 Codex 的 skills 目录（含 `agents/openai.yaml` 平台元数据）。

## 使用

自然语言触发，无需命令：

| 你说 | 它做 |
|---|---|
| 帮我复盘我的实习 | P3 完整复盘，分两批交付 |
| 把这段经历写成两条简历 bullet | P2 简历生成（含审计映射） |
| 帮我准备技术面 | P4 技术面材料包 |
| 帮我准备主管面 / HR 面 | P5 角色化准备 |
| 五分钟后面试，帮我检查这段介绍 | P1 急救（≤3 高风险 + 改写骨架） |
| 完整准备求职，全都做 | P6 四批交付 |
| 陪我模拟面试 | 逐题训练，一次一问 |
| 面试完了，复盘这场 | 面后回写事实档案 |

## 结构

```
SKILL.md                            # 入口：约束、真实性内核、套餐路由
references/
  module-router.md                  # 14 个交付模块、7 个套餐、依赖补齐、分批规则
  evidence-and-boundaries.md        # 主张台账、指标证据卡、会话事实锚点
  stage-maps.md                     # 各类项目的阶段映射
  business-and-behavior.md          # 业务证据链、行为面证据化
  llm-deep-dive.md                  # LLM/RAG/Agent/训练项目深挖题库
  general-technical-deep-dive.md    # 软件/平台/数据/算法项目深挖题库
  resume-bullets.md                 # 简历 bullet 生成契约与降级规则
  interview-drill.md                # 角色路由、故事卡、追问树、敏感题
  example-deliverable.md            # 完整格式示例（虚构，带隔离声明）
  deliverable-schema.md             # 交付结构（条目级模块标注）
  evaluation-cases.md               # 12 个回归场景与测试记录
  research-basis.md                 # 方法来源与取舍记录
agents/openai.yaml                  # Codex 平台元数据
```

## 质量验证

12 个回归场景全部在隔离上下文中执行验证（含拒绝夸大、简历证据链、模块范围纪律、口径漂移检测等），记录见 `references/evaluation-cases.md`。

## 方法来源

Amazon 面试指南（STAR 作为表达层）、Google SRE Postmortem Culture、Rules of Machine Learning、Anthropic 评测驱动开发等，取舍记录见 `references/research-basis.md`。

## 许可

未设置。如需开源许可（如 MIT），请自行添加。
