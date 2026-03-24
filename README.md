# SuperSpec 使用指南

> 规格驱动的多 Agent 协同工作流框架

## 快速开始

### 安装

```bash
# 在你的项目中安装 SuperSpec 插件
claude plugin add /path/to/superspec
```

安装后，启动 Claude Code 会看到：

```
SuperSpec v1.0 已加载。使用 /orchestrate 查看项目状态，或 /discover 开始新项目。
```

### 30 秒上手

```bash
# 1. 有一个新想法？从 Discover 开始
/discover

# 2. 不确定当前进度？让编排引擎告诉你
/orchestrate
```

---

## 核心概念

### 六阶段流水线

每个项目经过 6 个阶段，每个阶段有明确的输入、输出和质量门禁：

```
/discover → /define → /design → /deliver → /verify → /reflect
   │           │          │          │          │         │
   │        门禁审查    门禁审查   门禁审查      │         │
   ▼           ▼          ▼          ▼          ▼         ▼
 业务澄清   需求规格    技术设计   任务执行    验收评审   复盘沉淀
```

| 阶段 | 命令 | 做什么 | 产出 |
|------|------|--------|------|
| Discover | `/discover` | 从模糊想法提炼出明确方向 | discover.md |
| Define | `/define` | 将方向转化为结构化需求规格 | spec.md |
| Design | `/design` | 生成技术设计方案和 Agent 分工 | design.md |
| Deliver | `/deliver` | 拆解任务并执行实现 | tasks.md + 实现产出 |
| Verify | `/verify` | 端到端验收 | verify-report |
| Reflect | `/reflect` | 项目复盘与知识沉淀 | retrospective.md |

### 门禁机制

阶段之间有自动质量门禁，必须通过才能进入下一阶段：

- **review-spec**：Define → Design（需求是否可验证、无歧义）
- **review-design**：Design → Deliver（设计是否覆盖需求、无过度设计）
- **review-delivery**：Deliver → Verify（交付物是否齐全）

门禁结论：
- `PASS` — 通过，自动进入下一阶段
- `PASS_WITH_NOTES` — 有条件通过，备注跟进
- `REVISE` — 需修改，回退当前阶段
- `BLOCKED` — 阻塞，需人工介入

### 10 个 Agent 角色

SuperSpec 会根据阶段自动调度合适的 Agent：

| 角色 | 主导阶段 | 职责 |
|------|---------|------|
| 产品策略 Agent | Discover, Define | 目标澄清、需求归纳、价值判断 |
| 方案架构 Agent | Design | 系统设计、模块划分、技术取舍 |
| 项目规划 Agent | Deliver（拆解） | 任务拆解、里程碑、依赖识别 |
| 实施执行 Agent | Deliver（执行） | 按任务落地实现 |
| 质量评审 Agent | Verify + 门禁 | 质量检查、验收评审 |
| 运营复盘 Agent | Reflect | 复盘分析、知识沉淀 |
| 文档治理 Agent | 全流程 | 格式校验、命名规范 |
| 流程调度 Agent | 全流程 | 状态机管理、阶段流转 |
| 知识库 Agent | 全流程 | 历史查询、复用建议 |
| 数据看板 Agent | Deliver, Verify | 进度汇总、阻塞识别 |

你不需要手动调度这些 Agent — 阶段 Skill 会自动派发。

---

## 使用场景

### 场景 1：从零开始一个新项目

```bash
# Step 1: 告诉 SuperSpec 你的想法
/discover
# Agent 会逐个提问，帮你澄清业务需求
# 最终产出 discover.md，你确认方向

# Step 2: 流程自动推进
/orchestrate
# 编排引擎检测到 Discover 完成，自动推进到 Define
# 或者直接执行：
/define

# Step 3: 依次完成后续阶段
/design      # Spec Review 通过后可执行
/deliver     # Design Review 通过后可执行
/verify      # Delivery Review 通过后可执行
/reflect     # 验收通过后可执行
```

### 场景 2：已有需求文档，跳过 Discover

```bash
# 直接从 Define 开始（需要 orchestrator 确认）
/define
# 提供你已有的需求文档，Agent 会将其转化为标准 Spec
```

### 场景 3：查看项目状态

```bash
/orchestrate
# 显示所有项目列表和当前状态
# 如果有未完成的阶段，自动提示下一步
```

### 场景 4：门禁未通过

```
/define
# ... 生成 spec.md ...
# Spec Review 结论: REVISE
# 系统自动告诉你需要修改什么
# 修改后重新提交，进入第 2 轮 review
# 连续 2 轮未通过 → 系统升级处理
```

---

## 项目文件结构

SuperSpec 会在你的项目中自动创建以下结构：

```
docs/specs/
  001-my-project/                 # 项目目录（自动编号）
    .status.md                    # 项目状态（自动维护）
    constitution.md               # 项目治理原则
    discover.md                   # Discover 产出
    spec.md                       # Define 产出
    design.md                     # Design 产出
    tasks.md                      # Deliver 产出（任务清单）
    reviews/
      review-spec-r1.md           # 各轮审查报告
      review-design-r1.md
      review-delivery-r1.md
    retrospective.md              # Reflect 产出
```

项目 ID 格式：`{三位数字}-{kebab-case-名称}`，如 `001-digital-employee-platform`。

---

## 命令参考

| 命令 | 说明 | 前置条件 |
|------|------|---------|
| `/discover` | 启动业务澄清 | 无 |
| `/define` | 需求规格化 | Discover 完成且已确认 |
| `/design` | 技术方案设计 | Spec Review 通过 |
| `/deliver` | 任务拆解与执行 | Design Review 通过 |
| `/verify` | 评审与验收 | Delivery Review 通过 |
| `/reflect` | 复盘与知识沉淀 | 验收通过 |
| `/orchestrate` | 查看状态 / 自动推进 | 无 |

---

## 状态机一览

```
Draft
  → In Discover → Discover Reviewed
    → In Define ──→ [review-spec] ──→ Spec Reviewed
      → In Design ──→ [review-design] ──→ Design Reviewed
        → In Delivery ──→ [review-delivery] ──→ Delivery Reviewed
          → In Verification → Verified
            → In Retrospective → Done

特殊状态：Rejected / On Hold（任意阶段可进入）
回退：Review REVISE → 回退当前阶段
升级：连续 2 轮 REVISE → 联合复核或人工介入
```

---

## 关键规则

1. **门禁不可跳过** — 这是 HARD-GATE，没有例外
2. **Discover/Define 不讨论技术** — 保持需求与技术的清晰分离
3. **文档是唯一共享介质** — Agent 之间不直接通信，通过文档传递信息
4. **orchestrator 是唯一流转决策者** — 其他 Agent 不能自行决定进入下一阶段
5. **角色 Agent 无状态** — 每次派发都是全新上下文，不依赖会话历史

---

## 自定义

### 修改模板

模板文件在 `templates/` 目录下，你可以根据团队需要调整字段和结构。模板是纯 Markdown，不含流程逻辑。

### 修改流程规则

流程规则在 `skills/workflow/orchestrate/SKILL.md` 中定义。你可以：
- 调整门禁检查项
- 修改升级规则
- 将 Reflect 阶段设为可选

### 修改 Agent 行为

每个 Agent 的行为在 `skills/agents/{role}/SKILL.md` 中定义，包括：
- 决策权限边界
- 输入输出契约
- 工作方式和反模式

---

## FAQ

**Q: 一定要从 Discover 开始吗？**
A: 不一定。如果你已有结构化需求，可以从 `/define` 开始。如果已有设计方案，可以从 `/design` 开始。但需要 orchestrator 确认。

**Q: 门禁一直不通过怎么办？**
A: 第 1 轮 REVISE 会给出具体修改建议。第 2 轮仍不通过会升级处理（联合复核或人工介入）。第 3 轮强制暂停，等待你决策。

**Q: 可以同时进行多个项目吗？**
A: 可以。每个项目有独立的 `.status.md`，orchestrator 按 project-id 隔离。用 `/orchestrate` 查看所有项目。

**Q: 模板可以改吗？**
A: 可以。模板在 `templates/` 下，纯 Markdown，随意修改。已有项目不受影响（使用创建时的内容）。

**Q: 与 Superpowers / Spec Kit 的关系？**
A: SuperSpec 是独立框架，融合了 Superpowers 的 Skill 执行引擎（质量门禁、子代理驱动）和 Spec Kit 的规格模板体系（结构化文档、阶段模板）。不依赖任一上游。
