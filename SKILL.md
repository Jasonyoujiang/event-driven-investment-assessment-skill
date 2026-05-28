---
name: event-driven-investment-assessment
description: Use when the user provides a market event, company event, IPO, merger, restructuring, bankruptcy, spin-off, buyback, equity incentive, index rebalance, policy shock, geopolitical event, or asks for 事件驱动投资评估, 事件对某股票影响, 事件驱动分析报告, or a Markdown report assessing impacts on stocks, bonds, commodities, and FX.
---

# 事件驱动投资评估

## Purpose

Use this skill to turn a concrete event into a structured event-driven investment impact report. The report follows:

`事件确认 -> 事件分类 -> 主体关系 -> 传导机制 -> 股票/债券/商品/外汇影响 -> 情景判断 -> 跟踪指标 -> Markdown报告`

Default to concise Chinese. This is investment research support, not investment advice.

## Required Reference

Read `references/event_driven_framework.md` when the user asks for a full report, saved Markdown file, or an event type that is not obvious.

## Trigger Inputs

Proceed directly when the user gives enough to identify both the event and target asset, for example:

- `长鑫科技上市对中际旭创股价的影响`
- `某公司并购对收购方和被收购方股票、债券的影响`
- `指数调仓对某只股票的影响`
- `破产重整对股票和债券的影响`
- `用事件驱动投资评估生成报告`

Ask one short clarification only if the event subject or target asset is ambiguous.

## Data Workflow

1. **Confirm event status**
   - If the user says “最新”“刚刚”“今天”“昨天”“上市”“过会”“公告”“传闻”, verify current status with current sources.
   - Prefer official sources first: exchange, company announcement, regulatory filing, court filing, index provider, central bank, ministry, or official statistics agency.
   - If official source is not easily available, use reputable financial media and clearly mark the source.
   - Record exact date, stage, source, and whether the event is rumor, announced, approved, implemented, or completed.

2. **Identify target asset**
   - For a stock, identify company name, ticker, exchange, industry, current business driver, and whether it is directly or indirectly related to the event.
   - If the user asks only for “股价影响”, still include a short cross-asset section unless they ask for stock-only.

3. **Classify event type**
   - Company special situations: IPO, merger, merger arbitrage, restructuring, asset injection, bankruptcy, default, distressed turnaround, spin-off, divestiture, buyback, insider increase, equity incentive, private placement, rights issue, index inclusion/deletion, control change, litigation, regulatory penalty, earnings warning, special dividend, liquidation.
   - Macro/external events: monetary policy, fiscal stimulus, industrial policy, inflation, growth data, credit data, geopolitical conflict, sanctions, tariffs, export controls, disasters, elections, institutional reform.

4. **Map relationship**
   - Separate direct order/profit impact from sentiment, valuation, funding, supply-chain, and style-rotation impact.
   - Explicitly state whether the event changes the target company's revenue, cost, margin, financing, valuation multiple, liquidity, or risk premium.

5. **Decompose asset impact**
   - Stocks: earnings, valuation, risk appetite, sector rotation, passive flows, dilution, ownership/control.
   - Bonds: rates, credit spread, leverage, liquidity, repayment capacity, recovery value.
   - Commodities: supply, demand, inventory, production capacity, logistics, inflation premium.
   - FX: interest-rate differential, capital flow, trade flow, cross-border M&A or financing demand, risk aversion.

6. **Separate time horizons**
   - Short term: 1-5 trading days; mostly sentiment, liquidity, positioning, and event surprise.
   - Medium term: 1-12 weeks; mostly sector rotation, valuation comparison, announcement follow-through, and data confirmation.
   - Long term: one quarter and beyond; mostly fundamentals, order conversion, margins, capital structure, and industry supply/demand.

7. **Produce the report**
   - If the user asks to create or save a report, save Markdown in the current workspace unless they specify another path.
   - Name files as `<事件>对<标的>影响分析.md` or `<主题>-事件驱动投资评估.md`.
   - Include source links when current web data was used.

## Report Template

```markdown
# <事件>对<标的>的影响分析

> 分析日期：
> 事件状态：
> 研究对象：
> 结论性质：事件驱动分析，不构成投资建议。

## 一、核心结论

**<短期/中期/长期方向判断>**

原因：

1.
2.
3.

## 二、事件拆解

| 项目 | 内容 |
|---|---|
| 事件 |  |
| 事件类型 |  |
| 当前阶段 | 传闻/公告/审核/批准/实施/完成 |
| 直接影响主体 |  |
| 间接影响主体 |  |
| 对研究对象影响性质 | 直接利好/间接利好/中性扰动/负面/不确定 |

## 三、事件主体与研究对象的关系

| 维度 | 事件主体 | 研究对象 | 关系判断 |
|---|---|---|---|
| 所属环节 |  |  |  |
| 核心产品/业务 |  |  |  |
| 需求来源 |  |  |  |
| 股价驱动 |  |  |  |
| 直接订单或财务关系 |  |  |  |

## 四、正面影响

### 1. <正面传导一>

| 传导路径 | 对研究对象的影响 |
|---|---|
|  |  |

### 2. <正面传导二>

## 五、负面或扰动影响

### 1. <风险或扰动一>

| 风险路径 | 对研究对象的影响 |
|---|---|
|  |  |

### 2. <风险或扰动二>

## 六、分情景判断

| 情景 | 事件表现 | 市场反应 | 对研究对象影响 |
|---|---|---|---|
| 乐观情景 |  |  |  |
| 中性情景 |  |  |  |
| 偏负面情景 |  |  |  |
| 极端负面情景 |  |  |  |

## 七、对股票、债券、商品、外汇的影响

| 资产 | 影响路径 | 与研究对象相关性 |
|---|---|---|
| 股票 |  | 高/中/低 |
| 债券 |  | 高/中/低 |
| 商品 |  | 高/中/低 |
| 外汇 |  | 高/中/低 |

## 八、关键观察指标

| 指标 | 为什么重要 |
|---|---|
|  |  |

## 九、最终判断

### 短期

### 中期

### 长期

## 十、一句话结论

**...**

## 十一、数据来源

- ...
```

## Decision Rules

- Always distinguish “已上市” from “过会”“受理”“辅导备案”“提交申请”.
- Do not infer direct benefit from broad theme membership. First prove direct revenue/order/cost/capital-structure linkage.
- If the relationship is indirect, label it as sentiment, valuation, supply-chain, or funding-channel impact.
- If a large IPO or refinancing event is involved, discuss both theme validation and funding diversion.
- If the target stock is high-position/high-valuation, discuss profit-taking and style rotation risk.
- If the event affects one asset class more than others, say so directly instead of forcing symmetry.
- Use exact dates and source links for current events.
- Lead the chat reply with the saved report path and the one-line conclusion.

## Output Rules

- Use Markdown tables for event breakdown, relationship mapping, scenario analysis, and cross-asset impact.
- Keep the chat response short; put the full analysis in the saved Markdown report when a file is requested.
- Include a disclaimer that the report is research support and not investment advice.
- If current data cannot be verified, clearly label assumptions and do not present them as facts.
