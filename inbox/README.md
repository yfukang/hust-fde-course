# 资料投递箱（Inbox）

大家平时搜集到的课程参考资料，**直接丢进自己的文件夹即可**，互不覆盖、不会冲突：

| 成员 | GitHub | 专属投递目录 |
| --- | --- | --- |
| 杨福康 | `@yfukang` | `inbox/yfukang/` |
| 周思晨 | `@4485-creater` | `inbox/zhousichen/` |
| 张若妍 | `@Beriaaaa` | `inbox/zhangruoyan/` |

## 上传方式（GitHub 网页端最省事）

1. 点进自己的文件夹（例如 `inbox/zhousichen/`）。
2. 上传文件（PDF、Word、Markdown、PPT、图片等）：点右上角 **Add file → Upload files**，拖进去后点击绿色 **Commit changes**。
3. 丢链接或零散笔记：点右上角 **Add file → Create new file**，文件名写如 `20261224_资料链接.md`，粘贴进去后提交即可。

## 安全提醒（必看）

> [!WARNING]
> 本仓库为 **Public（公开）仓库**，投递前请自查：
> - **不要上传** `.env`、API Key、账号密码、学员名单、手机号/微信号/邮箱
> - **不要上传** 未脱敏的企业真实报表、合同、聊天记录或内部截图
> - **不要上传** 原始大视频/超大压缩包（放网盘即可，不要在公开文件里贴带提取码的私密链接）

## 整理与归档机制

- AI 会按需执行 `git pull`，把三人新投递的资料**去重、提炼摘要、分类归档**到 `references/`、`docs/`、`curriculum/`、`demos/` 或 `assets/`。
- **不会直接删除原始投递**：整理完成后，原文件会统一移至 `inbox/_processed/YYYYMMDD/` 留档溯源，并在 [`sync/changelog.md`](../sync/changelog.md) 记录本次整理结果。
