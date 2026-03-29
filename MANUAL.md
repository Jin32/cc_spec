# MANUAL.md — 项目初始化引导手册

> **用途**：将此模板拷贝到新项目后，通过 Claude Code 执行 `请阅读 MANUAL.md 并引导我完成项目初始化` 启动交互式设置流程。
>
> **原则**：每一步只问必要的问题，用户回答后立即写入对应文件，不积攒到最后。

---

## 引导流程总览

```
Step 1  项目基本信息    → 写入 CLAUDE.md + README.md
Step 2  技术栈确认      → 写入 CLAUDE.md
Step 3  代码风格确认    → 写入 CLAUDE.md
Step 4  目录结构确认    → 写入 CLAUDE.md + README.md，创建目录
Step 5  约束定制        → 写入 CLAUDE.md
Step 6  工具链配置      → 写入 settings.json
Step 7  验证与首次快照  → 运行检查，提交 snapshot
```

完成后本文件可删除或归档，不影响项目运行。

---

## Step 1：项目基本信息

向用户询问以下信息：

```
1. 项目名称是什么？
2. 一句话描述这个项目做什么？
3. 这个项目是新建的还是已有代码？
```

获取后执行：
- 将项目名写入 `CLAUDE.md` 顶部标题
- 将项目描述写入 `CLAUDE.md → 角色` 段落
- 将项目名和描述写入 `README.md` 的标题和简介
- 如果是已有项目，提示用户确认现有目录结构，跳转 Step 4 时以合并模式处理

---

## Step 2：技术栈确认

向用户询问以下信息：

```
1. 主要编程语言和版本？（如 Python 3.12, TypeScript 5.x）
2. 使用什么框架？（如 FastAPI, Next.js, 无框架）
3. 包管理器？（如 pip/uv, pnpm, go mod）
4. 测试框架？（如 pytest, vitest, go test）
5. 格式化/检查工具？（如 ruff, prettier+eslint, gofmt）
```

允许用户回答"不确定"或"暂时没有"，对应字段填 `<!-- 待定 -->`。

获取后执行：
- 写入 `CLAUDE.md → Tech Stack` 各字段
- 根据语言预设合理的 Code Style 默认值（下一步确认）

---

## Step 3：代码风格确认

基于 Step 2 的语言，提供默认值让用户确认或修改：

```
根据你的技术栈，建议以下代码风格：
- 注释语言：中文
- 缩进：<按语言给默认值>
- 命名：<按语言给默认值>
- 提交格式：<type>(<scope>): <subject>

是否需要调整？
```

| 语言 | 默认缩进 | 默认命名 |
|------|---------|---------|
| Python | 4 spaces | snake_case 函数/变量，PascalCase 类 |
| TypeScript/JavaScript | 2 spaces | camelCase 函数/变量，PascalCase 类/组件 |
| Go | tabs | camelCase 私有，PascalCase 公开 |
| Rust | 4 spaces | snake_case 函数/变量，PascalCase 类型 |

获取后执行：
- 写入 `CLAUDE.md → Code Style`

---

## Step 4：目录结构确认

向用户展示默认结构并询问：

```
默认目录结构如下，是否需要调整？

project-root/
├── src/            → 源码
├── tests/          → 测试
├── docs/archive/   → 阶段归档
└── .claude/        → Claude 配置（已就绪）

你可以：
- 接受默认结构
- 告诉我你已有的目录结构
- 告诉我需要额外的目录（如 scripts/, config/, data/）
```

获取后执行：
- 创建用户确认的目录（已存在的跳过）
- 更新 `CLAUDE.md → Project Structure`
- 更新 `README.md → 项目结构`

---

## Step 5：约束定制

向用户展示当前默认约束并询问：

```
当前默认约束：
1. 非必要不新增依赖
2. 代码示例必须可直接运行
3. 方案不超过 3 个，默认给推荐项
4. 函数体不超过 50 行
5. 所有公共 API 必须有测试覆盖

你可以：
- 接受全部
- 删除不适用的
- 追加项目特定约束（如"不允许直接操作数据库，必须通过 ORM"）
```

获取后执行：
- 更新 `CLAUDE.md → 约束`

---

## Step 6：工具链配置

基于 Step 2 的技术栈，自动生成 `settings.json` 配置并让用户确认：

```
根据你的技术栈，建议以下配置：

Hook（文件保存后自动执行）：
  → <对应格式化命令>

权限白名单：
  → <对应测试/构建命令>

权限黑名单（默认）：
  → rm -rf, curl, wget

是否需要调整？
```

预设映射表：

| 技术栈 | Hook command | 白名单追加 |
|--------|-------------|-----------|
| Python + ruff | `ruff format $CLAUDE_FILE_PATHS` | `Bash(pytest *)`, `Bash(python *)`, `Bash(pip *)` |
| Python + black | `black $CLAUDE_FILE_PATHS` | `Bash(pytest *)`, `Bash(python *)`, `Bash(pip *)` |
| TypeScript + prettier | `npx prettier --write $CLAUDE_FILE_PATHS` | `Bash(npx vitest *)`, `Bash(npm *)`, `Bash(npx eslint *)` |
| Go | `gofmt -w $CLAUDE_FILE_PATHS` | `Bash(go test *)`, `Bash(go build *)` |

获取后执行：
- 更新 `.claude/settings.json` 中的 hooks 和 permissions

---

## Step 7：验证与首次快照

自动执行以下检查：

```
检查清单：
- [ ] CLAUDE.md 所有占位符已填写（无残留 <!-- -->）
- [ ] README.md 标题和简介已更新
- [ ] settings.json Hook 命令已替换占位
- [ ] 目录结构已创建
- [ ] .gitignore 已就绪
```

检查通过后：
- 向用户展示配置总览（一屏以内）
- 询问是否提交首次快照

```
项目初始化完成。是否提交首次快照？

推荐提交信息：
[snapshot] <project-name> - init
```

---

## 初始化完成后的下一步建议

向用户展示：

```
项目已就绪。你现在可以：

1. 开始开发 — 直接描述你的第一个任务
2. /review   — 对已有代码做一次审查
3. /archive  — 归档当前阶段

提示：
- 大任务建议先说"请先 plan"
- 随时可以在 CLAUDE.md Known Issues 记录踩坑
- 配置会随使用持续优化，不用追求一次完美
```

---

## 附录：引导过程中的注意事项

### 对 Claude 的要求
- 每步只问该步的问题，不要一次抛出所有问题
- 用户说"默认"或"都行"时直接采用默认值，不追问
- 每步完成后立即写入文件，给用户确认写入结果
- 如果用户中途说"跳过"，填入 `<!-- 待定 -->` 并继续下一步
- 整个流程控制在 5-10 轮对话内完成

### 对用户的提示
- 不需要一次想清楚所有细节，占位符可以后续随时补充
- Known Issues 是空的很正常，用起来之后自然会积累
- 如果不确定某个配置，选默认值即可，后续可通过复盘清单迭代
