# 协作指南（三人同步用）

欢迎加入 `hust-fde-course`！这份文档专门给第一次用 GitHub 协作的同学准备，按下面的步骤就能无痛同步信息。

## 1. 先记住一条最重要的底线

这个仓库是 **公开（Public）** 的，上传前自查一遍，**千万不要提交**：

- `.env` 文件、API Key、Token、任何账号密码
- 学员名单、手机号、微信号、邮箱、二维码截图
- 未打码/未脱敏的企业内部报表、合同、系统地址、聊天记录

> 如果本地确实要放未脱敏草稿，请统一放在仓库根目录下的 `local-private/` 文件夹——它已经被 `.gitignore` 屏蔽，不会被 Git 上传。

## 2. 上传搜集到的课程资料（零门槛）

平时大家各自搜集到的文章链接、PDF、笔记或截图，**直接丢到自己的投递文件夹**即可，不用担心改同一份文件撞车：

- 杨福康：`inbox/yfukang/`
- 周思晨：`inbox/zhousichen/`
- 张若妍：`inbox/zhangruoyan/`

操作步骤：打开你的文件夹 → 点右上角 **Add file → Upload files**（传文件）或 **Create new file**（写链接/笔记，如 `20261224_资料链接.md`）→ 点绿色 **Commit changes** 直接提交到 `main`。

AI 会定期拉取并把 `inbox/` 里的新资料整理归档到 `references/`、`docs/`、`curriculum/`、`demos/` 或 `assets/`，原始文件移至 `inbox/_processed/` 保留溯源。

## 3. 方式 A：直接在 GitHub 网页端改文档（最推荐入门）

平时**更新分工看板、写会议纪要、补课程文案**完全不用装软件：

1. 打开你要改的 `.md` 文件（比如 `sync/board.md`）。
2. 点击右上角的小铅笔图标 **Edit this file**。
3. 修改内容后，点击右上角绿色的 **Commit changes...**。
4. 在弹窗里用一句话写清改了什么（例如：`更新模块一大纲初稿`），点击 **Commit changes** 完成。

新建会议纪要时：进入 `sync/meetings/` → 点击 **Add file → Create new file** → 文件名写 `YYYYMMDD_主题.md` → 复制 `TEMPLATE.md` 内容填入即可。

## 4. 方式 B：用 GitHub Desktop 或本地 Git（适合改代码/多文件）

如果你要写 Demo、整理多份课件或批量上传图片：

1. **改之前先拉最新**：
   ```bash
   git pull origin main
   ```
2. **本地修改并检查**（确认没有误加敏感文件或临时文件）：
   ```bash
   git status
   ```
3. **提交并推送**：
   ```bash
   git add <修改的文件或目录>
   git commit -m "docs: 补充模块一课堂练习"
   git push origin main
   ```
4. **较大改动建议提 PR**：新建分支（如 `feat/module-01-demo`）推送后在网页端发起 Pull Request，互相看一眼再合并。

## 5. 文件命名规范

- **推荐格式**：`日期_内容_版本`，例如：
  - `20261228_模块一讲义_v1.md`
  - `20261230_备课同步会议.md`
- **英文代码/Demo 目录**：统一用小写短横线（`kebab-case`），如 `demos/hello-agent/`、`curriculum/module-01-intro/`。
- **请避免**：
  - 文件名里加空格、`【】`、`()`
  - 使用「最终版」「最最终版」「真的最终版」——要标定稿，在 `_上下文.md` 的「关键文件」表里写清楚即可

## 6. 大文件怎么放？

- 录屏原片、大 PPT 视频素材、超大压缩包**不要直接传到 Git**（会拖慢拉取速度）。
- 请上传到团队共享网盘，只在仓库对应 Markdown 里写上内容说明与脱敏后的索引（公开仓库不要直接贴带密码的私密网盘链接，可改在微信群同步）。

## 7. 每次改完记得做两件小事

1. 任务有变化 → 更新 [`sync/board.md`](sync/board.md)。
2. 有重要定稿或决策 → 在 [`sync/changelog.md`](sync/changelog.md) 顶部记一行。
