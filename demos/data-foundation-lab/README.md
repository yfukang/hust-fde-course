# 课堂实操包：数据底座「先直接跑 → 再补口径 → 重验收」练习

> 本练习包参考 **OminiFlow（焕流）** 的数据处理规则，**100% 脱敏合成**，不含任何真实客户、供应商、手机号或商业数据。  
> **零代码门槛**：用 WorkBuddy、ChatGPT、Claude、Gemini 等任意 AI 工具都可以运行。

## 文件清单

| 文件 | 课堂角色 | 说明 |
| --- | --- | --- |
| `01_raw_dirty_data/items_export_raw.csv` | 脏商品主数据表 | 含 3 条「白萝卜」冲突记录（2024 停用旧码、散称启用、整箱缺换算凭据）与 2 条「土豆(大/小)」歧义记录 |
| `01_raw_dirty_data/price_list_raw.csv` | 脏价目与成本表 | 含 2024 过期价、客户协议价、以及「精品生菜」**缺失采购成本** |
| `01_raw_dirty_data/orders_and_contacts_raw.csv` | 脏进单与联系人记录 | 含重复重试单（同一 `source_order_key`）、客户俗称别名（`番茄`）、缺换算单位、占位假号 |
| `02_business_interview_guide.md` | **业务访谈上下文纲领** | 第二阶段才交给 AI 的「缺失拼图」：口径、截断年份、防串档与防补零规则 |
| `03_acceptance_checklist.md` | **5 道验收题与标准答案** | 阶段 1 与阶段 3 使用同一套验收题，直观对比前后差距 |

## 四步带练流程（建议 25–40 分钟）

### Step 1 · 先直接跑一遍（建立对照基线）
1. **暂时不要上传** `02_business_interview_guide.md`。
2. 只把 `01_raw_dirty_data/` 下的 3 张 CSV 交给 AI，直接问 [`03_acceptance_checklist.md`](03_acceptance_checklist.md) 里的 5 道验收题。
3. **观察常见误差**：看看 AI 是否引用了过期的 2024 价格、是否替业务猜测了「土豆」规格、是否把缺成本的生菜当成 0 成本、是否把重复上报单算了两遍、是否自行估算了整箱白萝卜的斤数。

### Step 2 · 补充「业务访谈口径说明」
把 [`02_business_interview_guide.md`](02_business_interview_guide.md) 一起发给 AI，并复制粘贴下面这段清洗提示词：

```text
你现在是一家生鲜供应链企业的数据治理助手。
我给你 3 张导出的原始业务表（items_export_raw.csv、price_list_raw.csv、orders_and_contacts_raw.csv），以及一份通过业务访谈整理出来的《数据底座口径说明》（02_business_interview_guide.md）。

请你严格按照《数据底座口径说明》执行以下任务：
1. 输出一份【异常拦截与待人工确认清单】（明确标出：停用旧码、重复单 replayed、多候选歧义 needs_choice、缺失单位换算凭据 missing_uom_conversion、缺失成本 missing、占位假号）。
2. 输出一份【清洗后的可确定结算订单表】（不要对缺失信息做猜测或补零）。
3. 依据清洗结果，逐题回答《验收清单》的 5 道问题，并列出计算过程。
```

### Step 3 · 重跑同样的 5 道验收题
对照 [`03_acceptance_checklist.md`](03_acceptance_checklist.md) 的参考答案，检查结果是否符合规则：
- 确定单据金额与毛利计算准确；
- 需要人工确认或补录的记录被明确标出并阻断。

### Step 4 · 复盘要点
- 前后差异主要来自**补充了业务访谈得来的口径与约束**，而不是更换了模型。
- 在真实企业数据整理场景里，理清编码、单位、历史截断年份和缺失值处理往往占据较多前期精力。
