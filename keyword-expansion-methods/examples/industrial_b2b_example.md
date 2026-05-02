# 工业品 B2B 关键词拓展示例

本文档展示如何将关键词研究方法用于工业品、设备、工程项目和外贸 B2B 场景。它不替代 C 端内容平台示例，而是补充 B 端采购链路。

---

## 示例1：通信塔关键词拓展

### 输入参数

```bash
seed_keywords: ["通信塔", "telecom tower"]
expansion_method: all
category_type: b2b
target_platform: google_b2b
user_role: b2b_buyer
pain_points: ["供应商资质不明确", "抗风参数不清楚", "交期风险"]
output_format: table
```

### 输出结构

#### 已验证关键词

| 关键词 | 分类 | 搜索意图 | 来源类型 | 来源详情 | 证据等级 | 推荐用途 |
|-------|------|----------|----------|----------|----------|----------|
| 通信塔 | 品类核心词 | 明确产品品类 | backend | 用户提供的后台搜索来源词 | A | 品类页 |
| 通信塔抗风等级 | 参数规格词 | 确认结构安全 | related | 相关搜索/大家都在搜 | A | 技术文章/FAQ |
| 5G通信塔 | 应用场景词 | 匹配基站建设 | dropdown | 平台下拉推荐 | A | 行业方案页 |
| 通信塔厂家 | 采购交易词 | 寻找源头工厂 | backend | 用户提供的真实搜索报告 | A | 询盘落地页 |

#### 待验证假设词

| 关键词 | 推导原因 | 验证方式 | 证据等级 |
|-------|----------|----------|----------|
| CE certified telecom tower supplier | 由B2B认证需求推导 | 用Google下拉、相关搜索或用户搜索报告验证 | D |

#### LSI/语义覆盖词

| 词 | 语义角色 | 建议使用位置 | 是否需要验证 |
|----|----------|--------------|--------------|
| 通信塔热镀锌 | 材质/工艺 | 产品页参数说明、FAQ | 如作为主词使用需验证 |
| 通信塔钢结构 | 结构实体 | 产品介绍、案例说明 | 如作为主词使用需验证 |
| 通信塔抗风载荷 | 性能参数 | 技术文章、规格表 | 如作为主词使用需验证 |
| 通信塔基站建设 | 应用场景 | 行业方案页 | 如作为主词使用需验证 |

#### 风险排除词

| 词 | 风险原因 | 替代表达 |
|----|----------|----------|
| cheap telecom tower | 易吸引低质量询盘，损害B2B信任 | cost-effective telecom tower |
| 100% guarantee | 绝对化承诺 | warranty terms |

### Google B2B 内容建议

- H1 使用：`Telecom Tower Manufacturer in China`
- H2 布局：`Telecom Tower Specifications`、`Wind Load and Galvanized Steel Structure`、`OEM Telecom Tower Fabrication`
- FAQ 覆盖：`What is the lead time?`、`Do you provide CE/ISO certificates?`、`Can you customize tower height and drawings?`
- 转化入口：RFQ 表单、WhatsApp、工程图纸上传入口、证书下载入口

---

## 示例2：工业冷水机关键词拓展

### 输入参数

```bash
seed_keywords: ["工业冷水机", "industrial chiller"]
expansion_method: spacebar
category_type: b2b
target_platform: google_b2b
user_role: engineer
pain_points: ["制冷量选型", "能效参数", "连续运行稳定性"]
output_format: json
```

### 输出摘要

```json
{
  "seed_keywords": ["工业冷水机", "industrial chiller"],
  "verified_keywords": [
    {
      "keyword": "工业冷水机",
      "category": "品类核心词",
      "intent": "确认设备品类",
      "source_type": "backend",
      "source_detail": "用户提供的后台搜索来源词",
      "evidence_level": "A",
      "recommended_use": "品类页"
    }
  ],
  "hypothesis_keywords": [
    {
      "keyword": "chiller cooling capacity calculator",
      "reason": "由工程师选型场景推导，需真实搜索验证",
      "evidence_level": "D"
    }
  ],
  "user_intent_analysis": {
    "primary_role": "工程师/技术评估者",
    "main_concern": "制冷量是否匹配工况，设备是否能稳定连续运行",
    "content_strategy": "提供选型公式、参数表、应用案例、能效对比和维护FAQ"
  }
}
```

---

## 示例3：电力塔首轮拓展

### 输入参数

```bash
seed_keywords: ["电力塔"]
expansion_method: all
category_type: b2b
target_platform: baidu
user_role: procurement
output_format: table
```

### 待验证假设词

没有提供下拉、相关搜索、后台搜索词时，以下只能作为 `D` 级待验证方向。

| 关键词 | 分类 | 推导原因 | 验证方式 | 证据等级 |
|-------|------|----------|----------|----------|
| 电力塔厂家 | 采购交易词 | 工程采购常见找厂表达 | 百度下拉、5118、1688搜索框 | D |
| 电力塔报价 | 采购交易词 | 项目询价需求 | 百度下拉、广告搜索词报告 | D |
| 输电塔 | 同义/专业名 | 电力工程语境更常见 | 百度下拉、5118、行业站标题 | D |
| 电力铁塔 | 同义/俗称 | 用户可能采用通俗叫法 | 百度下拉、相关搜索 | D |
| 输电线路铁塔 | 专业品类词 | 更接近工程项目表达 | 5118、招投标标题、行业资料 | D |
| 电力塔基础施工 | 工程服务词 | 项目施工链路需求 | 百度相关搜索、施工服务页后台词 | D |
| 电力塔设计规范 | 标准资料词 | 工程师确认规范 | 百度相关搜索、资料下载页 | D |
| 电力塔防腐 | 服务/工艺词 | 钢结构维护常见需求 | 百度相关搜索、站内搜索词 | D |

### LSI/语义覆盖词

| 词 | 语义角色 | 建议使用位置 | 是否需要验证 |
|----|----------|--------------|--------------|
| 电力塔输电线路 | 场景实体 | 产品页介绍、工程案例 | 如作为主关键词需验证 |
| 电力塔塔基 | 部件/工程 | 施工说明、FAQ | 如作为主关键词需验证 |
| 电力塔横担 | 部件 | 结构说明、图纸说明 | 如作为主关键词需验证 |
| 电力塔热镀锌 | 工艺 | 参数表、质量说明 | 如作为主关键词需验证 |
| 电力塔绝缘子 | 配套部件 | 方案页、FAQ | 如作为主关键词需验证 |
| 电力塔导线 | 配套实体 | 应用场景说明 | 如作为主关键词需验证 |
| 电力塔防腐等级 | 参数/质量 | 技术文章、规格表 | 如作为主关键词需验证 |

### 风险排除词

| 词 | 风险原因 | 替代表达 |
|----|----------|----------|
| 最好的电力塔厂家 | 绝对化表达 | 电力塔厂家怎么选 |
| 电力塔第一品牌 | 绝对化/品牌夸大 | 电力塔厂家资质怎么看 |
| 电力塔简笔画 | 明显非采购/工程意图 | 排除或单独归为图片需求 |
| 电力塔事故 | 负面/新闻意图，通常不适合作为拓展结果 | 电力塔安全规范 |

---

## B2B 使用原则

- 不删除 C 端情绪词能力，但工业词默认减少夸张表达，优先使用参数、认证、工况和采购语言。
- 中文 B2B 重点覆盖：厂家、报价、批发、参数、安装、维修、认证、案例。
- LSI/语义覆盖词用于内容完整性，不等同于真实搜索关键词；输出时必须包含主关键词。
- 英文词不单独建流程；如果真实搜索来源里有英文词，按同一张表处理。
- 工业品内容要给工程师和采购足够的决策依据：参数表、图纸、证书、案例、交付能力和询盘入口。
