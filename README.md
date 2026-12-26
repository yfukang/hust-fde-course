# 华中科技大学管理学院 · FDE 实战培训班（课程与协作仓库）

本仓库用于**华中科技大学管理学院 FDE 实战培训班**的课程资料沉淀、实操 Demo 管理以及教学团队三人日常信息同步。

> [!WARNING]
> **公开仓库安全提醒（必读）**
> 本仓库为 **Public（公开）仓库**，所有人均可见。**严禁提交以下内容**：
> - API Key、Token、`.env`、内部账号密码
> - 学员名单、手机号、微信号、身份证号、个人邮箱等隐私信息
> - 未脱敏的企业真实业务数据、合同、内部 IP 或截图
> - 如需在本地暂存敏感/未脱敏草稿，请放入已被 `.gitignore` 忽略的 `local-private/` 目录。

## 目录结构

| 路径 | 用途 |
| --- | --- |
| `_上下文.md` | 项目说明书与最新状态入口（人与 AI 接手先读） |
| `AGENTS.md` | AI 协作规则与公开仓库红线 |
| `CONTRIBUTING.md` | 三人协作指南（含网页端与 Git 新手教程） |
| `inbox/` | 三人独立资料投递箱（`yfukang/`、`zhousichen/`、`zhangruoyan/`），防冲突上传 |
| `references/` | 整理去重后的外部参考资料索引（文章、论文、案例、竞品课纲） |
| `docs/` | 课程总览、统一术语与常见问题 |
| `curriculum/` | 分模块课程大纲、讲稿、课件索引与课堂练习 |
| `demos/` | 现场实操 Demo 与运行模板 |
| `sync/` | 分工看板（`board.md`）、变更日志（`changelog.md`）、会议纪要（`meetings/`） |
| `assets/` | 脱敏图片、架构图与轻量化导出材料 |

## 3 分钟快速同步流程

1. **丢资料**：把自己搜集到的资料/链接拖进 [`inbox/`](inbox/) 下对应的个人文件夹（`yfukang/`、`zhousichen/`、`zhangruoyan/`）。
2. **看分工**：打开 [`sync/board.md`](sync/board.md)，确认当前阶段任务与负责人。
3. **改内容**：在对应目录更新文档、大纲或 Demo 代码（网页端直接点编辑按钮即可提交）。
4. **留记录**：有重要结论、排期变化或文件定稿时，补一条到 [`sync/changelog.md`](sync/changelog.md)。
5. **刷状态**：顺手更新 [`_上下文.md`](_上下文.md) 里的「当前状态」和「下一步」，确保大家（以及 AI）看到的是最新版。

## 当前状态入口

- **课程总大纲与多行业切换纲领**：[`curriculum/00-master-syllabus.md`](curriculum/00-master-syllabus.md)
- 课程总览：[`docs/00-course-overview.md`](docs/00-course-overview.md)
- 通用 FDE 方法论：[`04-需求梳理`](docs/04-fde-methodology-requirements.md) · [`05-数据底座`](docs/05-fde-methodology-data-foundation.md) · [`06-架构取舍`](docs/06-fde-methodology-architecture-and-delivery.md) · [`07-安全与风控`](docs/07-fde-methodology-security-and-risk.md) · [`08-Agent优化`](docs/08-fde-methodology-agent-optimization.md)
- 合成数据底座练习包：[`demos/data-foundation-lab/`](demos/data-foundation-lab/README.md)
- 术语与 FAQ：[`docs/01-glossary-and-faq.md`](docs/01-glossary-and-faq.md)
- 分工看板：[`sync/board.md`](sync/board.md)
- 协作指南：[`CONTRIBUTING.md`](CONTRIBUTING.md)
