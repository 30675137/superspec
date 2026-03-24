---
name: superspec:gate-review-delivery
description: "在 Deliver 阶段完成后、进入 Verify 阶段前触发，检查交付完整性"
---

# Delivery Review 门禁

<HARD-GATE>
此门禁不可跳过。Deliver 阶段的产出必须通过此审查才能进入 Verify 阶段。
</HARD-GATE>

> 定位: 交付完整性检查。不做功能正确性验证（那是 Verify 阶段的职责）。

## 审查输入

- `docs/specs/{project-id}/spec.md` — 验收标准参考
- `docs/specs/{project-id}/design.md` — 交付物清单参考
- `docs/specs/{project-id}/tasks.md` — 任务完成状态
- 实现产出物

## 检查清单

| # | 检查项 | 判定标准 |
|---|--------|---------|
| 1 | 任务完成度 | tasks.md 中所有任务状态为"已完成" |
| 2 | 实现说明 | 每个已完成任务有实现说明 |
| 3 | 交付物齐全 | Design 中列出的所有交付物都已产出 |
| 4 | 测试说明 | 有测试方法和结果描述 |
| 5 | 部署说明 | 有交付/上线/回滚要点 |

## 判定规则

- 全部 PASS → 结论 **PASS**
- 有 WARN 无 FAIL → 结论 **PASS_WITH_NOTES**
- 有 FAIL → 结论 **REVISE**
- 有阻塞性问题 → 结论 **BLOCKED**

## 升级规则

- 第 1 轮 REVISE: 回退到 Deliver 阶段补完
- 第 2 轮 REVISE: 升级 — orchestrator 决定处理方式
- 第 3 轮 REVISE: 强制人工介入

## 输出格式

引用 `templates/review-delivery-template.md` 生成报告，保存到 `docs/specs/{project-id}/reviews/review-delivery-r{n}.md`

## 执行方式

派发 `superspec:agent-quality-reviewer`，传入审查输入和本 Skill 的检查清单。
