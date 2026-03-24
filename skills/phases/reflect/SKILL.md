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
