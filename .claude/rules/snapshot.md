# 快照协议

## 目的
使用 git 保留阶段性快照，确保关键节点可回退、可追踪。

---

## 触发条件
满足任一即应提交快照：

- 完成 plan → implement 交接
- 单模块实现通过 review
- 用户明确要求归档
- 进行高风险改动前
- 完成一个可独立验证的小里程碑

---

## 提交格式
```
[snapshot] <topic> - <phase>
```

示例：
```
[snapshot] auth-refactor - plan
[snapshot] auth-refactor - review
[snapshot] data-pipeline - archive
```

---

## 执行要求
- 快照必须对应明确主题
- 不要把多个无关主题混入同一个快照
- 改动未达到可解释状态时不应提交快照
- archive 前必须至少存在一个可用快照

---

archive 阶段流程见 `.claude/rules/workflow.md`
