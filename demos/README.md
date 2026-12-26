# 实操 Demo 目录

本目录存放课堂演示与学员带练所需的脱敏 Demo 项目。

## 目录规范

每个 Demo 独立一个英文小写短横线（`kebab-case`）目录：

```text
demos/
├── README.md
└── <demo-name>/
    ├── README.md       # 功能简介、前置环境、一键运行步骤、常见问题
    ├── .env.example    # 环境变量模板（严禁提交真实 .env）
    └── ...             # 源码与脱敏示例数据
```

## 安全与体积要求

1. **严禁提交 `.env` 或硬编码任何 API Key**，一律通过环境变量读取并提供 `.env.example`。
2. **仅使用脱敏/合成样例数据**，不得包含真实企业业务记录或个人信息。
3. **不要提交依赖目录和构建产物**（如 `node_modules/`、`.venv/`、`dist/`），已在根目录 `.gitignore` 中忽略。

## Demo 清单

| 目录 | 名称 | 对应模块 | 运行依赖 | 负责人 | 状态 |
| --- | --- | --- | --- | --- | --- |
| [`data-foundation-lab/`](data-foundation-lab/) | 数据底座「先直接跑 → 再补口径 → 重验收」零代码练习包（参考 OminiFlow 脱敏规则合成） | 总裁班 `Anything is Context` / 数据底座；3 天实战班 Day 2 | 无需安装代码，任意 AI 工具即可运行 | `@yfukang` | 可用 |
