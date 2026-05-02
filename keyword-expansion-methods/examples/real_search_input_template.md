# 真实搜索词输入模板

关键词拓展时，优先使用真实用户搜索数据。请尽量把来源一起提供；没有来源的词只能作为待验证假设词。

---

## 推荐输入格式

```yaml
seed_keywords:
  - 通信塔
  - telecom tower

target_platform: google_b2b
evidence_mode: verified

real_search_sources:
  platform_dropdown:
    source_detail: "Google autocomplete / 百度下拉 / 抖音搜索框下拉"
    keywords:
      - telecom tower manufacturer
      - telecom tower price

  related_searches:
    source_detail: "Google related searches / 百度相关搜索 / 大家都在搜"
    keywords:
      - telecom tower installation
      - communication tower types

  backend_search_terms:
    source_detail: "Search Console / 站内搜索 / 平台后台搜索来源词"
    keywords:
      - galvanized telecom tower
      - 5g telecom tower

  user_search_report:
    source_detail: "用户提供的真实搜索报告，如广告搜索词、Search Console、站内搜索导出"
    keywords:
      - telecom tower supplier
      - communication tower manufacturer
```

---

## 输出要求

默认输出分三组：

| 分组 | 含义 |
|------|------|
| 已验证关键词 | 有下拉、相关搜索、后台或用户真实搜索报告来源的词 |
| 待验证假设词 | 模型基于语义和场景推导，但没有真实来源 |
| 风险排除词 | 品牌/竞品/负面词、违规词、低价值或容易带来错误流量的词 |

每个关键词至少包含：

| 字段 | 说明 |
|------|------|
| keyword | 关键词 |
| category | 分类，如品类词、参数词、采购词 |
| intent | 搜索意图 |
| source_type | dropdown / related / backend / user_search_report / hypothesis |
| source_detail | 具体来源说明 |
| evidence_level | A / D |
| recommended_use | 页面、标题、FAQ、广告组或内容用途 |

---

## 重要原则

- 宁可输出少量真实词，不要输出大量无来源词。
- 真实词不足时，明确提示“当前真实数据不足”，并把扩展方向放入待验证假设词。
- 后台搜索词和广告搜索词优先级高于模型推导。
- 第三方工具词只有在用户作为真实搜索报告提供时才进入主词库，并保留来源日期。
- 品牌/竞品词和负面关键词不作为拓展结果，只进入风险排除词。
- 英文词不单独建流程；如果真实搜索来源里有英文词，按同一张表处理。
