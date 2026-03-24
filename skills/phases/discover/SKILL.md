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
