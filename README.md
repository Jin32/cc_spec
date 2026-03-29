# Project Name

## 简介
<!-- 一句话描述项目 -->

## 快速开始

```bash
# 安装依赖
pip install -r requirements.txt

# 运行测试
pytest tests/

# 启动项目
python src/main.py
```

## 项目结构
```
project-root/
├── CLAUDE.md              # Claude 协作规范入口
├── .claude/               # Claude 配置
│   ├── settings.json      # 权限 + Hooks
│   ├── rules/             # 输出 / 流程 / 快照协议
│   └── commands/          # /review, /archive
├── src/                   # 源码
├── tests/                 # 测试
├── docs/archive/          # 阶段归档
└── README.md              # 本文件
```

## 与 Claude Code 协作

### 给出好指令的要素
- **目标**：要解决什么问题
- **范围**：改哪些文件，不改哪些
- **限制**：依赖、规范、安全要求
- **验收标准**：怎样算完成

### 按任务规模选择方式
- 小任务：直接给文件路径和目标
- 中任务：补充影响范围和验收标准
- 大任务：要求先 plan 再 implement
- 长对话：定期要求总结当前状态

### 推荐工作流
```
plan → implement → review → archive
```

## License
<!-- 按需填写 -->
