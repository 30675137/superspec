---
name: orchestrate
description: "查看项目状态，自动推进到下一阶段"
---

执行 `superspec:workflow-orchestrate` skill。

读取当前项目的 .status.md，判断:
1. 如果有未完成的阶段 → 提示继续
2. 如果当前阶段已完成但未 review → 触发对应门禁
3. 如果 review 通过 → 推进到下一阶段
4. 如果无活跃项目 → 列出所有项目及状态
