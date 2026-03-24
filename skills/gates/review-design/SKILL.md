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
