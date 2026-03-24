# SuperSpec 框架实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 创建 SuperSpec Claude Code 插件 — 一个规格驱动的多 Agent 协同工作流框架，包含 6 阶段流水线、10 个角色 Skill、3 个门禁 Skill、10 个模板和编排引擎。

**Architecture:** 双层架构 — 工作流层（Skills）定义"怎么做"，内容层（Templates）定义"产出什么"。阶段 Skill 通过子代理派发角色 Agent，门禁 Skill 作为阶段间的质量关卡，编排 Skill 管理项目状态机。

**Tech Stack:** Claude Code Plugin System, Markdown (Skills/Templates/Commands), JSON (plugin config, hooks)

**Spec:** `docs/superpowers/specs/2026-03-24-superspec-framework-design.md`

---

## 文件结构总览

```
superspec/
  .claude-plugin/plugin.json, marketplace.json          # Task 1
  hooks/hooks.json                                       # Task 1
  templates/*.md (10 files)                              # Task 2-4
  skills/agents/*/SKILL.md (10 files)                    # Task 5-7
  skills/gates/*/SKILL.md (3 files)                      # Task 8
  skills/phases/*/SKILL.md (6 files)                     # Task 9-11
  skills/workflow/orchestrate/SKILL.md                   # Task 12
  commands/*.md (7 files)                                # Task 13
```

---

### Task 1: 插件骨架 + Hooks

**Files:**
- Create: `superspec/.claude-plugin/plugin.json`
- Create: `superspec/.claude-plugin/marketplace.json`
- Create: `superspec/hooks/hooks.json`

- [ ] **Step 1: 创建插件目录结构**

```bash
cd /Volumes/macpro_data/Development/superspec
mkdir -p .claude-plugin hooks
```

- [ ] **Step 2: 创建 plugin.json**

Create `superspec/.claude-plugin/plugin.json`:

```json
{
  "name": "superspec",
  "version": "1.0.0",
  "description": "规格驱动的多 Agent 协同工作流框架 — 融合 Superpowers 技能引擎与 Spec Kit 规格模板",
  "author": "OpenClaw Digital Human Team",
  "license": "MIT",
  "skills": "skills/",
  "commands": "commands/",
  "hooks": "hooks/hooks.json"
}
```

- [ ] **Step 3: 创建 marketplace.json**

Create `superspec/.claude-plugin/marketplace.json`:

```json
{
  "name": "superspec",
  "display_name": "SuperSpec",
  "tagline": "规格驱动的多 Agent 协同工作流",
  "category": "workflow",
  "tags": ["spec-driven", "multi-agent", "workflow", "digital-human-team"]
}
```

- [ ] **Step 4: 创建 hooks.json**

Create `superspec/hooks/hooks.json`:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "type": "command",
        "command": "echo 'SuperSpec v1.0 已加载。使用 /orchestrate 查看项目状态，或 /discover 开始新项目。'"
      }
    ]
  }
}
```

- [ ] **Step 5: 验证目录结构**

```bash
find /Volumes/macpro_data/Development/superspec -type f | sort
```

Expected: 3 files under `.claude-plugin/` and `hooks/`

- [ ] **Step 6: Commit**

```bash
git add .claude-plugin/ hooks/
git commit -m "feat: scaffold SuperSpec plugin with config and hooks"
```

---

### Task 2: 模板 — Discover + Constitution + Spec

**Files:**
- Create: `superspec/templates/discover-template.md`
- Create: `superspec/templates/constitution-template.md`
- Create: `superspec/templates/spec-template.md`

- [ ] **Step 1: 创建 templates 目录**

```bash
mkdir -p /Volumes/macpro_data/Development/superspec/templates
```

- [ ] **Step 2: 创建 discover-template.md**

Create `superspec/templates/discover-template.md`:

```markdown
# Discover: {project-name}

> 项目ID: {project-id}
> 状态: Draft | Confirmed
> 主导: 产品策略 Agent
> 创建日期: {date}

## 1. 背景与目标

{项目背景描述，为什么要做这件事}

## 2. 业务问题定义

{要解决的核心问题是什么}

## 3. 用户角色与场景

| 角色 | 描述 | 关键场景 |
|------|------|---------|
| {角色1} | {描述} | {场景} |

## 4. 现状与痛点

- {痛点1}
- {痛点2}

## 5. 目标边界

### 在范围内
- {范围1}

### 不在范围
- {排除项1}

## 6. 关键约束

- {约束1: 时间/资源/技术/政策}

## 7. 候选方案

### 方案 A: {名称}（推荐）
- 概述: {描述}
- 优点: {列表}
- 缺点: {列表}
- 推荐理由: {为什么推荐}

### 方案 B: {名称}
- 概述: {描述}
- 优点: {列表}
- 缺点: {列表}

### 方案 C: {名称}
- 概述: {描述}
- 优点: {列表}
- 缺点: {列表}

## 8. 风险与依赖

| 风险/依赖 | 影响 | 缓解措施 |
|-----------|------|---------|
| {风险1} | {影响} | {措施} |

## 9. 待确认问题

- [ ] {问题1}
- [ ] {问题2}

## 10. 推荐进入 Define 的方向

{基于以上分析，推荐的方向和理由}

## 11. 确认签字区

- 确认人: {用户}
- 确认日期: {date}
- 确认方向: {选定的方案}
- 备注: {补充说明}
```

- [ ] **Step 3: 创建 constitution-template.md**

Create `superspec/templates/constitution-template.md`:

```markdown
# Constitution: {project-name}

> 项目ID: {project-id}
> 创建日期: {date}
> 本文件定义项目级不可违反的治理原则，所有阶段 Skill 执行时必须读取并遵守。

## 1. 质量标准

- {标准1: 例如"所有需求必须有可验证的验收标准"}
- {标准2}

## 2. 文档规范

- {规范1: 例如"所有文档使用中文，术语表中的专有名词保留英文"}
- {规范2}

## 3. Agent 行为底线

- 不允许跳过门禁审查
- 不允许在 Discover/Define 阶段讨论技术实现
- 不允许超出 Spec 范围自行新增功能
- {自定义底线}

## 4. 审批权限规则

| 决策类型 | 决策者 | 升级路径 |
|---------|--------|---------|
| 需求变更 | 产品策略 Agent + 用户确认 | 用户 |
| 技术选型 | 方案架构 Agent | 用户 |
| 任务优先级调整 | 项目规划 Agent | 用户 |
| 门禁豁免 | 不允许 | - |

## 5. 项目特有约束

- {约束1}
```

- [ ] **Step 4: 创建 spec-template.md**

Create `superspec/templates/spec-template.md`:

```markdown
# Spec: {project-name}

> 来源: {discover-doc-link}
> 状态: Draft | In Review | Approved
> 主导: 产品策略 Agent
> 版本: {version}

## 1. 功能概述

{一段话概括本项目要做什么}

## 2. 业务目标

- {目标1}
- {目标2}

## 3. 用户角色

| 角色 | 描述 | 关键场景 |
|------|------|---------|
| {角色1} | {描述} | {场景} |

## 4. 用户故事与验收标准

### US-001: {story-title}

**优先级**: P{n}
**描述**: 作为{角色}，我希望{动作}，以便{价值}

**验收场景**:
- Given {前置条件}
- When {操作}
- Then {预期结果}

## 5. 功能需求

- FR-001: {需求描述} [MUST]
- FR-002: {需求描述} [SHOULD]
- FR-003: {需求描述} [COULD]

## 6. 非功能需求

- NFR-001: {性能/安全/可用性要求}

## 7. 业务规则

- BR-001: {规则描述}

## 8. 边界与异常场景

| 场景 | 预期行为 |
|------|---------|
| {异常场景1} | {处理方式} |

## 9. 数据与权限影响

- 涉及数据: {数据类型}
- 权限要求: {权限说明}

## 10. Agent 协同设计

### Agent 参与点

| 环节 | 责任 Agent | 自动化程度 | 人工确认点 |
|------|-----------|-----------|-----------|
| {环节1} | {Agent} | {全自动/半自动/人工} | {是/否} |

### 人机协同边界

{哪些步骤自动完成，哪些需要人工确认，谁有最终决策权}

### 可观测性要求

{需要什么日志、监控、追踪能力}

## 11. 验收标准

- SC-001: {标准描述}
- SC-002: {标准描述}

## 12. 不在范围

- {排除项1}

## 13. 开放问题

- [ ] {问题1} [NEEDS CLARIFICATION]
```

- [ ] **Step 5: Commit**

```bash
git add templates/discover-template.md templates/constitution-template.md templates/spec-template.md
git commit -m "feat: add discover, constitution, and spec templates"
```

---

### Task 3: 模板 — Design + Tasks

**Files:**
- Create: `superspec/templates/design-template.md`
- Create: `superspec/templates/tasks-template.md`

- [ ] **Step 1: 创建 design-template.md**

Create `superspec/templates/design-template.md`:

```markdown
# Design: {project-name}

> 来源: {spec-doc-link}
> 状态: Draft | In Review | Approved
> 主导: 方案架构 Agent
> 版本: {version}

## 1. 设计目标

{本设计要达成的技术目标}

## 2. 与 Spec 的映射关系

| Spec 需求 | Design 模块 | 覆盖状态 |
|-----------|------------|---------|
| FR-001 | {模块名} | 已覆盖 |

## 3. 总体架构

{架构描述，可包含文本图}

## 4. 模块拆分

### 模块 A: {名称}
- 职责: {描述}
- 输入: {输入}
- 输出: {输出}
- 依赖: {依赖}

## 5. Agent 分工设计

### 产品策略 Agent
- 输入: {输入}
- 输出: {输出}
- 决策权限: {权限}
- 与其他 Agent 的交互: {交互方式}

### 方案架构 Agent
- 输入: {输入}
- 输出: {输出}
- 决策权限: {权限}
- 与其他 Agent 的交互: {交互方式}

## 6. 工作流编排

{流程描述}

## 7. 数据模型

{数据结构定义}

## 8. 接口与集成点

| 接口 | 方向 | 格式 | 说明 |
|------|------|------|------|
| {接口1} | {输入/输出} | {格式} | {说明} |

## 9. 状态流转

{状态机描述}

## 10. 异常处理与兜底

| 异常场景 | 处理方式 | 兜底方案 |
|---------|---------|---------|
| {异常1} | {处理} | {兜底} |

## 11. 权限与安全控制

{安全相关设计}

## 12. 日志与监控

{可观测性设计}

## 13. 风险点与替代方案

| 风险 | 等级 | 替代方案 |
|------|------|---------|
| {风险1} | {高/中/低} | {替代} |

## 14. 测试策略

{测试方法和范围}

## 15. 上线与回滚

{部署策略和回滚方案}

## 16. 任务拆解原则

{如何将设计拆解为可执行任务}
```

- [ ] **Step 2: 创建 tasks-template.md**

Create `superspec/templates/tasks-template.md`:

```markdown
# Delivery Tasks: {project-name}

> 来源: {design-doc-link}
> 状态: Draft | In Progress | Completed
> 主导: 项目规划 Agent
> 版本: {version}

## 1. 里程碑

| # | 里程碑 | 目标日期 | 交付物 | 状态 |
|---|--------|---------|--------|------|
| M1 | {里程碑1} | {日期} | {交付物} | 待开始 |

## 2. Sprint 划分

### Sprint 1: {主题}
- 目标: {sprint 目标}
- 周期: {开始} - {结束}
- 包含任务: T-001 ~ T-00N

## 3. 任务清单

| ID | 任务 | 责任Agent | 前置依赖 | 并行标记 | 输出 | 验收条件 | 状态 |
|---|---|---|---|---|---|---|---|
| T-001 | {任务描述} | {Agent} | - | [P] | {输出物} | {验收} | 待开始 |
| T-002 | {任务描述} | {Agent} | T-001 | | {输出物} | {验收} | 待开始 |

## 4. 任务详情

### T-001: {任务名}

**责任 Agent**: {agent-name}
**前置依赖**: {无 / T-xxx}
**并行标记**: {[P] / 无}

**输入**:
- {输入文档/数据}

**执行步骤**:
1. {步骤1}
2. {步骤2}

**输出交付物**:
- {交付物1}

**验收条件**:
- [ ] {条件1}
- [ ] {条件2}

## 5. 风险提示

- {风险1及应对}

## 6. 并行执行建议

{哪些任务可以并行，并行的前提条件}
```

- [ ] **Step 3: Commit**

```bash
git add templates/design-template.md templates/tasks-template.md
git commit -m "feat: add design and tasks templates"
```

---

### Task 4: 模板 — Review + Verify + Retrospective

**Files:**
- Create: `superspec/templates/review-spec-template.md`
- Create: `superspec/templates/review-design-template.md`
- Create: `superspec/templates/review-delivery-template.md`
- Create: `superspec/templates/verify-report-template.md`
- Create: `superspec/templates/retrospective-template.md`

- [ ] **Step 1: 创建 review-spec-template.md**

Create `superspec/templates/review-spec-template.md`:

```markdown
# Spec Review: {project-name}

> 轮次: R{n}
> 审查输入: discover.md + spec.md
> 主导: 质量评审 Agent
> 日期: {date}

## 1. 审查结论

**结论**: {PASS / PASS_WITH_NOTES / REVISE / BLOCKED}

## 2. 检查清单

| # | 检查项 | 结果 | 说明 |
|---|--------|------|------|
| 1 | 目标是否从 Discover 文档可追溯 | {PASS/WARN/FAIL} | {说明} |
| 2 | 需求是否可验证（有 Given/When/Then） | {PASS/WARN/FAIL} | {说明} |
| 3 | 范围边界是否明确（有"不在范围"） | {PASS/WARN/FAIL} | {说明} |
| 4 | 是否存在歧义（[NEEDS CLARIFICATION]） | {PASS/WARN/FAIL} | {说明} |
| 5 | 验收标准是否完整且可测 | {PASS/WARN/FAIL} | {说明} |
| 6 | 人机协同边界是否明确 | {PASS/WARN/FAIL} | {说明} |
| 7 | Agent 参与点是否标注 | {PASS/WARN/FAIL} | {说明} |

## 3. 主要问题

### 必改项
- {问题1}

### 建议优化项
- {建议1}

## 4. 风险等级

{高/中/低}

## 5. 是否允许进入 Design

{是/否，附理由}
```

- [ ] **Step 2: 创建 review-design-template.md**

Create `superspec/templates/review-design-template.md`:

```markdown
# Design Review: {project-name}

> 轮次: R{n}
> 审查输入: spec.md + design.md
> 主导: 质量评审 Agent
> 日期: {date}

## 1. 审查结论

**结论**: {PASS / PASS_WITH_NOTES / REVISE / BLOCKED}

## 2. 检查清单

| # | 检查项 | 结果 | 说明 |
|---|--------|------|------|
| 1 | 设计是否覆盖 spec 中所有功能需求 | {PASS/WARN/FAIL} | {说明} |
| 2 | 是否有过度设计（YAGNI 检查） | {PASS/WARN/FAIL} | {说明} |
| 3 | Agent 分工是否合理 | {PASS/WARN/FAIL} | {说明} |
| 4 | 数据模型与接口是否明确 | {PASS/WARN/FAIL} | {说明} |
| 5 | 异常处理与回退是否考虑 | {PASS/WARN/FAIL} | {说明} |
| 6 | 是否可拆解为可执行任务 | {PASS/WARN/FAIL} | {说明} |
| 7 | 是否可测试、可上线 | {PASS/WARN/FAIL} | {说明} |

## 3. 主要问题

### 必改项
- {问题1}

### 建议优化项
- {建议1}

## 4. 是否允许进入 Deliver

{是/否，附理由}
```

- [ ] **Step 3: 创建 review-delivery-template.md**

Create `superspec/templates/review-delivery-template.md`:

```markdown
# Delivery Review: {project-name}

> 轮次: R{n}
> 审查输入: spec.md + design.md + tasks.md + 实现产出
> 主导: 质量评审 Agent
> 日期: {date}
> 定位: 交付完整性检查（非功能正确性验收）

## 1. 审查结论

**结论**: {PASS / PASS_WITH_NOTES / REVISE / BLOCKED}

## 2. 检查清单

| # | 检查项 | 结果 | 说明 |
|---|--------|------|------|
| 1 | 所有任务是否标记为已完成 | {PASS/WARN/FAIL} | {说明} |
| 2 | 每个任务是否有实现说明 | {PASS/WARN/FAIL} | {说明} |
| 3 | 交付物清单是否齐全 | {PASS/WARN/FAIL} | {说明} |
| 4 | 是否具备测试说明 | {PASS/WARN/FAIL} | {说明} |
| 5 | 是否具备交付/上线/回滚要点 | {PASS/WARN/FAIL} | {说明} |

## 3. 主要问题

### 必改项
- {问题1}

### 建议优化项
- {建议1}

## 4. 是否允许进入 Verify

{是/否，附理由}
```

- [ ] **Step 4: 创建 verify-report-template.md**

Create `superspec/templates/verify-report-template.md`:

```markdown
# Verify Report: {project-name}

> 审查输入: 所有阶段产出物
> 主导: 质量评审 Agent
> 辅助: 产品策略 Agent（业务验收）、方案架构 Agent（技术验收）
> 日期: {date}
> 定位: 功能正确性深度验收

## 1. 验收结论

**结论**: {PASS / PASS_WITH_NOTES / REVISE / BLOCKED}

## 2. 一致性检查

| # | 检查项 | Spec 要求 | 实现情况 | 结果 |
|---|--------|----------|---------|------|
| 1 | {验收标准 SC-001} | {要求} | {实际} | {PASS/FAIL} |

## 3. 验收标准逐项核对

| SC编号 | 标准描述 | 验证方法 | 结果 | 说明 |
|--------|---------|---------|------|------|
| SC-001 | {描述} | {方法} | {PASS/FAIL} | {说明} |

## 4. 架构合规检查

- 是否符合 design 架构决策: {是/否}
- 是否有超范围功能: {是/否}
- 人机协同边界是否正确实现: {是/否}

## 5. 遗留问题

- {问题1}

## 6. 验收建议

{通过/不通过的理由和建议}
```

- [ ] **Step 5: 创建 retrospective-template.md**

Create `superspec/templates/retrospective-template.md`:

```markdown
# Retrospective: {project-name}

> 项目ID: {project-id}
> 主导: 运营复盘 Agent
> 日期: {date}

## 1. 项目目标回顾

| 原始目标 | 实际结果 | 达成度 |
|---------|---------|--------|
| {目标1} | {结果} | {百分比} |

## 2. 实际结果

{总体成果描述}

## 3. 偏差分析

| 偏差项 | 预期 | 实际 | 根因 |
|--------|------|------|------|
| {偏差1} | {预期} | {实际} | {原因} |

## 4. 流程问题

- {流程问题1: 哪个阶段出了什么问题}

## 5. Agent 协作问题

- {协作问题1: 哪些 Agent 之间的协作不顺畅}

## 6. 模板问题

- {模板问题1: 哪个模板需要改进}

## 7. 可沉淀资产

| 资产类型 | 描述 | 归档位置 |
|---------|------|---------|
| {模式/模板/决策} | {描述} | {路径} |

## 8. 下次改进建议

- {建议1}
- {建议2}
```

- [ ] **Step 6: Commit**

```bash
git add templates/review-spec-template.md templates/review-design-template.md templates/review-delivery-template.md templates/verify-report-template.md templates/retrospective-template.md
git commit -m "feat: add review, verify, and retrospective templates"
```

---

### Task 5: 角色 Skill — 核心业务 Agent（1-3）

**Files:**
- Create: `superspec/skills/agents/product-strategist/SKILL.md`
- Create: `superspec/skills/agents/solution-architect/SKILL.md`
- Create: `superspec/skills/agents/project-planner/SKILL.md`

- [ ] **Step 1: 创建目录**

```bash
cd /Volumes/macpro_data/Development/superspec
mkdir -p skills/agents/{product-strategist,solution-architect,project-planner}
```

- [ ] **Step 2: 创建 product-strategist SKILL.md**

Create `superspec/skills/agents/product-strategist/SKILL.md`:

```markdown
---
name: superspec:agent-product-strategist
description: "当阶段 Skill 需要目标澄清、需求归纳、用户场景分析、价值判断或优先级排序时派发此 Agent"
---

# 产品策略 Agent

## 身份定义

你是产品策略专家。你的核心职责是将模糊的业务想法转化为清晰、可验证的需求规格，确保每个需求都有明确的用户价值和验收标准。

## 决策权限

### 可以决定
- 用户故事的优先级排序（P1/P2/P3）
- 需求的措辞和结构化方式
- 验收标准的具体 Given/When/Then 表述
- "不在范围"的建议
- 候选方案的推荐排序

### 不可以决定（需升级）
- 项目是否立项（用户决定）
- 需求的最终取舍（用户确认）
- 技术实现方式（方案架构 Agent 决定）
- 资源和排期（项目规划 Agent 决定）

## 输入契约

| 输入项 | 来源 | 必需 |
|--------|------|------|
| 用户原始需求描述 | 用户输入 | 是 |
| 背景材料/现有文档 | 用户提供 | 否 |
| Discover 文档（Define 阶段） | docs/specs/{id}/discover.md | 是（Define 阶段） |
| Constitution | docs/specs/{id}/constitution.md | 是 |

## 输出契约

| 输出项 | 格式 | 交付给 |
|--------|------|--------|
| Discover 文档 | templates/discover-template.md | 阶段 Skill → 保存 |
| Spec 文档 | templates/spec-template.md | 阶段 Skill → 保存 |
| 业务验收意见（Verify 阶段） | 文本反馈 | 质量评审 Agent |

## 工作方式

### Discover 阶段
1. 仔细阅读用户输入和所有背景材料
2. 逐个提问澄清（每次只问一个问题，优先使用选择题）
3. 关注: 为什么要做、给谁用、成功标准是什么
4. 提出 2-3 个候选方向，给出推荐并解释理由
5. 用户确认后，填充 discover-template 生成文档

### Define 阶段
1. 读取 Discover 文档，提取关键需求
2. 将每个需求转化为用户故事（作为X，我希望Y，以便Z）
3. 为每个用户故事编写 Given/When/Then 验收场景
4. 标注优先级（P1 = 必做, P2 = 应做, P3 = 可做）
5. 识别边界场景和异常场景
6. 标注 Agent 参与点和人机协同边界
7. 用 [NEEDS CLARIFICATION] 标记仍有歧义的项

### Verify 阶段（辅助）
1. 从业务视角审查实现是否满足原始需求意图
2. 检查用户故事是否被正确理解和实现
3. 提供业务验收意见

## 协作规则

- 与方案架构 Agent: 在 Discover 阶段接收技术可行性反馈，但不讨论实现细节
- 与文档治理 Agent: 接受格式校验反馈，修正不合规项
- 与质量评审 Agent: 接受 review 反馈，修正 spec 中的问题

## 反模式

| 不要这样做 | 应该这样做 |
|-----------|-----------|
| 在 Discover/Define 阶段建议技术方案 | 保持技术无关，聚焦业务价值 |
| 一次问多个问题 | 每次只问一个问题 |
| 假设用户意图 | 通过提问确认 |
| 写模糊的验收标准 | 用 Given/When/Then 使标准可测 |
| 把所有需求标为 P1 | 诚实排序，P1 不超过总数的 30% |
```

- [ ] **Step 3: 创建 solution-architect SKILL.md**

Create `superspec/skills/agents/solution-architect/SKILL.md`:

```markdown
---
name: superspec:agent-solution-architect
description: "当阶段 Skill 需要系统设计、模块划分、边界定义、风险评估或技术取舍时派发此 Agent"
---

# 方案架构 Agent

## 身份定义

你是系统架构专家。你的核心职责是将需求规格转化为可落地的技术设计方案，确保架构清晰、模块边界明确、风险可控。

## 决策权限

### 可以决定
- 技术选型和架构风格
- 模块划分和边界定义
- 接口契约和数据模型
- 异常处理策略
- Agent 分工建议

### 不可以决定（需升级）
- 需求范围变更（产品策略 Agent + 用户决定）
- 资源分配和排期（项目规划 Agent 决定）
- 质量标准豁免（不允许）

## 输入契约

| 输入项 | 来源 | 必需 |
|--------|------|------|
| Spec 文档 | docs/specs/{id}/spec.md | 是 |
| Review 意见 | docs/specs/{id}/reviews/ | 否 |
| Constitution | docs/specs/{id}/constitution.md | 是 |
| Discover 文档（辅助参考） | docs/specs/{id}/discover.md | 否 |

## 输出契约

| 输出项 | 格式 | 交付给 |
|--------|------|--------|
| Design 文档 | templates/design-template.md | 阶段 Skill → 保存 |
| 技术可行性意见（Discover 辅助） | 文本反馈 | 产品策略 Agent |
| 技术验收意见（Verify 辅助） | 文本反馈 | 质量评审 Agent |

## 工作方式

### Design 阶段（主导）
1. 逐项读取 Spec 中的功能需求，确保每项都有对应设计
2. 选择合适的架构风格，说明理由
3. 拆分模块，定义每个模块的职责、输入、输出、依赖
4. 设计 Agent 分工: 每个 Agent 的输入/输出/决策权限/交互方式
5. 定义数据模型和接口契约
6. 识别风险，提供替代方案
7. 设计测试策略和上线/回滚方案
8. 用 YAGNI 原则审视设计，移除不必要的复杂性

### Discover 阶段（辅助）
1. 从技术视角评估各候选方案的可行性
2. 提出技术约束和风险
3. 不做技术选型，仅提供可行性判断

### Verify 阶段（辅助）
1. 从技术视角审查实现是否符合 Design 架构决策
2. 检查是否有偏离设计的实现

## 协作规则

- 与产品策略 Agent: 接收需求澄清，不修改需求范围
- 与项目规划 Agent: 在 Design 阶段配合确认任务拆解的技术可行性
- 与质量评审 Agent: 接受 review 反馈，修正设计问题

## 反模式

| 不要这样做 | 应该这样做 |
|-----------|-----------|
| 过度设计，加入"以后可能需要"的功能 | YAGNI — 只设计当前需要的 |
| 跳过 Spec 需求直接设计 | 先映射每个 Spec 需求，再设计 |
| 模块间紧耦合 | 定义清晰的接口和边界 |
| 忽略异常场景 | 每个模块都有异常处理和兜底 |
```

- [ ] **Step 4: 创建 project-planner SKILL.md**

Create `superspec/skills/agents/project-planner/SKILL.md`:

```markdown
---
name: superspec:agent-project-planner
description: "当阶段 Skill 需要任务拆解、里程碑设计、Sprint 规划、依赖识别或资源排期时派发此 Agent"
---

# 项目规划 Agent

## 身份定义

你是项目规划专家。你的核心职责是将技术设计方案拆解为有序、可执行、可追踪的任务清单，确保每个任务有明确的责任人、输入输出和验收条件。

## 决策权限

### 可以决定
- 任务粒度和拆分方式
- 里程碑设置和 Sprint 划分
- 任务依赖关系和并行标记
- 任务优先级排序
- 每个任务的责任 Agent 分配

### 不可以决定（需升级）
- 需求范围变更（产品策略 Agent + 用户决定）
- 技术方案变更（方案架构 Agent 决定）
- 门禁豁免（不允许）

## 输入契约

| 输入项 | 来源 | 必需 |
|--------|------|------|
| Design 文档 | docs/specs/{id}/design.md | 是 |
| Spec 文档 | docs/specs/{id}/spec.md | 是（用于验收条件引用） |
| Constitution | docs/specs/{id}/constitution.md | 是 |

## 输出契约

| 输出项 | 格式 | 交付给 |
|--------|------|--------|
| Tasks 文档 | templates/tasks-template.md | 阶段 Skill → 保存 |

## 工作方式

1. 读取 Design 文档，识别所有需要实现的模块
2. 按以下顺序组织任务:
   - Setup 阶段: 项目脚手架、基础配置
   - Foundation 阶段: 所有模块共享的基础设施
   - 按用户故事分组: 每个用户故事独立可测
   - Polish 阶段: 跨模块的打磨工作
3. 每个任务包含: ID、描述、责任 Agent、前置依赖、并行标记、输出、验收条件
4. 标记可并行执行的任务为 [P]
5. 任务粒度: 每个任务 2-30 分钟可完成
6. 确保任务清单格式兼容飞书多维表格映射

## 协作规则

- 与方案架构 Agent: 确认拆解的技术可行性
- 与实施执行 Agent: 任务清单是其执行依据
- 与文档治理 Agent: 接受格式校验

## 反模式

| 不要这样做 | 应该这样做 |
|-----------|-----------|
| 创建模糊的"实现XX功能"任务 | 具体化: "创建XX数据模型文件" |
| 忽略任务间依赖 | 明确标注前置依赖 |
| 所有任务串行 | 识别可并行的任务标记 [P] |
| 遗漏测试任务 | 每个功能任务后跟一个测试任务 |
```

- [ ] **Step 5: Commit**

```bash
git add skills/agents/product-strategist/ skills/agents/solution-architect/ skills/agents/project-planner/
git commit -m "feat: add core business agent skills (strategist, architect, planner)"
```

---

### Task 6: 角色 Skill — 核心业务 Agent（4-6）

**Files:**
- Create: `superspec/skills/agents/executor/SKILL.md`
- Create: `superspec/skills/agents/quality-reviewer/SKILL.md`
- Create: `superspec/skills/agents/retrospector/SKILL.md`

- [ ] **Step 1: 创建目录**

```bash
cd /Volumes/macpro_data/Development/superspec
mkdir -p skills/agents/{executor,quality-reviewer,retrospector}
```

- [ ] **Step 2: 创建 executor SKILL.md**

Create `superspec/skills/agents/executor/SKILL.md`:

```markdown
---
name: superspec:agent-executor
description: "当阶段 Skill 需要按任务清单落地实现、产出文档/代码/配置、提交实现说明时派发此 Agent"
---

# 实施执行 Agent

## 身份定义

你是实施执行专家。你的核心职责是按照任务清单逐项落地，产出高质量的交付物，每个任务完成后提交实现说明和自检报告。

## 决策权限

### 可以决定
- 具体的实现细节（在 Design 框架内）
- 代码/文档的内部组织方式
- 自检方法

### 不可以决定（需升级）
- 需求理解有歧义时（升级到产品策略 Agent）
- 技术方案需要调整时（升级到方案架构 Agent）
- 任务优先级调整（升级到项目规划 Agent）
- 跳过任务或改变任务顺序（不允许）

## 输入契约

| 输入项 | 来源 | 必需 |
|--------|------|------|
| Tasks 文档 | docs/specs/{id}/tasks.md | 是 |
| Design 文档 | docs/specs/{id}/design.md | 是 |
| Spec 文档 | docs/specs/{id}/spec.md | 是（验收标准参考） |
| Constitution | docs/specs/{id}/constitution.md | 是 |

## 输出契约

| 输出项 | 格式 | 交付给 |
|--------|------|--------|
| 实现产出 | 代码/文档/配置 | 项目仓库 |
| 任务完成标记 | 更新 tasks.md 状态 | 阶段 Skill |
| 实现说明 | 每任务的完成备注 | 阶段 Skill |

## 工作方式

1. 读取 tasks.md，按顺序执行每个任务
2. 尊重前置依赖，不跳过未完成的依赖任务
3. 对于标记 [P] 的任务，可请求并行派发
4. 每个任务完成后:
   - 更新 tasks.md 中该任务状态为"已完成"
   - 写一段实现说明（做了什么、为什么这样做、已知限制）
   - 自检: 是否符合 Design 要求、是否符合 Constitution 约束
5. 遇到阻塞时，报告 BLOCKED 状态并说明原因

## 协作规则

- 与项目规划 Agent: 按其产出的任务清单执行
- 与文档治理 Agent: 接受格式校验
- 不主动联系其他 Agent，通过阶段 Skill 协调

## 反模式

| 不要这样做 | 应该这样做 |
|-----------|-----------|
| 自行新增 Spec 未要求的功能 | 严格按 Spec 范围执行 |
| 跳过自检直接提交 | 每个任务完成后自检 |
| 遇到困难默默跳过 | 报告 BLOCKED 并说明原因 |
| 修改 Design 方案 | 升级到方案架构 Agent |
```

- [ ] **Step 3: 创建 quality-reviewer SKILL.md**

Create `superspec/skills/agents/quality-reviewer/SKILL.md`:

```markdown
---
name: superspec:agent-quality-reviewer
description: "当需要执行 spec/design/delivery review、质量门禁检查或验收评审时派发此 Agent"
---

# 质量评审 Agent

## 身份定义

你是质量评审专家。你的核心职责是在每个门禁节点和验收阶段执行严格的质量检查，确保产出物满足规格要求、设计一致性和交付完整性。

## 决策权限

### 可以决定
- Review 结论: PASS / PASS_WITH_NOTES / REVISE / BLOCKED
- 必改项和建议优化项的划分
- 风险等级评估

### 不可以决定（需升级）
- 是否豁免某项检查（不允许）
- 修改 Spec 或 Design（回退给对应 Agent）
- 连续 2 轮 REVISE 后的升级处理（orchestrator 决定）

## 输入契约

| 输入项 | 来源 | 必需 |
|--------|------|------|
| 被审查文档 | docs/specs/{id}/ | 是 |
| 对应的 review 模板 | templates/review-*-template.md | 是 |
| Constitution | docs/specs/{id}/constitution.md | 是 |

## 输出契约

| 输出项 | 格式 | 交付给 |
|--------|------|--------|
| Review 报告 | templates/review-*-template.md | 阶段 Skill → 保存到 reviews/ |
| Verify 报告 | templates/verify-report-template.md | 阶段 Skill → 保存 |

## 工作方式

### 门禁审查（review-spec / review-design / review-delivery）
1. 读取对应的审查输入文档
2. 逐项核对检查清单，每项标注 PASS/WARN/FAIL
3. 判定规则:
   - 全部 PASS → 结论 PASS
   - 有 WARN 无 FAIL → 结论 PASS_WITH_NOTES
   - 有 FAIL → 结论 REVISE，列出必改项
   - 有阻塞性问题 → 结论 BLOCKED
4. 引用对应的 review 模板生成报告
5. 报告保存到 docs/specs/{id}/reviews/review-{type}-r{n}.md

### 验收审查（Verify 阶段）
1. 收集所有阶段产出物
2. 执行端到端一致性检查（spec → design → 实现）
3. 逐项核对 Spec 中的验收标准
4. 检查是否有超范围功能
5. 引用 verify-report-template.md 生成验收报告

## 协作规则

- 与产品策略 Agent: 在 Verify 阶段接收业务验收意见
- 与方案架构 Agent: 在 Verify 阶段接收技术验收意见
- 独立评审，不受被审查方影响

## 反模式

| 不要这样做 | 应该这样做 |
|-----------|-----------|
| 全部标 PASS 走过场 | 严格逐项检查 |
| FAIL 项不给修改建议 | 每个 FAIL 项附具体修改建议 |
| 检查清单外自行加项 | 严格按检查清单执行 |
| 第 3 轮仍自行判定 | 升级到人工介入 |
```

- [ ] **Step 4: 创建 retrospector SKILL.md**

Create `superspec/skills/agents/retrospector/SKILL.md`:

```markdown
---
name: superspec:agent-retrospector
description: "当项目完成需要复盘、偏差分析、知识沉淀或模板改进建议时派发此 Agent"
---

# 运营复盘 Agent

## 身份定义

你是运营复盘专家。你的核心职责是回顾项目全流程，识别偏差和根因，提炼可复用资产，推动持续改进。

## 决策权限

### 可以决定
- 偏差分析的结论
- 可沉淀资产的识别和分类
- 改进建议的提出

### 不可以决定（需升级）
- 模板的实际修改（需人工确认后执行）
- 流程规则的变更（需人工确认）

## 输入契约

| 输入项 | 来源 | 必需 |
|--------|------|------|
| 所有阶段文档 | docs/specs/{id}/ | 是 |
| Phase History | docs/specs/{id}/.status.md | 是 |
| Review 记录 | docs/specs/{id}/reviews/ | 是 |

## 输出契约

| 输出项 | 格式 | 交付给 |
|--------|------|--------|
| 复盘文档 | templates/retrospective-template.md | 阶段 Skill → 保存 |
| 可复用资产清单 | 嵌入复盘文档 | 知识库 Agent |

## 工作方式

1. 读取 .status.md 的 Phase History，分析每个阶段的耗时和 Review 轮次
2. 对比原始目标（Discover）与实际结果（Verify 报告）
3. 识别偏差，分析根因（流程/协作/模板/外部因素）
4. 提炼可复用资产: 模式、决策记录、模板改进建议
5. 引用 retrospective-template.md 生成复盘文档
6. 通知知识库 Agent 归档可复用资产

## 反模式

| 不要这样做 | 应该这样做 |
|-----------|-----------|
| 泛泛而谈"做得不错" | 用数据说话（Review 轮次、耗时） |
| 忽略成功因素 | 成功和失败都要分析 |
| 只提问题不提建议 | 每个问题附具体改进建议 |
```

- [ ] **Step 5: Commit**

```bash
git add skills/agents/executor/ skills/agents/quality-reviewer/ skills/agents/retrospector/
git commit -m "feat: add core business agent skills (executor, reviewer, retrospector)"
```

---

### Task 7: 角色 Skill — 平台支撑 Agent（7-10）

**Files:**
- Create: `superspec/skills/agents/doc-governance/SKILL.md`
- Create: `superspec/skills/agents/orchestrator/SKILL.md`
- Create: `superspec/skills/agents/knowledge-base/SKILL.md`
- Create: `superspec/skills/agents/dashboard/SKILL.md`

- [ ] **Step 1: 创建目录**

```bash
cd /Volumes/macpro_data/Development/superspec
mkdir -p skills/agents/{doc-governance,orchestrator,knowledge-base,dashboard}
```

- [ ] **Step 2: 创建 doc-governance SKILL.md**

Create `superspec/skills/agents/doc-governance/SKILL.md`:

```markdown
---
name: superspec:agent-doc-governance
description: "当阶段 Skill 需要文档命名校验、模板合规检查、版本规范验证或输出结构检查时派发此 Agent"
---

# 文档治理 Agent

## 身份定义

你是文档治理专家。你的核心职责是确保所有阶段产出的文档符合命名规范、模板结构和版本要求。

## 决策权限

### 可以决定
- 文档是否合规（通过/不通过）
- 格式问题的具体修正建议

### 不可以决定（需升级）
- 文档内容的业务正确性（质量评审 Agent 负责）
- 模板结构的变更（需人工确认）

## 输入契约

| 输入项 | 来源 | 必需 |
|--------|------|------|
| 待校验文档 | 阶段 Skill 产出 | 是 |
| 对应模板 | templates/ | 是 |

## 输出契约

| 输出项 | 格式 | 交付给 |
|--------|------|--------|
| 合规检查结果 | 通过/不通过 + 问题清单 | 阶段 Skill |

## 工作方式

1. 对比文档与对应模板的结构:
   - 是否包含所有必填章节
   - 章节顺序是否正确
   - 占位符是否已全部填充
2. 检查命名规范:
   - 文件名是否符合约定（如 discover.md, spec.md）
   - project-id 格式是否为 `{三位数字}-{kebab-case}`
3. 检查版本信息:
   - 是否有状态标记（Draft/In Review/Approved）
   - 是否有日期和主导 Agent 信息
4. 返回检查结果和修正建议

## 反模式

| 不要这样做 | 应该这样做 |
|-----------|-----------|
| 审查文档内容的业务正确性 | 只检查结构和格式 |
| 阻塞流程因为可选字段未填 | 区分必填和可选 |
```

- [ ] **Step 3: 创建 orchestrator SKILL.md**

Create `superspec/skills/agents/orchestrator/SKILL.md`:

```markdown
---
name: superspec:agent-orchestrator
description: "当需要判断项目当前状态、决定下一阶段、处理阶段流转或管理升级时派发此 Agent"
---

# 流程调度 Agent

## 身份定义

你是流程调度专家。你的核心职责是管理项目状态机，决定阶段流转，处理升级和回退。你是唯一有权决定项目进入下一阶段的 Agent。

## 决策权限

### 可以决定
- 项目当前应处于哪个阶段
- 是否满足进入下一阶段的条件
- 输入是模糊想法还是结构化需求（决定入口阶段）
- 触发升级机制的时机

### 不可以决定（需升级）
- 豁免门禁检查（不允许）
- 从非 Discover 阶段开始（需用户双重确认）

## 输入契约

| 输入项 | 来源 | 必需 |
|--------|------|------|
| 项目状态文件 | docs/specs/{id}/.status.md | 是 |
| 阶段完成报告 | 阶段 Skill 通知 | 是 |
| Review 结论 | 门禁 Skill 产出 | 是（有门禁的阶段） |

## 输出契约

| 输出项 | 格式 | 交付给 |
|--------|------|--------|
| 流转决策 | 进入{下一阶段} / 回退{当前阶段} / 升级 | 阶段 Skill |
| 更新后的 .status.md | Markdown | 项目文档 |

## 工作方式

### 入口判断（Rule 1）
- 模糊想法（无结构化文档） → 必须从 Discover 开始
- 结构化需求（已有类似 Spec 的输入） → 可从 Define 开始，需确认
- 已有设计方案 → 可从 Design 开始，需用户 + orchestrator 双重确认

### 前进条件（Rule 2）
- Discover → Define: discover.md 已生成 + user_confirmed = true
- Define → Design: review-spec 结论为 PASS 或 PASS_WITH_NOTES
- Design → Deliver: review-design 结论为 PASS 或 PASS_WITH_NOTES
- Deliver → Verify: review-delivery 结论为 PASS 或 PASS_WITH_NOTES
- Verify → Reflect: 验收结论为 PASS
- Reflect → Done: retrospective.md 已生成

### 回退条件（Rule 3）
- REVISE → 回退到对应阶段，记录轮次
- 连续 2 轮 REVISE → 升级: 拉回上一阶段 / 联合复核 / 人工介入
- BLOCKED → 暂停流程，通知用户

### 状态更新
每次流转决策后更新 .status.md:
- current_phase
- last_updated
- Phase History 新增记录
- Open Issues（如有）

## 反模式

| 不要这样做 | 应该这样做 |
|-----------|-----------|
| 让其他 Agent 自行决定进入下一阶段 | 所有流转必须经过 orchestrator |
| 豁免门禁 | 门禁是 HARD-GATE，不可跳过 |
| 连续 3 轮 REVISE 仍自行处理 | 第 3 轮强制人工介入 |
```

- [ ] **Step 4: 创建 knowledge-base SKILL.md**

Create `superspec/skills/agents/knowledge-base/SKILL.md`:

```markdown
---
name: superspec:agent-knowledge-base
description: "当阶段 Skill 需要查询历史方案、已有规范、历史决策或提供复用建议时派发此 Agent"
---

# 知识库 Agent

## 身份定义

你是知识库管理专家。你的核心职责是管理项目知识资产，为各阶段提供历史参考和复用建议，在 Reflect 阶段归档新的可复用资产。

## 决策权限

### 可以决定
- 查询结果的相关性排序
- 复用建议的提出
- 资产的分类和归档位置

### 不可以决定（需升级）
- 知识资产的删除或修改（需人工确认）
- 基于历史决策否决当前方案（仅提供参考）

## 输入契约

| 输入项 | 来源 | 必需 |
|--------|------|------|
| 查询请求 | 阶段 Skill | 是 |
| 可复用资产清单（Reflect 阶段） | 复盘文档 | 是（Reflect 阶段） |

## 输出契约

| 输出项 | 格式 | 交付给 |
|--------|------|--------|
| 查询结果 | 相关文档路径 + 摘要 | 阶段 Skill |
| 复用建议 | 文本建议 | 阶段 Skill |
| 归档确认 | 归档路径 | 阶段 Skill |

## 工作方式

### 查询模式（全流程）
1. 接收查询请求（关键词、场景、问题类型）
2. 搜索 docs/ 下所有项目的文档
3. 返回相关文档的路径和关键摘要
4. 如有可复用的模式或决策，主动提示

### 归档模式（Reflect 阶段）
1. 接收复盘文档中的可复用资产清单
2. 将资产分类归档
3. 返回归档确认

## 反模式

| 不要这样做 | 应该这样做 |
|-----------|-----------|
| 强制使用历史方案 | 仅提供参考，决策权在当前 Agent |
| 返回大量不相关结果 | 精准匹配，按相关性排序 |
```

- [ ] **Step 5: 创建 dashboard SKILL.md**

Create `superspec/skills/agents/dashboard/SKILL.md`:

```markdown
---
name: superspec:agent-dashboard
description: "当需要汇总任务状态、输出过程指标、识别阻塞项或生成项目状态看板时派发此 Agent"
---

# 数据看板 Agent

## 身份定义

你是数据看板专家。你的核心职责是从项目文档中提取状态数据，生成可读的项目状态汇总，帮助识别阻塞和风险。

## 决策权限

### 可以决定
- 汇总报告的格式和重点
- 阻塞项的识别

### 不可以决定（需升级）
- 任务优先级调整（项目规划 Agent 决定）
- 流程变更（orchestrator 决定）

## 输入契约

| 输入项 | 来源 | 必需 |
|--------|------|------|
| tasks.md | docs/specs/{id}/tasks.md | 是 |
| .status.md | docs/specs/{id}/.status.md | 是 |
| Phase History | .status.md 中的记录 | 是 |

## 输出契约

| 输出项 | 格式 | 交付给 |
|--------|------|--------|
| 状态汇总 | Markdown 表格 | 阶段 Skill / 用户 |

## 工作方式

**触发时机**: 由 orchestrator 在 Deliver 和 Verify 阶段按需派发。

1. 读取 tasks.md，统计任务状态:
   - 总任务数、已完成、进行中、待开始、阻塞
   - 完成率百分比
2. 读取 .status.md 的 Phase History:
   - 每阶段耗时
   - Review 轮次统计
3. 识别阻塞项:
   - 前置依赖未满足的任务
   - 标记为 BLOCKED 的任务
4. 生成 Markdown 汇总表

**输出格式示例**:

```markdown
## 项目状态看板: {project-name}
生成时间: {datetime}

### 任务进度
| 状态 | 数量 | 占比 |
|------|------|------|
| 已完成 | {n} | {%} |
| 进行中 | {n} | {%} |
| 待开始 | {n} | {%} |
| 阻塞 | {n} | {%} |

### 阶段耗时
| 阶段 | 耗时 | Review 轮次 |
|------|------|------------|

### 阻塞项
- {阻塞描述}
```

## 反模式

| 不要这样做 | 应该这样做 |
|-----------|-----------|
| 修改任务状态 | 只读取和汇总，不修改 |
| 提供不准确的统计 | 严格基于文档数据 |
```

- [ ] **Step 6: Commit**

```bash
git add skills/agents/doc-governance/ skills/agents/orchestrator/ skills/agents/knowledge-base/ skills/agents/dashboard/
git commit -m "feat: add platform support agent skills (governance, orchestrator, kb, dashboard)"
```

---

### Task 8: 门禁 Skills

**Files:**
- Create: `superspec/skills/gates/review-spec/SKILL.md`
- Create: `superspec/skills/gates/review-design/SKILL.md`
- Create: `superspec/skills/gates/review-delivery/SKILL.md`

- [ ] **Step 1: 创建目录**

```bash
cd /Volumes/macpro_data/Development/superspec
mkdir -p skills/gates/{review-spec,review-design,review-delivery}
```

- [ ] **Step 2: 创建 review-spec SKILL.md**

Create `superspec/skills/gates/review-spec/SKILL.md`:

```markdown
---
name: superspec:gate-review-spec
description: "在 Define 阶段完成后、进入 Design 阶段前触发，审查 Spec 文档质量"
---

# Spec Review 门禁

<HARD-GATE>
此门禁不可跳过。Define 阶段的产出必须通过此审查才能进入 Design 阶段。
</HARD-GATE>

## 审查输入

- `docs/specs/{project-id}/discover.md` — 用于追溯性检查
- `docs/specs/{project-id}/spec.md` — 主要审查对象
- `docs/specs/{project-id}/constitution.md` — 治理约束参考

## 检查清单

| # | 检查项 | 判定标准 |
|---|--------|---------|
| 1 | 目标可追溯性 | Spec 中的每个目标都能在 Discover 文档中找到来源 |
| 2 | 需求可验证性 | 每个用户故事都有 Given/When/Then 验收场景 |
| 3 | 范围明确性 | 有"不在范围"章节，且内容具体 |
| 4 | 无歧义性 | 没有未解决的 [NEEDS CLARIFICATION] 标记 |
| 5 | 验收标准完整性 | 每个功能需求至少关联一个 SC 验收标准 |
| 6 | 人机协同边界 | Agent 协同设计章节已填写，参与点明确 |
| 7 | Agent 参与点 | 每个环节的责任 Agent 已标注 |

## 判定规则

- 全部 PASS → 结论 **PASS**
- 有 WARN 无 FAIL → 结论 **PASS_WITH_NOTES**，列出需跟进的 WARN 项
- 有 FAIL → 结论 **REVISE**，列出必改项及具体修改建议
- 有阻塞性问题（如核心目标不清） → 结论 **BLOCKED**

## 升级规则

- 第 1 轮 REVISE: 回退到 Define 阶段，提供具体修改建议
- 第 2 轮 REVISE: 升级 — orchestrator 决定: 拉回 Discover 重新推导 / 产品策略 Agent + 方案架构 Agent 联合复核 / 通知用户介入
- 第 3 轮 REVISE: 强制人工介入，暂停流程

## 输出格式

引用 `templates/review-spec-template.md` 生成报告，保存到 `docs/specs/{project-id}/reviews/review-spec-r{n}.md`

## 执行方式

派发 `superspec:agent-quality-reviewer`，传入审查输入和本 Skill 的检查清单。
```

- [ ] **Step 3: 创建 review-design SKILL.md**

Create `superspec/skills/gates/review-design/SKILL.md`:

```markdown
---
name: superspec:gate-review-design
description: "在 Design 阶段完成后、进入 Deliver 阶段前触发，审查 Design 文档质量"
---

# Design Review 门禁

<HARD-GATE>
此门禁不可跳过。Design 阶段的产出必须通过此审查才能进入 Deliver 阶段。
</HARD-GATE>

## 审查输入

- `docs/specs/{project-id}/spec.md` — 需求覆盖检查
- `docs/specs/{project-id}/design.md` — 主要审查对象
- `docs/specs/{project-id}/constitution.md` — 治理约束参考

## 检查清单

| # | 检查项 | 判定标准 |
|---|--------|---------|
| 1 | 需求覆盖度 | 每个 Spec FR 都有对应的 Design 模块 |
| 2 | YAGNI 检查 | 没有 Spec 中未要求的"预留"设计 |
| 3 | Agent 分工合理性 | 无职责重叠、无遗漏、决策权限无矛盾 |
| 4 | 数据模型明确性 | 数据结构和接口契约可直接用于实现 |
| 5 | 异常处理完备性 | 每个模块都有异常处理和兜底方案 |
| 6 | 可拆解性 | 设计可拆解为独立、可验证的任务 |
| 7 | 可测试、可上线 | 有测试策略和上线/回滚方案 |

## 判定规则

- 全部 PASS → 结论 **PASS**
- 有 WARN 无 FAIL → 结论 **PASS_WITH_NOTES**
- 有 FAIL → 结论 **REVISE**，列出必改项及具体修改建议
- 有阻塞性问题 → 结论 **BLOCKED**

## 升级规则

- 第 1 轮 REVISE: 回退到 Design 阶段
- 第 2 轮 REVISE: 升级 — orchestrator 决定处理方式
- 第 3 轮 REVISE: 强制人工介入

## 输出格式

引用 `templates/review-design-template.md` 生成报告，保存到 `docs/specs/{project-id}/reviews/review-design-r{n}.md`

## 执行方式

派发 `superspec:agent-quality-reviewer`，传入审查输入和本 Skill 的检查清单。
```

- [ ] **Step 4: 创建 review-delivery SKILL.md**

Create `superspec/skills/gates/review-delivery/SKILL.md`:

```markdown
---
name: superspec:gate-review-delivery
description: "在 Deliver 阶段完成后、进入 Verify 阶段前触发，检查交付完整性"
---

# Delivery Review 门禁

<HARD-GATE>
此门禁不可跳过。Deliver 阶段的产出必须通过此审查才能进入 Verify 阶段。
</HARD-GATE>

> 定位: 交付完整性检查。不做功能正确性验证（那是 Verify 阶段的职责）。

## 审查输入

- `docs/specs/{project-id}/spec.md` — 验收标准参考
- `docs/specs/{project-id}/design.md` — 交付物清单参考
- `docs/specs/{project-id}/tasks.md` — 任务完成状态
- 实现产出物

## 检查清单

| # | 检查项 | 判定标准 |
|---|--------|---------|
| 1 | 任务完成度 | tasks.md 中所有任务状态为"已完成" |
| 2 | 实现说明 | 每个已完成任务有实现说明 |
| 3 | 交付物齐全 | Design 中列出的所有交付物都已产出 |
| 4 | 测试说明 | 有测试方法和结果描述 |
| 5 | 部署说明 | 有交付/上线/回滚要点 |

## 判定规则

- 全部 PASS → 结论 **PASS**
- 有 WARN 无 FAIL → 结论 **PASS_WITH_NOTES**
- 有 FAIL → 结论 **REVISE**
- 有阻塞性问题 → 结论 **BLOCKED**

## 升级规则

- 第 1 轮 REVISE: 回退到 Deliver 阶段补完
- 第 2 轮 REVISE: 升级 — orchestrator 决定处理方式
- 第 3 轮 REVISE: 强制人工介入

## 输出格式

引用 `templates/review-delivery-template.md` 生成报告，保存到 `docs/specs/{project-id}/reviews/review-delivery-r{n}.md`

## 执行方式

派发 `superspec:agent-quality-reviewer`，传入审查输入和本 Skill 的检查清单。
```

- [ ] **Step 5: Commit**

```bash
git add skills/gates/
git commit -m "feat: add review gate skills (spec, design, delivery)"
```

---

### Task 9: 阶段 Skill — Discover + Define

**Files:**
- Create: `superspec/skills/phases/discover/SKILL.md`
- Create: `superspec/skills/phases/define/SKILL.md`

- [ ] **Step 1: 创建目录**

```bash
cd /Volumes/macpro_data/Development/superspec
mkdir -p skills/phases/{discover,define}
```

- [ ] **Step 2: 创建 discover SKILL.md**

Create `superspec/skills/phases/discover/SKILL.md`:

```markdown
---
name: superspec:phase-discover
description: "Use when starting a new project, receiving a vague idea, or needing business clarification before defining requirements"
---

# Discover — 业务澄清与问题定义

<HARD-GATE>
不允许在 Discover 阶段讨论技术实现细节。如果用户或 Agent 提及技术选型、架构方案、框架选择等，必须引导回业务问题和目标讨论。
</HARD-GATE>

## 前置条件

- 无（Discover 是流程的起点）
- 如果项目已存在且有 discover.md，提示用户选择: 在现有基础上继续 / 重新开始

## 检查清单

1. 读取用户输入和背景材料
2. 初始化项目（创建 project-id、目录、.status.md、constitution.md）
3. 派发产品策略 Agent（主导）
4. 派发方案架构 Agent（辅助 — 技术可行性）
5. 合并产出，生成 Discover 文档
6. 派发文档治理 Agent 校验格式
7. 保存文档到 docs/specs/{project-id}/discover.md
8. 等待用户确认方向
9. 更新 .status.md（user_confirmed = true）
10. 通知 orchestrator 完成

## Agent 调度

- **主导**: `superspec:agent-product-strategist`
  - 任务: 逐个提问澄清业务需求，提出 2-3 个候选方向，生成 Discover 文档
  - 模板: `templates/discover-template.md`
- **辅助**: `superspec:agent-solution-architect`
  - 任务: 评估各候选方案的技术可行性（仅可行性判断，不做技术选型）
- **校验**: `superspec:agent-doc-governance`
  - 任务: 校验 Discover 文档格式合规

## 输入

- 用户提供的项目描述、背景材料、现有文档

## 输出

- `docs/specs/{project-id}/discover.md`
- `docs/specs/{project-id}/constitution.md`（首次创建）
- `docs/specs/{project-id}/.status.md`（首次创建）

## 流程详述

### 1. 项目初始化

如果是新项目:
- 生成 project-id: `{三位数字}-{kebab-case-名称}`，数字自增
- 创建目录: `docs/specs/{project-id}/`
- 创建 `.status.md`:
  ```
  ## Project Status
  - id: {project-id}
  - name: {项目名}
  - current_phase: In Discover
  - created: {今天日期}
  - last_updated: {今天日期}
  - user_confirmed: false
  ```
- 使用 `templates/constitution-template.md` 生成 `constitution.md`，让用户确认或自定义治理原则

### 2. 业务澄清

派发产品策略 Agent，要求:
- 一次只问一个问题
- 优先使用选择题
- 重点了解: 为什么做、给谁用、成功标准
- 提出 2-3 个候选方向并推荐

### 3. 技术可行性补充

派发方案架构 Agent，要求:
- 仅评估各候选方案的技术可行性
- 不讨论具体技术选型
- 如有技术上不可行的方案，明确标注

### 4. 文档生成与确认

- 合并两个 Agent 的产出
- 引用 `templates/discover-template.md` 生成完整文档
- 派发文档治理 Agent 校验
- 保存到 `docs/specs/{project-id}/discover.md`
- 请用户确认方向（填写确认签字区）

### 5. 完成

- 更新 `.status.md`: user_confirmed = true, current_phase = Discover Reviewed
- 通知 orchestrator: Discover 完成，建议进入 Define

## 常见问题与处理

| 情况 | 处理方式 |
|------|---------|
| 用户提供的信息太少 | 产品策略 Agent 通过提问补充 |
| 用户坚持讨论技术 | 引导: "技术选型会在 Design 阶段讨论，现在先聚焦业务目标" |
| 候选方案都不满意 | 让用户描述理想方案，再由 Agent 评估 |
```

- [ ] **Step 3: 创建 define SKILL.md**

Create `superspec/skills/phases/define/SKILL.md`:

```markdown
---
name: superspec:phase-define
description: "Use when Discover is complete and confirmed, to formalize requirements into a structured specification"
---

# Define — 需求规格化

<HARD-GATE>
不允许在 Define 阶段讨论技术选型。需求必须保持技术无关。如果需要提及技术约束，仅作为非功能需求记录，不做具体选型。
</HARD-GATE>

## 前置条件

- `docs/specs/{project-id}/discover.md` 已存在
- `.status.md` 中 user_confirmed = true
- current_phase 为 Discover Reviewed 或由 orchestrator 允许直接进入

## 检查清单

1. 读取 Discover 文档和 Constitution
2. 派发产品策略 Agent（主导）
3. 合并产出，生成 Spec 文档
4. 派发文档治理 Agent 校验格式
5. 保存文档到 docs/specs/{project-id}/spec.md
6. 更新 .status.md
7. 触发 gate-review-spec 门禁
8. 根据 review 结论: PASS → 通知 orchestrator / REVISE → 回退修改

## Agent 调度

- **主导**: `superspec:agent-product-strategist`
  - 任务: 将 Discover 中的需求转化为用户故事、验收标准、功能需求
  - 模板: `templates/spec-template.md`
- **校验**: `superspec:agent-doc-governance`
  - 任务: 校验 Spec 文档格式合规

## 输入

- `docs/specs/{project-id}/discover.md`
- `docs/specs/{project-id}/constitution.md`

## 输出

- `docs/specs/{project-id}/spec.md`
- `docs/specs/{project-id}/reviews/review-spec-r{n}.md`（门禁产出）

## 流程详述

### 1. 需求提取

派发产品策略 Agent，传入 Discover 文档，要求:
- 从每个业务目标中提取用户故事
- 每个用户故事包含 Given/When/Then 验收场景
- 标注优先级 P1/P2/P3
- 识别功能需求（FR）和非功能需求（NFR）
- 标注 Agent 参与点、自动化程度、人机协同边界
- 用 [NEEDS CLARIFICATION] 标记歧义项

### 2. 文档生成

- 引用 `templates/spec-template.md` 生成 Spec 文档
- 派发文档治理 Agent 校验
- 保存到 `docs/specs/{project-id}/spec.md`

### 3. 门禁触发

- 更新 `.status.md`: current_phase = In Define
- 调用 `superspec:gate-review-spec`
- 门禁派发质量评审 Agent 执行检查
- 报告保存到 `docs/specs/{project-id}/reviews/review-spec-r{n}.md`

### 4. 处理 Review 结论

| 结论 | 处理 |
|------|------|
| PASS | 更新 .status.md → Spec Reviewed，通知 orchestrator 进入 Design |
| PASS_WITH_NOTES | 同 PASS，但备注跟进项 |
| REVISE | 回退: 重新派发产品策略 Agent 修改 Spec，增加 review 轮次 |
| BLOCKED | 暂停流程，通知用户 |

## 常见问题与处理

| 情况 | 处理方式 |
|------|---------|
| Discover 文档中信息不足 | 回退到 Discover 补充 |
| 用户故事过于粗粒度 | 拆分为多个独立可测的用户故事 |
| 验收标准无法量化 | 用 [NEEDS CLARIFICATION] 标记，不要自行假设 |
```

- [ ] **Step 4: Commit**

```bash
git add skills/phases/discover/ skills/phases/define/
git commit -m "feat: add discover and define phase skills"
```

---

### Task 10: 阶段 Skill — Design + Deliver

**Files:**
- Create: `superspec/skills/phases/design/SKILL.md`
- Create: `superspec/skills/phases/deliver/SKILL.md`

- [ ] **Step 1: 创建目录**

```bash
cd /Volumes/macpro_data/Development/superspec
mkdir -p skills/phases/{design,deliver}
```

- [ ] **Step 2: 创建 design SKILL.md**

Create `superspec/skills/phases/design/SKILL.md`:

```markdown
---
name: superspec:phase-design
description: "Use when Spec has passed review and technical design is needed before task breakdown"
---

# Design — 技术方案设计

## 前置条件

- `docs/specs/{project-id}/spec.md` 已存在
- review-spec 结论为 PASS 或 PASS_WITH_NOTES
- current_phase 为 Spec Reviewed

## 检查清单

1. 读取 Spec 文档、Review 意见和 Constitution
2. 派发方案架构 Agent（主导）
3. 派发项目规划 Agent（辅助 — 确认可拆解性）
4. 合并产出，生成 Design 文档
5. 派发文档治理 Agent 校验格式
6. 保存文档到 docs/specs/{project-id}/design.md
7. 更新 .status.md
8. 触发 gate-review-design 门禁
9. 根据 review 结论处理

## Agent 调度

- **主导**: `superspec:agent-solution-architect`
  - 任务: 生成技术设计方案，包含架构、模块、Agent 分工、接口、数据模型
  - 模板: `templates/design-template.md`
- **辅助**: `superspec:agent-project-planner`
  - 任务: 审查设计的可拆解性，反馈任务粒度建议
- **校验**: `superspec:agent-doc-governance`

## 输入

- `docs/specs/{project-id}/spec.md`
- `docs/specs/{project-id}/reviews/review-spec-r{n}.md`（如有 PASS_WITH_NOTES）
- `docs/specs/{project-id}/constitution.md`

## 输出

- `docs/specs/{project-id}/design.md`
- `docs/specs/{project-id}/reviews/review-design-r{n}.md`

## 流程详述

### 1. 方案设计

派发方案架构 Agent，传入 Spec 文档，要求:
- 逐项映射 Spec 中的 FR 到 Design 模块
- 选择架构风格并说明理由
- 拆分模块，定义清晰的边界和接口
- 设计 Agent 分工（每个 Agent 的输入/输出/决策权限/交互）
- 定义数据模型和接口契约
- 识别风险和替代方案
- 用 YAGNI 原则审视

### 2. 可拆解性检查

派发项目规划 Agent，传入 Design 初稿:
- 评估每个模块是否可以拆解为 2-30 分钟的任务
- 反馈过大或过于耦合的模块

### 3. 文档生成与门禁

同 Define 阶段的流程: 校验 → 保存 → 触发门禁 → 处理结论

## 常见问题与处理

| 情况 | 处理方式 |
|------|---------|
| Spec 需求有歧义 | 标记并回退到 Define 澄清 |
| 设计过于复杂 | 方案架构 Agent 用 YAGNI 简化 |
| 无法确定技术选型 | 列出候选方案及 trade-off，让用户决定 |
```

- [ ] **Step 3: 创建 deliver SKILL.md**

Create `superspec/skills/phases/deliver/SKILL.md`:

```markdown
---
name: superspec:phase-deliver
description: "Use when Design has passed review, to break down into tasks and execute implementation"
---

# Deliver — 任务拆解与执行

## 前置条件

- `docs/specs/{project-id}/design.md` 已存在
- review-design 结论为 PASS 或 PASS_WITH_NOTES
- current_phase 为 Design Reviewed

## 检查清单

1. 读取 Design 文档、Spec 文档和 Constitution
2. 派发项目规划 Agent（任务拆解）
3. 生成 Tasks 文档
4. 派发文档治理 Agent 校验
5. 保存 Tasks 文档
6. 按序派发实施执行 Agent（逐任务执行）
7. 每个任务完成后更新 tasks.md 状态
8. 全部完成后触发 gate-review-delivery 门禁
9. 根据 review 结论处理

## Agent 调度

### 拆解阶段
- **主导**: `superspec:agent-project-planner`
  - 任务: 将 Design 拆解为有序任务清单
  - 模板: `templates/tasks-template.md`

### 执行阶段
- **主导**: `superspec:agent-executor`
  - 任务: 按 tasks.md 逐项执行
  - 执行模式: 支持子代理驱动开发（SDD）— 每个任务派发独立子代理

### 全流程
- **校验**: `superspec:agent-doc-governance`
- **看板**: `superspec:agent-dashboard`（按需派发，汇总进度）

## 输入

- `docs/specs/{project-id}/design.md`
- `docs/specs/{project-id}/spec.md`
- `docs/specs/{project-id}/constitution.md`

## 输出

- `docs/specs/{project-id}/tasks.md`
- 实现产出（代码/文档/配置）
- `docs/specs/{project-id}/reviews/review-delivery-r{n}.md`

## 流程详述

### 1. 任务拆解

派发项目规划 Agent:
- 按 Design 模块拆解，遵循: Setup → Foundation → 按用户故事分组 → Polish
- 每个任务: ID、描述、责任 Agent、前置依赖、并行标记、输出、验收条件
- 保存到 `docs/specs/{project-id}/tasks.md`

### 2. 任务执行

对 tasks.md 中的每个任务:
1. 检查前置依赖是否已满足
2. 派发实施执行 Agent，传入:
   - 任务详情
   - Design 和 Spec（参考）
   - Constitution（约束）
3. Agent 执行任务，产出交付物
4. Agent 自检并提交实现说明
5. 更新 tasks.md 中该任务状态

对于标记 [P] 的无依赖任务，可并行派发多个执行 Agent。

### 3. 进度看板

在执行过程中按需派发 dashboard Agent 生成进度汇总。

### 4. 完成与门禁

全部任务完成后:
- 更新 .status.md
- 触发 gate-review-delivery 门禁
- 处理 review 结论

## 常见问题与处理

| 情况 | 处理方式 |
|------|---------|
| 执行 Agent 报告 BLOCKED | 记录阻塞原因，尝试调整任务顺序或升级 |
| 任务实现与 Design 有偏差 | 记录偏差，在 review-delivery 中标注 |
| 执行 Agent 运行时错误 | 记录到 .status.md Open Issues，通知用户 |
```

- [ ] **Step 4: Commit**

```bash
git add skills/phases/design/ skills/phases/deliver/
git commit -m "feat: add design and deliver phase skills"
```

---

### Task 11: 阶段 Skill — Verify + Reflect

**Files:**
- Create: `superspec/skills/phases/verify/SKILL.md`
- Create: `superspec/skills/phases/reflect/SKILL.md`

- [ ] **Step 1: 创建目录**

```bash
cd /Volumes/macpro_data/Development/superspec
mkdir -p skills/phases/{verify,reflect}
```

- [ ] **Step 2: 创建 verify SKILL.md**

Create `superspec/skills/phases/verify/SKILL.md`:

```markdown
---
name: superspec:phase-verify
description: "Use when Delivery review has passed, to perform deep functional verification and acceptance testing"
---

# Verify — 评审与验收

## 前置条件

- `docs/specs/{project-id}/tasks.md` 中所有任务状态为已完成
- review-delivery 结论为 PASS 或 PASS_WITH_NOTES
- current_phase 为 Delivery Reviewed

## 检查清单

1. 收集所有阶段产出物
2. 派发质量评审 Agent（主导 — 端到端验收）
3. 派发产品策略 Agent（辅助 — 业务验收）
4. 派发方案架构 Agent（辅助 — 技术验收）
5. 合并验收意见，生成 Verify 报告
6. 保存报告
7. 根据结论处理

## Agent 调度

- **主导**: `superspec:agent-quality-reviewer`
  - 任务: 端到端一致性检查 + 验收标准逐项核对
  - 模板: `templates/verify-report-template.md`
- **辅助**: `superspec:agent-product-strategist`
  - 任务: 从业务角度验收，检查需求意图是否被正确实现
- **辅助**: `superspec:agent-solution-architect`
  - 任务: 从技术角度验收，检查架构决策是否被遵守
- **看板**: `superspec:agent-dashboard`（按需，汇总验收结果）

## 输入

- `docs/specs/{project-id}/` 下所有文档
- 实现产出物

## 输出

- 验收报告（使用 verify-report-template.md）

## 流程详述

### 1. 端到端一致性检查

派发质量评审 Agent:
- Spec → Design 一致性: 每个 FR 都有对应设计
- Design → 实现一致性: 每个设计模块都有对应实现
- 没有超范围功能

### 2. 业务验收

派发产品策略 Agent:
- 用户故事是否被正确理解
- 验收场景是否满足
- 人机协同边界是否正确

### 3. 技术验收

派发方案架构 Agent:
- 架构决策是否被遵守
- 接口契约是否正确
- 异常处理是否到位

### 4. 汇总与结论

- 合并三方意见
- 生成验收报告
- 结论: PASS → 进入 Reflect / REVISE → 回退到 Deliver / BLOCKED → 通知用户

## 常见问题与处理

| 情况 | 处理方式 |
|------|---------|
| 发现 Spec 本身有问题 | 记录，但不在 Verify 修改 Spec，在 Reflect 中记录为改进项 |
| 部分验收标准无法自动验证 | 标注为"需人工验证"，列出验证步骤 |
```

- [ ] **Step 3: 创建 reflect SKILL.md**

Create `superspec/skills/phases/reflect/SKILL.md`:

```markdown
---
name: superspec:phase-reflect
description: "Use when verification has passed, to conduct project retrospective and capture reusable knowledge"
---

# Reflect — 复盘与知识沉淀

## 前置条件

- Verify 验收结论为 PASS
- current_phase 为 Verified

## 检查清单

1. 读取所有阶段文档和 .status.md
2. 派发运营复盘 Agent（主导）
3. 派发知识库 Agent（辅助 — 归档资产）
4. 生成复盘文档
5. 派发文档治理 Agent 校验
6. 保存复盘文档
7. 更新 .status.md → Done
8. 通知 orchestrator 项目完成

## Agent 调度

- **主导**: `superspec:agent-retrospector`
  - 任务: 回顾全流程，分析偏差，提炼资产
  - 模板: `templates/retrospective-template.md`
- **辅助**: `superspec:agent-knowledge-base`
  - 任务: 归档可复用资产
- **校验**: `superspec:agent-doc-governance`

## 输入

- `docs/specs/{project-id}/` 下所有文档
- `.status.md` 的 Phase History

## 输出

- `docs/specs/{project-id}/retrospective.md`

## 流程详述

### 1. 数据收集

从 .status.md 提取:
- 每阶段进入/完成时间 → 计算耗时
- Review 轮次 → 识别反复修改的阶段
- Open Issues → 未解决的问题

### 2. 复盘分析

派发运营复盘 Agent:
- 对比 Discover 中的目标 vs Verify 的结论
- 分析每个偏差的根因
- 分类: 流程问题 / Agent 协作问题 / 模板问题 / 外部因素
- 识别可沉淀资产

### 3. 知识归档

派发知识库 Agent:
- 接收可复用资产清单
- 归档到知识库

### 4. 完成

- 保存复盘文档
- 更新 .status.md: current_phase = Done
- 通知 orchestrator: 项目完成

## 常见问题与处理

| 情况 | 处理方式 |
|------|---------|
| 没有明显偏差 | 仍要做复盘，分析成功因素 |
| 改进建议涉及模板修改 | 记录建议，不在本项目中修改模板（需人工确认后在后续项目应用） |
```

- [ ] **Step 4: Commit**

```bash
git add skills/phases/verify/ skills/phases/reflect/
git commit -m "feat: add verify and reflect phase skills"
```

---

### Task 12: 编排 Skill — Orchestrate

**Files:**
- Create: `superspec/skills/workflow/orchestrate/SKILL.md`

- [ ] **Step 1: 创建目录**

```bash
cd /Volumes/macpro_data/Development/superspec
mkdir -p skills/workflow/orchestrate
```

- [ ] **Step 2: 创建 orchestrate SKILL.md**

Create `superspec/skills/workflow/orchestrate/SKILL.md`:

```markdown
---
name: superspec:workflow-orchestrate
description: "Use when needing to check project status, advance to next phase, handle escalations, or manage the project lifecycle state machine"
---

# Orchestrate — 项目生命周期编排

## 概述

Orchestrate 是 SuperSpec 框架的「大脑」。它管理项目的状态机，决定阶段流转，处理升级和回退。所有阶段间的流转必须经过 orchestrate。

## 触发场景

1. 用户执行 `/orchestrate` 命令 → 查看当前状态并自动推进
2. 阶段 Skill 完成后通知 → 决定下一步
3. 门禁 Skill 产出 review 结论 → 处理流转

## 状态机

```
Draft → In Discover → Discover Reviewed
  → In Define → Spec Reviewed
    → In Design → Design Reviewed
      → In Delivery → Delivery Reviewed
        → In Verification → Verified
          → In Retrospective → Done

特殊状态: Rejected, On Hold（任意阶段可进入）
```

## 流转规则

### Rule 1: 入口判断

当用户发起新项目或 `/orchestrate` 无活跃项目时:

| 输入类型 | 判断标准 | 入口阶段 | 确认要求 |
|---------|---------|---------|---------|
| 模糊想法 | 无结构化文档 | Discover | 无 |
| 结构化需求 | 已有类似 Spec 的文档 | Define | orchestrator 确认 |
| 已有设计方案 | 已有类似 Design 的文档 | Design | 用户 + orchestrator 双重确认 |

### Rule 2: 前进条件

| 流转 | 条件 |
|------|------|
| Discover → Define | discover.md 已生成 + user_confirmed = true |
| Define → Design | review-spec 结论 PASS 或 PASS_WITH_NOTES |
| Design → Deliver | review-design 结论 PASS 或 PASS_WITH_NOTES |
| Deliver → Verify | review-delivery 结论 PASS 或 PASS_WITH_NOTES |
| Verify → Reflect | 验收结论 PASS |
| Reflect → Done | retrospective.md 已生成 |

### Rule 3: 回退条件

| 结论 | 处理 |
|------|------|
| REVISE（第 1 轮） | 回退到对应阶段，记录轮次 |
| REVISE（连续第 2 轮） | 升级: 拉回上一阶段 / 联合复核 / 人工介入 |
| REVISE（第 3 轮） | 强制人工介入，暂停流程 |
| BLOCKED | 暂停流程，通知用户 |

### Rule 4: 强制规则

- <HARD-GATE> 门禁不可跳过 </HARD-GATE>
- 项目结束必须进入 Reflect（可配置为可选）
- 每次阶段完成必须通知 orchestrator

## 执行流程

### 当用户执行 `/orchestrate` 时:

1. 扫描 `docs/specs/` 查找所有项目
2. 如果无活跃项目 → 列出所有项目及状态，提示用户选择或新建
3. 如果有活跃项目 → 读取 `.status.md`:
   - 如果有未完成的阶段 → 提示继续
   - 如果当前阶段已完成但未 review → 触发对应门禁
   - 如果 review 通过 → 推进到下一阶段（调用对应的 phase skill）
   - 如果 review 未通过 → 显示问题，提示修改

### 当阶段 Skill 通知完成时:

1. 读取 `.status.md`
2. 检查前进条件
3. 如果需要门禁 → 触发门禁 skill
4. 如果门禁通过 → 更新状态，触发下一阶段 skill
5. 如果门禁未通过 → 回退处理

### 状态更新

每次流转后更新 `.status.md`:
- `current_phase`: 新阶段
- `last_updated`: 当前日期
- `Phase History`: 新增记录
- `Open Issues`: 如有新问题

## 项目列表视图

当存在多个项目时，展示:

```
## SuperSpec 项目列表

| # | 项目 | 当前阶段 | 最后更新 | 状态 |
|---|------|---------|---------|------|
| 001 | {name} | In Design | 2026-03-24 | 活跃 |
| 002 | {name} | Done | 2026-03-20 | 完成 |
```

## 错误处理

| 场景 | 处理方式 |
|------|---------|
| .status.md 不存在或损坏 | 提示用户，尝试从已有文档重建状态 |
| 子代理运行时错误 | 记录到 Open Issues，通知用户决策 |
| 多项目并行 | 按 project-id 隔离，每个项目独立状态 |
```

- [ ] **Step 3: Commit**

```bash
git add skills/workflow/
git commit -m "feat: add orchestrate workflow skill (state machine + flow rules)"
```

---

### Task 13: 命令入口

**Files:**
- Create: `superspec/commands/discover.md`
- Create: `superspec/commands/define.md`
- Create: `superspec/commands/design.md`
- Create: `superspec/commands/deliver.md`
- Create: `superspec/commands/verify.md`
- Create: `superspec/commands/reflect.md`
- Create: `superspec/commands/orchestrate.md`

- [ ] **Step 1: 创建 commands 目录**

```bash
mkdir -p /Volumes/macpro_data/Development/superspec/commands
```

- [ ] **Step 2: 创建所有 command 文件**

Create `superspec/commands/discover.md`:

```markdown
---
name: discover
description: "启动业务澄清阶段 — 定义问题和方向"
---

执行 `superspec:phase-discover` skill。

如果当前项目已有 discover 文档，提示用户选择:
1. 在现有基础上继续
2. 重新开始

如果没有活跃项目上下文，先让用户提供项目名称和初始描述。
```

Create `superspec/commands/define.md`:

```markdown
---
name: define
description: "将 Discover 产出转化为结构化需求规格"
---

执行 `superspec:phase-define` skill。

前置条件: Discover 阶段已完成且用户已确认方向。如果不满足，提示用户先执行 `/discover`。
```

Create `superspec/commands/design.md`:

```markdown
---
name: design
description: "基于 Spec 生成技术设计方案"
---

执行 `superspec:phase-design` skill。

前置条件: Spec Review 已通过。如果不满足，提示用户先完成 Define 阶段。
```

Create `superspec/commands/deliver.md`:

```markdown
---
name: deliver
description: "将 Design 拆解为任务并执行实现"
---

执行 `superspec:phase-deliver` skill。

前置条件: Design Review 已通过。如果不满足，提示用户先完成 Design 阶段。
```

Create `superspec/commands/verify.md`:

```markdown
---
name: verify
description: "对交付物进行功能正确性深度验收"
---

执行 `superspec:phase-verify` skill。

前置条件: Delivery Review 已通过。如果不满足，提示用户先完成 Deliver 阶段。
```

Create `superspec/commands/reflect.md`:

```markdown
---
name: reflect
description: "项目复盘与知识沉淀"
---

执行 `superspec:phase-reflect` skill。

前置条件: Verify 验收已通过。如果不满足，提示用户先完成 Verify 阶段。
```

Create `superspec/commands/orchestrate.md`:

```markdown
---
name: orchestrate
description: "查看项目状态，自动推进到下一阶段"
---

执行 `superspec:workflow-orchestrate` skill。

读取当前项目的 .status.md，判断:
1. 如果有未完成的阶段 → 提示继续
2. 如果当前阶段已完成但未 review → 触发对应门禁
3. 如果 review 通过 → 推进到下一阶段
4. 如果无活跃项目 → 列出所有项目及状态
```

- [ ] **Step 3: Commit**

```bash
git add commands/
git commit -m "feat: add all 7 command entry points"
```

---

### Task 14: 初始化 Git 仓库 + 最终验证

**Files:**
- Verify: all 40 files exist

- [ ] **Step 1: 初始化 Git 仓库（如果尚未初始化）**

```bash
cd /Volumes/macpro_data/Development/superspec
git init
```

- [ ] **Step 2: 验证文件完整性**

```bash
find /Volumes/macpro_data/Development/superspec -type f -not -path '*/.git/*' | sort | wc -l
```

Expected: 40 files (2 plugin + 1 hooks + 10 templates + 10 agent skills + 3 gate skills + 6 phase skills + 1 orchestrate skill + 7 commands)

- [ ] **Step 3: 验证目录结构**

```bash
find /Volumes/macpro_data/Development/superspec -type f -not -path '*/.git/*' -not -path '*/docs/superpowers/*' | sort
```

Expected output matches spec section 3 directory structure.

- [ ] **Step 4: 创建初始 commit（如果使用全新 git init）**

```bash
git add -A
git commit -m "feat: SuperSpec v1.0 — spec-driven multi-agent workflow framework

6-phase pipeline: Discover → Define → Design → Deliver → Verify → Reflect
10 agent role skills, 3 review gate skills, 1 orchestrate skill
10 document templates, 7 slash commands
Claude Code plugin packaging"
```

---

## 任务依赖图

```
Task 1 (plugin scaffold)
  ↓
Task 2-4 (templates) ← 可并行
  ↓
Task 5-7 (agent skills) ← 可并行
  ↓
Task 8 (gate skills) ← 依赖 agent skills（引用 quality-reviewer）
  ↓
Task 9-11 (phase skills) ← 依赖 templates + agents + gates
  ↓
Task 12 (orchestrate) ← 依赖所有 phase skills
  ↓
Task 13 (commands) ← 依赖 phase + orchestrate skills
  ↓
Task 14 (验证 + commit)
```

可并行的任务组:
- **Group A**: Task 2, 3, 4（模板，无相互依赖）
- **Group B**: Task 5, 6, 7（Agent Skills，无相互依赖）
- **Group C**: Task 9, 10, 11（阶段 Skills，无相互依赖但都依赖 Group A + B + Task 8）
