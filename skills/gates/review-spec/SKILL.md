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
