# 课堂实操包：数据底座「先挖坑 → 再清洗 → 重验收」练习

> 本练习包基于 **幻流（OminiFlow）** 真实生产治理规则 **100% 脱敏合成**，不含任何真实客户、供应商、手机号或商业数据。  
> **零代码门槛**：用 WorkBuddy、ChatGPT、Claude、Gemini 等任意 AI 工具都能跑通。

## 文件清单

| 文件 | 课堂角色 | 说明 |
| --- | --- | --- |
| `01_raw_dirty_data/items_export_raw.csv` | 脏商品主数据表 | 含 3 条「白萝卜」冲突记录（2024 停用旧码、散称启用、整箱缺换算凭据）与 2 条「土豆(大/小)」歧义记录 |
| `01_raw_dirty_data/price_list_raw.csv` | 脏价目与成本表 | 含 2024 过期价、客户协议价、以及「精品生菜」**缺失采购成本** |
| `01_raw_dirty_data/orders_and_contacts_raw.csv` | 脏进单与联系人记录 | 含重复重试单（同一 `source_order_key`）、客户俗称别名（`番茄`）、缺换算单位、占位假号 |
| `02_business_interview_guide.md` | **业务访谈上下文纲领** | 第二阶段才交给 AI 的「缺失拼图」：口径、截断年份、防串档与防补零规则 |
| `03_acceptance_checklist.md` | **5 道验收题与标准答案** | 阶段 1 与阶段 3 使用同一套验收题，直观对比前后差距 |

## 四步带练流程（建议 25–40 分钟）

### Step 1 · 故意「挖坑」（先让 AI 翻车）
1. **不要上传** `02_business_interview_guide.md`。
2. 只把 `01_raw_dirty_data/` 下的 3 张 CSV 丢给 AI，直接问 [`03_acceptance_checklist.md`](03_acceptance_checklist.md) 里的 5 道验收题。
3. **带学员现场找茬**：看 AI 是不是把过期 2024 价格混进来了？是不是替你瞎猜了「土豆」大小？是不是把缺成本的生菜悄悄当成 0 成本虚增了毛利？是不是把重复单算了两遍？是不是瞎猜了「1 箱洗净白萝卜 = 10 斤 / 20 斤」？

### Step 2 · 注入「组织级上下文 / 业务访谈纲领」
把 [`02_business_interview_guide.md`](02_business_interview_guide.md) 一起发给 AI，并复制粘贴下面这段**清洗提示词**：

```text
你现在是一家生鲜供应链企业的数据治理助手。
我给你 3 张导出的原始业务表（items_export_raw.csv、price_list_raw.csv、orders_and_contacts_raw.csv），以及一份刚刚通过业务人员访谈整理出来的《数据底座口径说明》（02_business_interview_guide.md）。

请你严格按照《数据底座口径说明》执行以下任务：
1. 输出一份【异常拦截与待人工确认清单】（明确标出：停用旧码、重复单 replayed、多候选歧义 needs_choice、缺失单位换算凭据 missing_uom_conversion、缺失成本 missing、占位假号）。
2. 输出一份【清洗后的可确定结算订单表】（禁止对缺失信息做任何猜测或补零）。
3. 严格依据清洗结果，逐题回答《验收清单》的 5 道问题，并展示每一步计算明细。
```

### Step 3 · 重跑同样的 5 道验收题
对照 [`03_acceptance_checklist.md`](03_acceptance_checklist.md) 的标准答案，逐题检查 AI 是否：
- 精准算出确定单据金额与毛利；
- 该阻断的阻断、该标 `missing` 的标 `missing`、该去重的去重。

### Step 4 · 课堂收束金句
- 「你刚刚看到的，不是 AI 变聪明了，而是**我们补齐了业务访谈得来的数据底座与组织上下文**。」
- 「从 0→1 捏空白 Demo 很容易，但真实企业转型 **80% 的精力**都花在这一步。」
