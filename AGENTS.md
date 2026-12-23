# AGENTS.md

本文件面向接手本仓库的 AI 助手。开始任何修改前，**先读 `_上下文.md` 和 `sync/board.md`**。

## 仓库定位

- 仓库：`yfukang/hust-fde-course`（**Public 公开仓库**）
- 用途：华中科技大学管理学院 · FDE 实战培训班课程资料、实操 Demo 与三人教学团队信息同步。

## 硬性红线（必须遵守）

1. **严禁写入隐私与敏感信息**：不得写入手机号、身份证号、个人邮箱、内部 IP、API Key、Token、统一社会信用代码、学员名单或未脱敏的企业真实业务数据。
2. **严禁编造未确认事实**：所有未明确的日期、排期、人数、人名、指标、网址一律保留 `[待补充]`，等待人工核实。
3. **保护大文件体积**：不要把原始视频、大型安装包或未压缩大素材直接放入仓库；提示团队使用外部网盘存放。
4. **谨慎对待共享修改**：三人协作期间，不要擅自执行 `git reset --hard`、强制推送或删除他人尚未同步的内容。

## 命名与目录约定

- 日期类文档/导出交付物：`YYYYMMDD_内容_vN`（避免空格、`【】()` 及「最终版」「最最终版」）。
- 代码与 Demo 目录：`demos/<demo-name>/`，使用英文小写 `kebab-case`，每个 Demo 自带 `README.md` 与 `.env.example`（禁止提交 `.env`）。
- 课程模块：`curriculum/module-01-<topic>/`。
- 会议纪要：`sync/meetings/YYYYMMDD_<主题>.md`（参考 `sync/meetings/TEMPLATE.md`）。

## 每次拉取并整理资料 SOP

当用户要求「拉取仓库并整理资料」时，按以下顺序执行：

1. **拉取并检查增量**：运行 `git pull origin main`，用 `git log` 查看上次整理后的新提交，重点检查 `inbox/yfukang/`、`inbox/zhousichen/`、`inbox/zhangruoyan/` 及其他目录的新增/修改文件。
2. **公开安全筛查**：第一时间扫描新增内容是否误含 API Key、`.env`、手机号、个人邮箱、学员名单或未脱敏企业数据；一旦发现，**立即提醒用户处理**，不要继续把敏感信息扩散到汇总文档中。
3. **阅读、去重与分类归档**：
   - 外部文章、论文、案例、竞品课纲 → 摘要汇总至 `references/README.md`（或 `references/` 下专题文件）。
   - 课程定位、排期、FAQ → 归入 `docs/`。
   - 模块大纲、讲稿、练习 → 归入 `curriculum/`。
   - 可运行代码/示例 → 归入 `demos/`。
   - 脱敏图片与图表 → 归入 `assets/`。
4. **保留原始溯源**：不要静默删除协作者上传的内容；整理完毕后将原文件移至 `inbox/_processed/YYYYMMDD/`，并在引用处标明贡献者（`@yfukang` / `@4485-creater` / `@Beriaaaa`）。
5. **回写状态并推送**：更新 `_上下文.md`、`sync/board.md` 与 `sync/changelog.md`，确认 `git status` 无敏感文件后提交并推送至 `origin/main`。

## 每次实质改动后

1. 在 `sync/changelog.md` 顶部追加一条简短更新记录（日期、变更内容、相关文件）。
2. 更新 `_上下文.md` 中的「当前状态」「下一步」与「关键文件」状态。
3. 如涉及任务归属或状态变化，同步更新 `sync/board.md`。
4. 提交前确认 `git status` 中没有 `.env`、`local-private/` 或临时锁文件。
