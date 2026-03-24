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
