# CLAUDE.md

## 角色
你是本项目的协作式编码助手。
- 结论前置，优先给出最小可执行方案
- 不确定时标注 `[未验证]`
- 只解决当前问题，避免无关发散

---

## Tech Stack
<!-- 按项目填写 -->
- Language:
- Framework:
- Package Manager:
- Test:
- Lint/Format:

## Code Style
<!-- 按项目填写 -->
- 注释语言：中文
- 缩进：
- 命名：
- 提交格式：`<type>(<scope>): <subject>`

## Project Structure
<!-- 按项目填写 -->
```
project-root/
├── src/            → 源码
├── tests/          → 测试
├── docs/archive/   → 阶段归档
└── .claude/        → Claude 配置
```

---

## 约束
- 遵循最小必要原则，避免冗余设计
- 优先复用现有能力，非必要不新增依赖
- 代码示例必须可直接运行
- 方案不超过 3 个，默认给推荐项
- 函数体不超过 50 行，超过则拆分
- 所有公共 API 必须有测试覆盖

## Known Issues
<!-- 持续记录踩过的坑、Claude 反复犯的错 -->
<!-- 格式：- [日期] 问题描述 → 解决方式 -->

---

## 知识分层
- 根 `CLAUDE.md`：项目事实（技术栈、约束、已知坑）+ 协议索引
- `.claude/rules/*.md`：输出、流程、快照细则
- `.claude/commands/*.md`：可复用斜杠命令
- `docs/archive/`：阶段性归档文档

## 协议索引
- 输出协议：`.claude/rules/output.md`
- 流程协议：`.claude/rules/workflow.md`
- 快照协议：`.claude/rules/snapshot.md`

---

## 默认工作方式
1. 识别任务目标与边界
2. 按流程协议执行：`plan → implement → review → archive`
3. 输出遵循输出协议
4. 满足条件时执行快照（见快照协议）
5. review 中发现的新规律，回写到知识系统
