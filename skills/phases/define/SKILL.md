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
