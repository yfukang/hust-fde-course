# 变更与决策日志

按时间倒序记录仓库里的关键更新、课程拍板结论与文件定稿。每次有实质改动，请在顶部追加一条。

---

## 2026-12-27

- **补齐全部工程干货为 5 份产品无关的通用 FDE 方法论模块**：深化 [`04-需求梳理`](../docs/04-fde-methodology-requirements.md)（双轨闭环 + 4 类异构渠道隐性约束）与 [`05-数据底座`](../docs/05-fde-methodology-data-foundation.md)（`0.92` 阈值、折后总价反推校验、10 分钟重叠窗口与 5 类确定性计算规划内核）；新增 [`07-安全与风控`](../docs/07-fde-methodology-security-and-risk.md)（`untrusted` 沙箱、动态 RBAC、四阶段写库时序图、证据分离与终端/缓存安全）与 [`08-Agent优化`](../docs/08-fde-methodology-agent-optimization.md)（单 Agent 动态投影、工具减法、延迟锁定、条件直通与 4 项生产性能细节）；同步更新 `curriculum/00-master-syllabus.md` 与索引文档。（by `@yfukang`）
- **发布课程总大纲与多行业切换纲领，全面换皮为通用工业案例**：新增 [`curriculum/00-master-syllabus.md`](../curriculum/00-master-syllabus.md)（不变技术模块 + 4 套可替换行业案例皮肤）及通用 FDE 方法论模块（[`04-需求梳理`](../docs/04-fde-methodology-requirements.md)、[`05-数据底座`](../docs/05-fde-methodology-data-foundation.md)、[`06-架构取舍`](../docs/06-fde-methodology-architecture-and-delivery.md)）；将 [`demos/data-foundation-lab/`](../demos/data-foundation-lab/README.md) 统一切换为钢材建材与工业标准件采购合成示例，并在 `AGENTS.md` 固化保密红线。（by `@yfukang`）

## 2026-12-26

- **发布零代码数据底座合成练习包**：新增 [`demos/data-foundation-lab/`](../demos/data-foundation-lab/README.md)（3 张合成脏表 CSV + 模拟业务访谈口径 + 5 道验收题与参考答案），同步更新 `demos/README.md`、`sync/board.md` 与 `_上下文.md`。（by `@yfukang`）

## 2026-12-23

- **发布双线课程设计、分工看板与首次备课纪要（脱敏版）**：新增 [`docs/03-executive-class-1day-design.md`](../docs/03-executive-class-1day-design.md)（总裁班 1 天实操课）、[`docs/02-course-design-and-pedagogy.md`](../docs/02-course-design-and-pedagogy.md)（3 天 FDE 实战班）与 [`sync/meetings/20261223_总裁班1天实操课备课对齐.md`](meetings/20261223_总裁班1天实操课备课对齐.md)；更新 `docs/00-course-overview.md`、`curriculum/README.md`、`sync/board.md` 与 `_上下文.md`。明确周思晨负责 `SuperInput`、张若妍负责 `Anything is Context`（理论讲全景、实操收口至脏业务数据治理），全员可直接拉取开工。（by `@yfukang`）
- **邀请协作者与搭建资料整理流**：已向周思晨（`@4485-creater`）、张若妍（`@Beriaaaa`）发送 `Write` 协作者邀请；新增三人独立投递区 `inbox/`（`yfukang/`、`zhousichen/`、`zhangruoyan/`）、参考资料索引 `references/README.md` 以及 AI 拉取整理 SOP。（by `@yfukang`）
- **初始化仓库**：创建公开仓库 `yfukang/hust-fde-course` 与本地目录，搭建课程协作骨架（`docs/`、`curriculum/`、`demos/`、`sync/`、`assets/`、`_上下文.md`、`AGENTS.md`、`CONTRIBUTING.md`）。（by `@yfukang`）
- **明确安全口径**：约定本仓库为公开仓库，所有协作者严禁提交密钥、`.env`、学员隐私及未脱敏企业数据，敏感本地草稿统一放 `local-private/`。（by `@yfukang`）
