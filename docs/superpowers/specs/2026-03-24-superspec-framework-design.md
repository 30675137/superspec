# SuperSpec 框架设计文档

> 日期: 2026-03-24
> 状态: Reviewed (APPROVED_WITH_NOTES → Fixed)
> 来源: 数字人团队 Spec Kit 改造方案 + Superpowers + GitHub Spec Kit

---

## 1. 定位与目标

**SuperSpec** 是一个 Claude Code 插件，为数字人团队提供「规格驱动的多 Agent 协同工作流」。融合 Superpowers 的 skill 执行引擎和 Spec Kit 的规格模板体系，形成 6 阶段流水线。

### 核心定位

把 Spec Kit 从"单功能开发流程"改造成一套**数字人团队协作操作系统**，让不同 Agent 在 6 个阶段各司其职，输出统一、可审计、可复用。

### 设计决策

| 决策项 | 选择 | 理由 |
|--------|------|------|
| 实现目标 | 独立混合框架 | 取 Superpowers + Spec Kit 精华，不依赖任一上游 |
| 操作者 | 混合人 + Agent | 部分阶段人驱动（Discover、Verify），部分 Agent 驱动（Design、Deliver） |
| 运行平台 | Claude Code 原生 | Skills + Commands + Hooks 作为执行引擎 |
| 交付形式 | Claude Code 插件 | .claude-plugin/ 打包，可安装到任意项目 |
| 阶段范围 | 完整 6 阶段 | Discover/Define/Design/Deliver/Verify/Reflect 全量实现 |
| Agent 角色 | 每角色一个 Skill | 10 个角色独立定义，由阶段 Skill 按需派发 |

---

## 2. 架构分层

```
┌─────────────────────────────────────────────┐
│               用户入口 (commands/)           │
│   /discover /define /design /deliver ...    │
├─────────────────────────────────────────────┤
│            编排层 (skills/workflow/)          │
│   orchestrate → 状态机 → 阶段流转 → 升级    │
├──────────┬──────────┬───────────────────────┤
│ 阶段层    │ 门禁层    │      角色层            │
│ phases/  │ gates/   │      agents/          │
│ 6 skills │ 3 skills │      10 skills        │
├──────────┴──────────┴───────────────────────┤
│              内容层 (templates/)              │
│   discover / spec / design / tasks / ...    │
├─────────────────────────────────────────────┤
│              运行时 (hooks/)                  │
│   session-start → 自动加载编排规则            │
└─────────────────────────────────────────────┘
```

### 层间依赖规则

- 命令层 → 仅触发阶段 Skill
- 阶段 Skill → 派发角色 Skill、调用门禁 Skill、引用模板
- 角色 Skill → 无状态，仅读写文档
- 门禁 Skill → 读取文档，产出 review 报告
- 编排 Skill → 管理 .status.md，决定流转
- 模板 → 纯内容结构，不含流程逻辑

---

## 3. 目录结构

```
superspec/
  .claude-plugin/
    plugin.json                    # 插件元数据、版本
    marketplace.json               # 发布信息

  skills/
    # ── 阶段 Skills ──
    phases/
      discover/SKILL.md            # 业务澄清与问题定义
      define/SKILL.md              # 需求规格化
      design/SKILL.md              # 技术方案设计
      deliver/SKILL.md             # 任务拆解与执行
      verify/SKILL.md              # 评审与验收
      reflect/SKILL.md             # 复盘与知识沉淀

    # ── 角色 Skills ──
    agents/
      product-strategist/SKILL.md  # 产品策略 Agent
      solution-architect/SKILL.md  # 方案架构 Agent
      project-planner/SKILL.md     # 项目规划 Agent
      executor/SKILL.md            # 实施执行 Agent
      quality-reviewer/SKILL.md    # 质量评审 Agent
      retrospector/SKILL.md        # 运营复盘 Agent
      doc-governance/SKILL.md      # 文档治理 Agent
      orchestrator/SKILL.md        # 流程调度 Agent
      knowledge-base/SKILL.md      # 知识库 Agent
      dashboard/SKILL.md           # 数据看板 Agent

    # ── 门禁 Skills ──
    gates/
      review-spec/SKILL.md         # Define → Design 门禁
      review-design/SKILL.md       # Design → Deliver 门禁
      review-delivery/SKILL.md     # Deliver → Verify 门禁

    # ── 编排 Skills ──
    workflow/
      orchestrate/SKILL.md         # 状态机 + 流转规则

  templates/
    discover-template.md
    spec-template.md
    design-template.md
    tasks-template.md
    review-spec-template.md
    review-design-template.md
    review-delivery-template.md
    verify-report-template.md
    retrospective-template.md
    constitution-template.md

  commands/
    discover.md
    define.md
    design.md
    deliver.md
    verify.md
    reflect.md
    orchestrate.md

  hooks/
    hooks.json

  docs/                            # 项目产出目录（使用时生成）
    specs/                         # 所有项目的文档集中在此
```

---

## 4. 六阶段设计

### 4.1 状态机

```
Draft → In Discover → Discover Reviewed
  → In Define → Spec Reviewed
    → In Design → Design Reviewed
      → In Delivery → Delivery Reviewed
        → In Verification → Verified
          → In Retrospective → Done

任意阶段可进入: Rejected / On Hold
任意 Review 不通过: 回退到对应阶段重做
连续 2 轮未通过: 升级（拉回上一阶段 或 联合复核）
```

### Review 结论状态

| 状态 | 含义 | 流转 |
|------|------|------|
| PASS | 通过 | 进入下一阶段 |
| PASS_WITH_NOTES | 有条件通过 | 进入下一阶段，备注跟进 |
| REVISE | 需修改 | 回退当前阶段 |
| BLOCKED | 阻塞 | 升级处理 |

### 4.2 Discover（业务澄清）

- **主导**: 产品策略 Agent
- **辅助**: 方案架构 Agent
- **门禁**: 无强制（可配置）
- **HARD-GATE**: 不允许在 Discover 阶段讨论技术实现细节

**流程**:
1. 读取用户输入（模糊想法、背景材料、现有文档）
2. 以 Superpowers brainstorming 风格逐个提问澄清
3. 提出 2-3 个候选方向，给出推荐
4. 用户确认方向后，引用 discover-template.md 生成文档
5. 保存到 docs/specs/{project-id}/discover.md

**模板核心字段**: 背景与目标、业务问题定义、用户角色与场景、现状与痛点、目标边界、不在范围、关键约束、候选方案、风险与依赖、待确认问题、推荐进入 Define 的方向、**确认签字区**（用户确认方向后由系统填写）

### 4.3 Define（需求规格化）

- **主导**: 产品策略 Agent
- **辅助**: 文档治理 Agent
- **门禁**: review-spec（必须通过才能进入 Design）
- **HARD-GATE**: 不允许在 Define 阶段讨论技术选型（保持技术无关）

**流程**:
1. 读取 Discover 文档作为输入
2. 将模糊需求转化为结构化规格（用户故事、验收标准、Given/When/Then）
3. 引用 spec-template.md 生成 Spec 文档
4. 文档治理 Agent 校验格式合规性
5. 保存到 docs/specs/{project-id}/spec.md
6. 触发 review-spec 门禁

**数字人团队增强字段**: Agent 参与点、自动化程度、人机协同边界、审批/确认点、可观测性要求

### 4.4 Design（技术方案设计）

- **主导**: 方案架构 Agent
- **辅助**: 项目规划 Agent
- **门禁**: review-design（必须通过才能进入 Deliver）

**流程**:
1. 读取 Spec 文档 + Review 意见作为输入
2. 生成技术设计方案（架构、模块、接口、数据模型）
3. 显式设计 Agent 分工（哪个 Agent 负责哪个模块）
4. 引用 design-template.md 生成 Design 文档
5. 保存到 docs/specs/{project-id}/design.md
6. 触发 review-design 门禁

**模板核心字段**: 设计目标、与 Spec 的映射关系、总体架构、模块拆分、Agent 分工设计（每个 Agent 的输入/输出/决策权限/交互）、工作流编排、数据模型、接口与集成点、状态流转、异常处理与兜底、风险点与替代方案、测试策略、上线与回滚

### 4.5 Deliver（任务拆解与执行）

- **主导**: 项目规划 Agent（拆解）→ 实施执行 Agent（执行）
- **辅助**: 文档治理 Agent
- **门禁**: review-delivery（执行完成后触发）

**流程**:
1. 项目规划 Agent 读取 Design 文档，拆解为有序任务列表
2. 引用 tasks-template.md 生成任务清单（里程碑、Sprint、依赖、并行标记）
3. 保存到 docs/specs/{project-id}/tasks.md
4. 实施执行 Agent 按序执行任务
5. 每个任务完成后自检，产出实现说明
6. 全部完成后触发 review-delivery 门禁

**任务清单格式**（兼容飞书多维表格映射）:

| ID | 任务 | 责任Agent | 前置依赖 | 并行标记 | 输出 | 验收条件 |
|---|---|---|---|---|---|---|

**执行模式**: 支持 Superpowers 的子代理驱动开发（SDD）—— 每个任务分派独立子代理，完成后由 spec-reviewer + code-quality-reviewer 双重审查。

### 4.6 Verify（评审与验收）

- **主导**: 质量评审 Agent
- **辅助**: 产品策略 Agent（业务验收）、方案架构 Agent（技术验收）

**流程**:
1. 收集所有阶段产出物
2. 执行一致性检查（实现是否符合 spec 和 design）
3. 执行验收标准逐项核对
4. 生成验收报告
5. 结论: PASS / PASS_WITH_NOTES / REVISE / BLOCKED

**检查清单**: 是否符合 spec 所有验收标准、是否符合 design 架构决策、是否有遗漏功能、是否新增超范围功能、是否具备测试说明和交付说明、人机协同边界是否正确实现

> 注意: Verify 做「功能正确性」深度验收，与 gate-review-delivery 的「交付完整性」检查互补。Verify 会逐项核对验收标准，执行端到端一致性审查。

### 4.7 Reflect（复盘与沉淀）

- **主导**: 运营复盘 Agent
- **辅助**: 知识库 Agent

**流程**:
1. 回顾项目全流程（目标 vs 实际结果）
2. 识别偏差和根因
3. 提炼可复用资产（模板改进、模式、决策记录）
4. 知识库 Agent 将资产归档
5. 引用 retrospective-template.md 生成复盘文档
6. 保存到 docs/retrospectives/{project-id}/retrospective.md

---

## 5. Agent 角色设计

### 5.1 角色总览

#### 第一层：核心业务 Agent

| # | 角色 | Skill 名 | 主导阶段 | 核心职责 |
|---|------|----------|----------|----------|
| 1 | 产品策略 Agent | product-strategist | Discover, Define | 目标澄清、需求归纳、用户场景、价值判断、优先级排序 |
| 2 | 方案架构 Agent | solution-architect | Design | 系统设计、模块划分、边界定义、风险评估、技术取舍 |
| 3 | 项目规划 Agent | project-planner | Deliver（拆解） | 任务拆解、里程碑、Sprint 设计、依赖识别、资源排期 |
| 4 | 实施执行 Agent | executor | Deliver（执行） | 按任务落地、产出文档/代码/配置、提交实现说明、自检 |
| 5 | 质量评审 Agent | quality-reviewer | Verify + 各门禁 | spec/design/delivery review、质量门禁、验收建议 |
| 6 | 运营复盘 Agent | retrospector | Reflect | 复盘、数据回看、模板沉淀、知识库更新 |

#### 第二层：平台支撑 Agent

| # | 角色 | Skill 名 | 作用范围 | 核心职责 |
|---|------|----------|----------|----------|
| 7 | 文档治理 Agent | doc-governance | 全流程 | 文档命名、模板合规、版本规范、输出结构检查 |
| 8 | 流程调度 Agent | orchestrator | 全流程 | 决定下一步、判断 review 是否通过、驱动 handoff |
| 9 | 知识库 Agent | knowledge-base | 全流程 | 查历史方案/规范/决策、做复用建议 |
| 10 | 数据看板 Agent | dashboard | 全流程 | 汇总任务状态、输出过程指标、识别阻塞 |

> **dashboard Agent 补充说明**: 触发时机 — 由 orchestrator 在 Deliver 和 Verify 阶段按需派发。数据来源 — 读取 tasks.md 中的任务状态 + .status.md 中的阶段历史。输出格式 — Markdown 汇总表（任务完成率、阻塞项、阶段耗时）。当前版本为轻量实现，后续可对接飞书多维表格。

### 5.2 协作矩阵

```
           Discover  Define  Design  Deliver  Verify  Reflect
策略Agent    ●主导    ●主导                      ○辅助
架构Agent    ○辅助            ●主导             ○辅助
规划Agent                    ○辅助   ●主导(拆)
执行Agent                            ●主导(做)
评审Agent                                     ●主导
复盘Agent                                              ●主导
──────────────────────────────────────────────────────────────
治理Agent    ○校验    ○校验    ○校验   ○校验    ○校验   ○校验
调度Agent    ○编排    ○编排    ○编排   ○编排    ○编排   ○编排
知识Agent    ○查询    ○查询    ○查询   ○查询    ○查询   ○归档
看板Agent                            ○追踪    ○汇总   ○回看
```

### 5.3 调度机制

阶段 Skill 通过子代理派发调度角色 Agent。每个角色 Skill 被派发时收到:
- **上下文**: 当前项目的已有文档
- **任务指令**: 本次需要做什么
- **输出要求**: 引用哪个 template、保存到哪里
- **约束**: 决策权限边界

### 5.4 关键约束

1. **角色 Skill 无状态** — 每次派发都是全新子代理
2. **角色之间不直接通信** — 通过阶段 Skill 协调，文档是唯一共享介质
3. **平台 Agent 被动触发** — 由阶段 Skill 按需派发
4. **orchestrator 是唯一的流转决策者**

---

## 6. 门禁系统

### 6.1 gate-review-spec（Define → Design）

**审查输入**: discover.md + spec.md

**检查清单**:
- 目标是否从 Discover 文档可追溯
- 需求是否可验证（有 Given/When/Then）
- 范围边界是否明确（有"不在范围"）
- 是否存在歧义（标记了 [NEEDS CLARIFICATION]）
- 验收标准是否完整且可测
- 人机协同边界是否明确
- Agent 参与点是否标注

### 6.2 gate-review-design（Design → Deliver）

**审查输入**: spec.md + design.md

**检查清单**:
- 设计是否覆盖 spec 中所有功能需求
- 是否有过度设计（YAGNI 检查）
- Agent 分工是否合理（无职责重叠、无遗漏）
- 数据模型与接口是否明确
- 异常处理与回退是否考虑
- 是否可拆解为可执行任务
- 是否可测试、可上线

### 6.3 gate-review-delivery（Deliver → Verify）

**定位**: 完整性门禁 — 检查交付物是否齐全、任务是否全部完成（不做深度正确性验证，那是 Verify 阶段的职责）

**审查输入**: spec.md + design.md + tasks.md + 实现产出

**检查清单**:
- 所有任务是否标记为已完成
- 每个任务是否有实现说明
- 交付物清单是否齐全（文档/代码/配置）
- 是否具备测试说明
- 是否具备交付/上线/回滚要点

> 注意: gate-review-delivery 做「交付完整性」检查，Verify 阶段做「功能正确性」验收。两者互补，不重叠。

### 6.4 升级机制

- 第 1 轮 REVISE: 回退当前阶段修改，提供具体修改建议
- 第 2 轮 REVISE: 升级处理（拉回上一阶段 / 联合复核 / 人工介入）
- 第 3 轮 REVISE: 强制人工介入，暂停流程

---

## 7. 编排引擎

### 7.1 流转规则

**Rule 1 - 入口判断**:
- 模糊想法 → 必须从 Discover 开始
- 结构化需求 → 可从 Define 开始（需 orchestrator 确认）
- 已有设计方案 → 可从 Design 开始（需双重确认）

**Rule 2 - 前进条件**:
- Discover → Define: Discover 文档已生成，且用户确认方向（确认记录在 .status.md 的 user_confirmed 字段和 Discover 文档末尾的「确认签字区」）
- Define → Design: review-spec 结论为 PASS 或 PASS_WITH_NOTES
- Design → Deliver: review-design 结论为 PASS 或 PASS_WITH_NOTES
- Deliver → Verify: review-delivery 结论为 PASS 或 PASS_WITH_NOTES
- Verify → Reflect: 验收结论为 PASS
- Reflect → Done: 复盘文档已生成

**Rule 3 - 回退条件**:
- REVISE → 回退到对应阶段
- 连续 2 轮 REVISE → 触发升级机制
- BLOCKED → 暂停流程，通知用户

**Rule 4 - 强制规则**:
- 不允许跳过门禁（HARD-GATE）
- 项目结束必须进入 Reflect（可配置为可选）

### 7.2 项目状态文件

```markdown
# docs/specs/{project-id}/.status.md

## Project Status
- id: {project-id}
- name: {项目名}
- current_phase: {当前阶段}
- created: {创建日期}
- last_updated: {更新日期}
- user_confirmed: {true/false，Discover 方向确认}

## Phase History
| 阶段 | 进入时间 | 完成时间 | Review 结论 | 轮次 |
|------|---------|---------|------------|------|

## Open Issues
## Decisions Log
```

---

## 8. Skill 内部规范

### 8.1 阶段 Skill 标准结构

```yaml
---
name: superspec:phase-{name}
description: "Use when {触发条件}"
---
```

包含: HARD-GATE、前置条件、检查清单、Agent 调度、输入、输出、流程详述、常见问题与处理

### 8.2 角色 Skill 标准结构

```yaml
---
name: superspec:agent-{role}
description: "当阶段 Skill 需要 {角色职责} 时派发此 Agent"
---
```

包含: 身份定义、决策权限（可以/不可以）、输入契约、输出契约、工作方式、协作规则、反模式

### 8.3 门禁 Skill 标准结构

```yaml
---
name: superspec:gate-{type}
description: "在 {from} 完成后触发，决定是否可进入 {to}"
---
```

包含: 审查输入、检查清单、判定规则、升级规则、输出格式

---

## 9. 跨 Skill 通信协议

### 9.1 文档即接口

所有 Skill 间的信息传递通过文档完成。文档是唯一的共享状态。

### 9.2 子代理派发协议

标准化上下文包: 角色、项目上下文、已有文档、本次任务、输出要求、约束

### 9.3 orchestrator 通知协议

阶段完成报告: 项目 ID、阶段、状态、产出路径、建议下一步、备注

### 9.4 Constitution（项目宪法）

`constitution-template.md` 用于在项目初始化时（首次 `/discover` 或 `/orchestrate`）生成项目级治理原则文件 `docs/specs/{project-id}/constitution.md`。所有阶段 Skill 在执行时读取 constitution 作为顶层约束。

Constitution 定义:
- 不可违反的质量标准
- 代码/文档规范
- Agent 行为底线
- 审批权限规则

### 9.5 错误处理

| 场景 | 处理方式 |
|------|---------|
| 子代理运行时错误（非 REVISE） | 阶段 Skill 捕获错误，记录到 .status.md 的 Open Issues，通知用户决策 |
| 多项目并行 | 每个项目独立的 .status.md，orchestrator 按 project-id 隔离上下文 |
| 模板版本升级 | 已有项目使用创建时的模板版本，新项目使用最新版本；不做自动迁移 |

---

## 10. 文件清单

| 类别 | 数量 | 文件 |
|------|------|------|
| 阶段 Skill | 6 | phases/{discover,define,design,deliver,verify,reflect}/SKILL.md |
| 角色 Skill | 10 | agents/{10个角色}/SKILL.md |
| 门禁 Skill | 3 | gates/{review-spec,review-design,review-delivery}/SKILL.md |
| 编排 Skill | 1 | workflow/orchestrate/SKILL.md |
| 模板 | 10 | templates/*.md |
| 命令 | 7 | commands/*.md |
| Hooks | 1 | hooks/hooks.json |
| 插件配置 | 2 | .claude-plugin/{plugin,marketplace}.json |
| **合计** | **40** | |

---

## 11. 项目产出目录约定

```
docs/specs/{project-id}/           # 如 001-digital-employee-platform
  .status.md                       # 项目状态
  constitution.md                  # 项目宪法（治理原则）
  discover.md                      # Discover 阶段产出
  spec.md                          # Define 阶段产出
  design.md                        # Design 阶段产出
  tasks.md                         # Deliver 阶段产出
  reviews/
    review-spec-r{n}.md            # 各轮 review
    review-design-r{n}.md
    review-delivery-r{n}.md
  retrospective.md                 # Reflect 阶段产出
```

project-id 格式: `{三位数字}-{kebab-case-名称}`
