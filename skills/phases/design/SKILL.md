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
