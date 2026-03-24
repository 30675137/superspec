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
