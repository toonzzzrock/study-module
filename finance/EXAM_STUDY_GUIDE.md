# BAS357 Final Exam Study Guide
### Topics: Financial Statement Analysis | Break-Even & Sensitivity Analysis | Risk Analysis
> Written for zero prior finance knowledge. Every formula is explained variable-by-variable. All worked examples are drawn from actual course exercises and solutions.

---

## TABLE OF CONTENTS
1. [Foundations: What Are Financial Statements?](#1-foundations-what-are-financial-statements)
2. [Financial Statement Analysis — Tools & Techniques](#2-financial-statement-analysis--tools--techniques)
3. [Financial Ratios — Full Reference](#3-financial-ratios--full-reference)
4. [Break-Even Point & CVP Analysis](#4-break-even-point--cvp-analysis)
5. [Sensitivity Analysis](#5-sensitivity-analysis)
6. [Risk Analysis](#6-risk-analysis)
7. [Terminology / Synonym Cheat Sheet](#7-terminology--synonym-cheat-sheet)
8. [Exam Tactics & Common Traps](#8-exam-tactics--common-traps)

---

## 1. Foundations: What Are Financial Statements?

### Three types of financial statements used in this course

| Statement | What it shows | Key line items |
|---|---|---|
| **Income Statement** | Revenue and expenses over a period (e.g. a year) | Sales/Revenue, Cost of Goods Sold (COGS), Gross Profit, Operating Expenses, Net Income |
| **Balance Sheet** | Snapshot of assets, liabilities, and equity at one date | Current Assets, Non-Current Assets, Current Liabilities, Long-Term Liabilities, Stockholders' Equity |
| **Statement of Cash Flows** | Where cash came from and where it went | Operating, Investing, Financing activities |

### Key balance sheet equation (always true)
```
Assets = Liabilities + Stockholders' Equity
```

### Multiple-step vs. Single-step Income Statement

**Multiple-step** (more detail — used in this course):
```
Sales (Net)
- Cost of Goods Sold
= Gross Profit / Gross Margin
- Operating Expenses (Selling, G&A, Depreciation)
= Income from Operations (Operating Income / EBIT)
+/- Other revenues/gains, Other expenses/losses
= Income Before Taxes
- Income Taxes
= Net Income
```

**Single-step**: All revenues grouped together, all expenses grouped together. Net Income is the same.

### Classified vs. Comparative vs. Consolidated

- **Classified**: Items grouped by type (Current vs. Non-Current). Standard format.
- **Comparative**: Two or more years shown side by side — required for trend analysis.
- **Consolidated**: Parent + subsidiary combined as if one company.

---

## 2. Financial Statement Analysis — Tools & Techniques

### 2.1 Dollar and Percentage Changes (Horizontal Analysis)

**What it is**: Compare one line item from two different years to see how much it changed.

**When to use**: Spotting big jumps or drops between years.

```
Dollar Change = Analysis Period Amount − Base Period Amount

Percentage Change = (Dollar Change ÷ Base Period Amount) × 100%
```

- **Analysis Period** = the newer (current) year
- **Base Period** = the older year
- A **negative dollar change** means the value fell.
- If Base Period = 0, percentage change is **undefined / not calculable** — do not attempt division by zero.

#### Worked Example (Exercise 1 — Wiley Company)

| Item | 2025 | 2024 | Dollar Change | % Change |
|---|---|---|---|---|
| Accounts Receivable | $126,000 | $160,000 | −$34,000 | −21% |
| Marketable Securities | $0 | $250,000 | −$250,000 | −100% |
| Retained Earnings | $80,000 | $50,000 | +$30,000 | +60% |
| Notes Receivable | $120,000 | $140,000 | −$20,000 | −14% |
| Notes Payable | $890,000 | $800,000 | +$90,000 | +11% |
| Cash | $84,000 | $80,000 | +$4,000 | +5% |
| Sales | $970,000 | $910,000 | +$60,000 | +7% |

**Step-by-step for Accounts Receivable**:
1. Dollar Change = $126,000 − $160,000 = **−$34,000** (decrease)
2. % Change = (−$34,000 ÷ $160,000) × 100% = **−21%**

**Gotcha**: When the base period is zero (Marketable Securities 2024 → 2025 going from $250k to $0), the change is −100%. If it goes FROM zero, percentage change cannot be computed.

---

### 2.2 Trend Percentages

**What it is**: Express each year relative to a base year = 100%, to reveal long-run patterns.

```
Trend % = (Analysis Period Amount ÷ Base Period Amount) × 100%
```

- The **base year always = 100%**.
- A trend % above 100% means growth from base year; below 100% means decline.

#### Worked Example (Exercise 2 — Lopez Plumbing, base year = 2021)

| Item | 2021 | 2022 | 2023 | 2024 | 2025 |
|---|---|---|---|---|---|
| Sales ($000) | $50,000 | $59,000 | $61,500 | $74,000 | $81,400 |
| Sales Trend % | 100% | 118% | 123% | 148% | 163% |
| COGS ($000) | $30,000 | $37,000 | $40,500 | $48,000 | $58,500 |
| COGS Trend % | 100% | 123% | 135% | 160% | 195% |

**Calculation for 2025 Sales**: ($81,400 ÷ $50,000) × 100% = **163%**

**Interpretation**: Sales grew 63% from 2021 to 2025 — **favorable**. But COGS grew 95% (nearly double) — **unfavorable**, because costs are rising faster than sales, squeezing gross profit margin.

---

### 2.3 Component Percentages (Vertical Analysis / Common-Size Statements)

**What it is**: Express each line as a percentage of a base figure. Allows comparison across companies of different sizes.

```
Component % = (Analysis Amount ÷ Base Amount) × 100%
```

| Financial Statement | Base Amount |
|---|---|
| Balance Sheet | Total Assets |
| Income Statement | Net Sales / Revenue |

#### Worked Example (Exercise 3 — Price Company Income Statement)

| Item | 2025 ($) | 2025 (%) | 2024 ($) | 2024 (%) |
|---|---|---|---|---|
| Sales | $500,000 | 100% | $400,000 | 100% |
| Cost of Goods Sold | $330,000 | 66% | $268,000 | 67% |
| Gross Profit | $170,000 | 34% | $132,000 | 33% |
| Operating Expenses | $125,000 | 25% | $116,000 | 29% |
| Net Income | $45,000 | 9% | $16,000 | 4% |

**Calculation (2025 COGS)**: ($330,000 ÷ $500,000) × 100% = **66%**

**Interpretation**: All changes are **favorable**. COGS as a % of sales fell (66% vs 67% — better), operating expenses fell from 29% to 25%, and net income jumped from 4 cents to 9 cents per dollar of sales.

---

## 3. Financial Ratios — Full Reference

Ratios compare two numbers from financial statements to give insight into liquidity, efficiency, leverage, and profitability.

**General rule**: Always know WHAT goes in the numerator vs. denominator, and WHAT it measures.

---

### 3.1 Liquidity Ratios (Can the company pay short-term debts?)

#### Working Capital
```
Working Capital = Current Assets − Current Liabilities
```
A positive number means more short-term assets than short-term debts. Not a ratio — it's a dollar amount.

**Example (Babson Builders)**:  
Working Capital = $65,000 − $42,000 = **$23,000**

---

#### Current Ratio
```
Current Ratio = Current Assets ÷ Current Liabilities
```
Measures ability to cover short-term debts with short-term assets. Higher = more liquid.  
Rule of thumb: ≥ 2.0 is generally healthy, but industry varies.

**Example**: $65,000 ÷ $42,000 = **1.55 : 1**

---

#### Quick Ratio (Acid-Test Ratio)
```
Quick Ratio = Quick Assets ÷ Current Liabilities

Quick Assets = Cash + Marketable Securities + Accounts Receivable (net)
```
Excludes inventory and prepaid expenses (hard to convert to cash quickly). More conservative than current ratio.

**Example**: Quick Assets = $30,000 (cash) + $20,000 (AR) = $50,000  
Quick Ratio = $50,000 ÷ $42,000 = **1.19 : 1**

**Gotcha**: Prepaid expenses and inventory are NOT quick assets even though they appear in current assets.

---

#### Exercise 4 (Roy's Toys) Full Worked Solution

Given: Cash & ST Investments = $47.3M, Receivables = $159.7M, Inventories = $72.3M,  
Prepaid = $32.0M, Current Liabilities = $130.1M

**(1) Quick Assets** = $47.3 + $159.7 = **$207.0M**  
**(2) Total Current Assets** = $207.0 + $72.3 + $32.0 = **$311.3M**

**(b1) Quick Ratio** = $207.0 ÷ $130.1 = **1.6 : 1**  
**(b2) Current Ratio** = $311.3 ÷ $130.1 = **2.4 : 1**  
**(b3) Working Capital** = $311.3 − $130.1 = **$181.2M**

---

### 3.2 Activity / Efficiency Ratios (How well does the company use its assets?)

#### Accounts Receivable Turnover
```
AR Turnover = Net Sales (on account) ÷ Average Accounts Receivable

Average AR = (Beginning AR + Ending AR) ÷ 2
```
Measures how many times per year the company collects its receivables. Higher = faster collection = better.

**Example (Babson Builders)**:  
Average AR = ($17,000 + $20,000) ÷ 2 = $18,500  
AR Turnover = $500,000 ÷ $18,500 = **27.03 times**

**Gotcha**: Use NET sales (after returns), not gross sales. Use CREDIT sales if given separately.

---

#### Inventory Turnover
```
Inventory Turnover = Cost of Goods Sold ÷ Average Inventory

Average Inventory = (Beginning Inventory + Ending Inventory) ÷ 2
```
How many times inventory is sold and replaced per year. Higher = faster-moving stock.

**Example**: Average Inventory = ($10,000 + $12,000) ÷ 2 = $11,000  
Inventory Turnover = $140,000 ÷ $11,000 = **12.73 times**

**Gotcha**: Use COGS in the numerator (not sales). Inventory is valued at cost.

---

#### Days in Receivables / Days in Inventory (common extensions)
```
Days to Collect = 365 ÷ AR Turnover
Days to Sell = 365 ÷ Inventory Turnover
```

---

### 3.3 Profitability Ratios (Is the company earning enough?)

#### Gross Profit Rate (Gross Margin %)
```
Gross Profit Rate = Gross Profit ÷ Net Sales × 100%
```
What % of each sales dollar remains after paying for the product itself.

**Example (Walgreen 2025)**: $20,342 ÷ $71,633 = **28.4%**

---

#### Net Profit Margin (Net Income %)
```
Net Profit Margin = Net Income ÷ Net Sales × 100%
```
What % of each sales dollar is kept as profit after ALL costs.

**Example (Walgreen 2025)**: $2,127 ÷ $71,633 = **3.0%** (down from 3.8% in 2024 — unfavorable)

---

#### Earnings Per Share (EPS)
```
EPS = Net Income ÷ Average Number of Common Shares Outstanding
```
Profit attributed to each share of stock.

**Example (Babson)**: $53,690 ÷ 27,400 shares = **$1.96 per share**

---

#### Price-Earnings Ratio (P/E Ratio)
```
P/E = Current Market Price per Share ÷ EPS
```
How much investors pay per dollar of earnings. Higher P/E = market expects higher growth.

**Example**: $15.25 ÷ $1.96 = **7.78**

---

#### Return on Assets (ROA)
```
ROA = Net Income ÷ Average Total Assets × 100%

Average Total Assets = (Beginning Total Assets + Ending Total Assets) ÷ 2
```
Best overall measure of profitability — how efficiently assets generate income.

**Example (Babson)**: $53,690 ÷ [($300,000 + $346,390) ÷ 2] = $53,690 ÷ $323,195 = **16.61%**

**Gotcha**: Always use AVERAGE assets (average of beginning and ending), not just ending assets. Unless the problem says "use year-end amounts" (as in Exercise 5).

---

#### Return on Equity (ROE)
```
ROE = Net Income ÷ Average Total Stockholders' Equity × 100%
```
How well the company uses owners' money to generate profit.

**Example**: $53,690 ÷ [($180,000 + $234,390) ÷ 2] = $53,690 ÷ $207,195 = **25.91%**

---

#### Dividend Yield
```
Dividend Yield = Dividends per Share ÷ Market Price per Share × 100%
```
Cash return to shareholders from dividends based on current stock price.

**Example**: $1.50 ÷ $15.25 = **9.84%**

---

### 3.4 Leverage / Solvency Ratios (Can the company pay long-term debts?)

#### Debt Ratio
```
Debt Ratio = Total Liabilities ÷ Total Assets × 100%
```
Percentage of assets financed by creditors. **Lower = safer for creditors**.

**Example**: $112,000 ÷ $346,390 = **32.33%**

---

#### Times Interest Earned (Interest Coverage Ratio)
```
Times Interest Earned = EBIT ÷ Annual Interest Expense

EBIT = Earnings Before Interest and Taxes
     = Operating Income (income before subtracting interest and taxes)
```
How many times over the company can pay its interest expense from operating income. Higher = safer.

**Example**: $84,000 ÷ $7,300 = **11.5 times**

---

### 3.5 Market Value Ratios (Summary Table)

| Ratio | Formula | What it measures |
|---|---|---|
| EPS | Net Income ÷ Avg. Shares | Profit per share |
| P/E | Market Price ÷ EPS | Market premium over earnings |
| Dividend Yield | Dividend/share ÷ Market Price | Cash yield to shareholders |
| Book Value per Share | Total Equity ÷ Shares Outstanding | Net assets per share |

---

### 3.6 DuPont Analysis

DuPont breaks ROE into three drivers:

```
ROE = Net Profit Margin × Asset Turnover × Equity Multiplier

Where:
  Net Profit Margin  = Net Income ÷ Sales
  Asset Turnover     = Sales ÷ Average Total Assets
  Equity Multiplier  = Average Total Assets ÷ Average Stockholders' Equity
```

**Why useful**: If ROE is low, DuPont shows whether the problem is low margins, slow asset use, or low leverage.

**Quick check**: Net Profit Margin × Asset Turnover = ROA. Then ROA × Equity Multiplier = ROE.

---

### 3.7 Complete Ratio Summary Table

| Category | Ratio | Formula |
|---|---|---|
| Liquidity | Working Capital | CA − CL |
| Liquidity | Current Ratio | CA ÷ CL |
| Liquidity | Quick Ratio | Quick Assets ÷ CL |
| Activity | AR Turnover | Net Sales ÷ Avg. AR |
| Activity | Inventory Turnover | COGS ÷ Avg. Inventory |
| Activity | Asset Turnover | Sales ÷ Avg. Total Assets |
| Profitability | Gross Profit Rate | Gross Profit ÷ Sales |
| Profitability | Net Profit Margin | Net Income ÷ Sales |
| Profitability | ROA | Net Income ÷ Avg. Total Assets |
| Profitability | ROE | Net Income ÷ Avg. Equity |
| Profitability | EPS | Net Income ÷ Avg. Shares |
| Market | P/E | Market Price ÷ EPS |
| Market | Dividend Yield | Div./Share ÷ Market Price |
| Leverage | Debt Ratio | Total Liabilities ÷ Total Assets |
| Leverage | Times Interest Earned | EBIT ÷ Interest Expense |
| Leverage | Equity Multiplier | Total Assets ÷ Total Equity |

---

### Exercise 5 (Walgreen) — Full Worked Solution

Given data (2025 / 2024): Quick Assets $3,464 / $4,053; Current Assets $10,760 / $12,322; Current Liabilities $8,722 / $8,083; Net Sales $71,633 / $72,184; Gross Profit $20,342 / $20,492; Net Earnings $2,127 / $2,714; Total Assets $33,462 / $27,454; Equity $18,236 / $14,847

**Part a — Liquidity (2025 / 2024)**:
- Working Capital: $10,760 − $8,722 = **$2,038M** / $12,322 − $8,083 = **$4,239M**
- Current Ratio: $10,760 ÷ $8,722 = **1.23** / $12,322 ÷ $8,083 = **1.52**
- Quick Ratio: $3,464 ÷ $8,722 = **0.40** / $4,053 ÷ $8,083 = **0.50**

**Part b**: Liquidity deteriorated. Working capital fell $2.2B, current ratio dropped from 1.52 to 1.23, quick ratio from 0.50 to 0.40. Concerning.

**Part c — % change (2025 vs 2024)**:
- Net Sales: ($71,633 − $72,184) ÷ $72,184 = **−0.8%**
- Net Income: ($2,127 − $2,714) ÷ $2,714 = **−21.6%**

**Part d — Profitability (2025 / 2024)**:
- Gross Profit Rate: $20,342 ÷ $71,633 = **28.4%** / $20,492 ÷ $72,184 = **28.4%**
- Net Income %: $2,127 ÷ $71,633 = **3.0%** / $2,714 ÷ $72,184 = **3.8%**
- ROA: $2,127 ÷ $33,462 = **6.4%** / $2,714 ÷ $27,454 = **9.9%**
- ROE: $2,127 ÷ $18,236 = **11.7%** / $2,714 ÷ $14,847 = **18.3%**

**Part e**: Gross profit rate held steady (28.4% both years), but net income crashed 21.6% on only a 0.8% sales decline — meaning expenses (non-COGS) rose significantly. All profitability indicators declined.

---

## 4. Break-Even Point & CVP Analysis

### 4.1 Core Concepts

**Cost-Volume-Profit (CVP) analysis** is a framework to understand how changes in costs, volume (units sold), and prices affect profit. It answers: "How much do we need to sell to survive or hit our target?"

#### Cost behavior — the foundation

| Type | Per Unit | Total |
|---|---|---|
| **Variable Cost** | Constant (same per unit always) | Changes with volume |
| **Fixed Cost** | Decreases as volume rises | Constant (doesn't change with volume) |
| **Semi-variable / Mixed** | Has both a fixed component and a variable component |

**Examples**:
- Variable: raw materials, direct labor, sales commissions
- Fixed: rent, manager salary, insurance, depreciation
- Mixed: electricity bill (base charge = fixed, usage = variable)

---

### 4.2 Contribution Margin

**What it is**: The amount remaining from each sale after paying variable costs — this amount "contributes" to covering fixed costs and then profit.

```
Unit Contribution Margin (UCM) = Unit Selling Price − Unit Variable Cost

Contribution Margin Ratio (CMR) = UCM ÷ Unit Selling Price
                                 = Total Contribution Margin ÷ Total Sales
```

**Plain English**: If you sell a product for $50 and it costs $30 in variable costs, you have $20 left to help pay rent, salaries, etc. That $20 is the contribution margin per unit.

#### Worked Example (from class slides — Speedo bikes):

| | Total | Per Unit | % |
|---|---|---|---|
| Sales (500 bikes) | $250,000 | $500 | 100% |
| Variable Costs | $150,000 | $300 | 60% |
| Contribution Margin | $100,000 | $200 | 40% |
| Fixed Costs | $80,000 | | |
| Operating Income | $20,000 | | |

UCM = $500 − $300 = **$200**  
CMR = $200 ÷ $500 = **40%**

---

### 4.3 Break-Even Point (BEP)

**What it is**: The exact volume at which total revenue = total costs → profit = zero. Below BEP = loss; above BEP = profit.

```
BEP (Units) = Fixed Costs ÷ Unit Contribution Margin

BEP (Dollars) = Fixed Costs ÷ Contribution Margin Ratio
```

#### Worked Example (ABC Co. from slides):
- Selling price = $5.00, Variable cost = $3.00, Fixed costs = $200,000
- UCM = $5.00 − $3.00 = $2.00
- CMR = $2.00 ÷ $5.00 = 0.40 (40%)

**BEP (Units)** = $200,000 ÷ $2.00 = **100,000 units**  
**BEP (Dollars)** = $200,000 ÷ 0.40 = **$500,000**

**Verify**: 100,000 × $5.00 = $500,000 ✓

---

### 4.4 Target Profit

Extend the BEP formula by adding the target operating income:

```
Units for Target Profit = (Fixed Costs + Target Operating Income) ÷ UCM

Dollar Sales for Target Profit = (Fixed Costs + Target Operating Income) ÷ CMR
```

#### Worked Example (ABC Co. — target income $40,000):
Units = ($200,000 + $40,000) ÷ $2.00 = $240,000 ÷ $2.00 = **120,000 units**  
Dollar Sales = ($200,000 + $40,000) ÷ 0.40 = **$600,000**

---

### 4.5 Margin of Safety

**What it is**: How far sales can fall before the company hits break-even. A buffer zone.

```
Margin of Safety (dollars) = Actual Sales − Break-Even Sales

Margin of Safety % = Margin of Safety ÷ Actual Sales × 100%

Operating Income = Margin of Safety × CMR
```

#### Example:
Sales = $100,000, BEP = $80,000, CMR = 40%  
Margin of Safety = $100,000 − $80,000 = **$20,000**  
Operating Income = $20,000 × 0.40 = **$8,000** ✓ (verify against income statement)

---

### 4.6 Change in Operating Income

Once past break-even, each extra dollar of contribution margin IS operating income:

```
Change in Operating Income = Change in Sales Volume × CMR
```

**Example**: Sales increase by $15,000, CMR = 40%  
Change in OI = $15,000 × 0.40 = **$6,000**

---

### 4.7 Degree of Operating Leverage (DOL)

**What it is**: A multiplier — for every 1% increase in sales, how many % does operating income increase?

```
DOL = Contribution Margin ÷ Operating Income
    = (Sales − Variable Costs) ÷ (Sales − Variable Costs − Fixed Costs)
```

**Why it matters**: High fixed costs = high DOL = profits swing dramatically with sales changes. Risky in downturns, powerful in upturns.

**Example (Speedo bikes)**: CM = $100,000, OI = $20,000  
DOL = $100,000 ÷ $20,000 = **5**  
Interpretation: A 10% increase in sales → 50% increase in operating income.

---

### 4.8 Multi-Product CVP (Sales Mix)

When a company sells multiple products, use the **weighted average CMR** across the product mix.

```
Overall CMR = Total Contribution Margin ÷ Total Sales

BEP (Dollars) = Total Fixed Costs ÷ Overall CMR
```

#### Worked Example (Speedo — Bikes + Carts):

| | Bikes | Carts | Total |
|---|---|---|---|
| Sales | $250,000 (100%) | $300,000 (100%) | $550,000 (100%) |
| Variable Costs | $150,000 (60%) | $135,000 (45%) | $285,000 (52%) |
| Contribution Margin | $100,000 (40%) | $165,000 (55%) | $265,000 (48%) |
| Fixed Costs | | | $170,000 |
| Operating Income | | | $95,000 |

Overall CMR = $265,000 ÷ $550,000 = **48%**  
BEP = $170,000 ÷ 0.48 = **$354,167**

---

### 4.9 Full Course Exercises — Fresno Processing Company

**Setup**: Capacity 20,000 tons/year. Selling price = $200/ton.  
Variable costs: Cottonseed $80 + Processing $26 + Marketing $44 = **$150/ton**  
Fixed costs: Processing $340,000 + Admin $300,000 = **$640,000/year**

**Exercise 1 — Contribution Margin**:
- UCM = $200 − $150 = **$50 per ton**
- CMR = $50 ÷ $200 = **25%**

**Exercise 2 — Break-Even**:
- BEP (Dollars) = $640,000 ÷ 0.25 = **$2,560,000**
- BEP (Tons) = $640,000 ÷ $50 = **12,800 tons**

**Exercise 3 — Target Profit of $240,000**:
- Required CM = $640,000 + $240,000 = $880,000
- Dollar Sales = $880,000 ÷ 0.25 = **$3,520,000**
- Tons = $3,520,000 ÷ $200 = **17,600 tons**

---

### 4.10 Porter Corporation Exercise

**Setup**: Fixed costs = $800,000, Variable cost = $45/unit, CMR = 25%

**Part (a) — Find selling price**:  
Variable cost ratio = 100% − 25% = 75%  
$45 = 75% of selling price → Selling price = $45 ÷ 0.75 = **$60**  
UCM = $60 × 25% = **$15**

**Part (b) — Units for $400,000 income**:  
= ($800,000 + $400,000) ÷ $15 = $1,200,000 ÷ $15 = **80,000 units**

**Part (c) — Dollar sales for $400,000 income**:  
= ($800,000 + $400,000) ÷ 0.25 = **$4,800,000**

---

### 4.11 Jackson Company Exercise

**Setup**: BEP = $24,000 revenue. Variable costs = $0.60 per $1 of sales.

**Part (a) — CMR**:  
CMR = 1 − 0.60 = **40%** (40 cents of every revenue dollar covers fixed costs + profit)

**Part (b) — Fixed Costs**:  
At BEP: Revenue × CMR = Fixed Costs  
$24,000 × 0.40 = **$9,600**

**Part (c) — Sales for $36,000 target income**:  
= ($9,600 + $36,000) ÷ 0.40 = $45,600 ÷ 0.40 = **$114,000**

---

### 4.12 CVP Assumptions (Limitations)

1. Selling price per unit is constant (no discounts for volume).
2. Variable cost per unit is constant.
3. Total fixed costs are constant (within the **relevant range**).
4. Sales mix stays constant (for multi-product).
5. Production = Sales (no inventory buildup).

**Relevant range**: The range of activity where these linear assumptions hold. Outside the range, costs may behave differently.

---

## 5. Sensitivity Analysis

### 5.1 What It Is

Sensitivity analysis answers: "What happens to profit if one variable changes?" You change ONE input at a time and observe the effect on the outcome.

In CVP context: change price, variable cost, fixed cost, or volume and recompute profit.

### 5.2 The Process

1. Start with base case (existing income statement).
2. Change ONE driver (e.g., add advertising = raise fixed costs; cut price = change selling price; change commission structure = change variable cost).
3. Recompute contribution margin and operating income.
4. Compare new income to old income.

### 5.3 Worked Examples (Speedo — from class slides)

**Base case**: 500 bikes, price $500, VC $300/bike, FC $80,000, OI = $20,000

**Scenario A — Spend $12,000 on advertising, volume up 10%**:
- New volume: 550 bikes
- Revenue: 550 × $500 = $275,000
- Variable costs: 550 × $300 = $165,000
- CM: $110,000
- Fixed costs: $80,000 + $12,000 = $92,000
- New OI = $110,000 − $92,000 = **$18,000** → income FELL by $2,000. **Decision: No.**

**Scenario B — Advertising + 10% price cut, volume up 25%**:
- New volume: 625 bikes, new price: $500 × 0.90 = $450
- Revenue: 625 × $450 = $281,250
- Variable costs: 625 × $300 = $187,500
- CM: $93,750
- Fixed costs: $92,000
- New OI = **$1,750** → much worse. **Decision: No.**

**Scenario C — Advertising + price cut + replace $50,000 salary with $25/bike commission, volume up 50%**:
- New volume: 750 bikes, new price $450, new VC: $300 + $25 = $325
- Revenue: 750 × $450 = $337,500
- Variable costs: 750 × $325 = $243,750
- CM: $93,750
- Fixed costs: $92,000 − $50,000 = $42,000
- New OI = **$51,750** → income more than doubled. **Decision: Yes, all three changes together work.**

**Key insight**: Individually the advertising and price cut hurt profitability. Only when combined with the cost structure change (converting fixed salary to variable commission) does the package work. Always evaluate the combined effect.

### 5.4 Sensitivity % Formula

```
% Change in Operating Income = % Change in Sales × DOL

Or more generally:
Sensitivity = (New OI − Old OI) ÷ Old OI × 100%
```

---

## 6. Risk Analysis

### 6.1 What Is Risk?

**Risk** = the possibility that actual outcomes will differ from expected outcomes. In finance, risk is measured as the variability of possible returns — both downside AND upside.

**Risk analysis** = identifying, estimating, and managing potential adverse events before they occur.

### 6.2 Types of Risk Analysis (from class deck)

| Type | What it does |
|---|---|
| **Cost-Benefit Analysis** | Compare financial benefits vs. all costs (financial + non-financial) |
| **Risk-Benefit Analysis** | Rank benefits by likelihood and impact against associated risks |
| **Needs Risk Analysis** | Assess current gaps/deficiencies a company needs to address |
| **Business Impact Analysis** | Estimate how a specific risk event would impact operations day-by-day |
| **Root Cause Analysis** | Find WHY a recurring negative event happens and eliminate the cause |

### 6.3 Quantitative vs. Qualitative Risk Analysis

| | Quantitative | Qualitative |
|---|---|---|
| Approach | Numerical (probabilities, dollar values, statistics) | Descriptive (written definitions, matrices) |
| Tools | Simulation, sensitivity tables, decision trees, scenario analysis | SWOT analysis, cause-and-effect diagrams, decision matrices |
| Output | Range of outcomes with probabilities | Ranked risks with narrative descriptions |

### 6.4 Six Steps of Risk Analysis

1. **Identify Risks** — brainstorm all potential negative events (internal + external).
2. **Identify Uncertainty** — quantify how uncertain each risk is; what range of outcomes is possible.
3. **Estimate Impact** — calculate risk value: **Risk Value = Probability × Cost of Event**
   - Example: 1% chance of $100M loss → Risk Value = $1M
4. **Build Analysis Models** — use scenario analysis, simulation, or decision trees.
5. **Analyze Results** — compare outcomes, probabilities, financial impact.
6. **Implement Solutions** — could mean: doing nothing, buying insurance, changing operations, sharing risk, or divesting.

### 6.5 Expected Value (EV)

**What it is**: The probability-weighted average of all possible outcomes. Tells you the "average" result you'd expect if a scenario played out many times.

```
EV = Σ (Probability_i × Outcome_i)

Where:
  Probability_i = probability of scenario i occurring (must sum to 1.0 = 100%)
  Outcome_i     = value (profit/NPV/cash flow) if scenario i occurs
  Σ             = sum across all scenarios
```

#### Worked Example:
A project has three possible annual returns:

| Scenario | Probability | Return |
|---|---|---|
| Best case (boom) | 30% | $120,000 |
| Normal | 50% | $80,000 |
| Worst case (bust) | 20% | −$10,000 |

EV = (0.30 × $120,000) + (0.50 × $80,000) + (0.20 × −$10,000)  
   = $36,000 + $40,000 − $2,000  
   = **$74,000**

The expected value is $74,000 — the probability-weighted average return.

### 6.6 Variance and Standard Deviation

**Variance** measures how spread out the outcomes are around the expected value. **Standard deviation (σ)** is the square root of variance — in the same units as the original values.

```
Variance (σ²) = Σ [Probability_i × (Outcome_i − EV)²]

Standard Deviation (σ) = √Variance
```

**Using the example above (EV = $74,000)**:

| Scenario | P | Outcome | (Outcome − EV) | (Outcome − EV)² | P × (Outcome − EV)² |
|---|---|---|---|---|---|
| Best | 0.30 | $120,000 | +$46,000 | 2,116,000,000 | 634,800,000 |
| Normal | 0.50 | $80,000 | +$6,000 | 36,000,000 | 18,000,000 |
| Worst | 0.20 | −$10,000 | −$84,000 | 7,056,000,000 | 1,411,200,000 |
| **Total** | 1.00 | | | **Variance =** | **2,064,000,000** |

σ = √2,064,000,000 = **$45,432**

**Interpretation**: On average, outcomes deviate about $45,432 from the expected value of $74,000. Larger σ = more risk.

### 6.7 Coefficient of Variation (CV)

**What it is**: Normalizes risk relative to expected return. Allows comparison of projects with different sizes.

```
CV = Standard Deviation ÷ Expected Value (or Expected Return)
```

Lower CV = less risk per unit of expected return = better risk-adjusted choice.

**Example**: Project A: EV = $74,000, σ = $45,432 → CV = $45,432 ÷ $74,000 = **0.61**  
Project B: EV = $10,000, σ = $8,000 → CV = 0.80

Project A has lower CV → better risk-adjusted return despite higher absolute σ.

**Gotcha**: If two projects have the same expected return, pick the one with lower σ. If they have the same σ, pick the one with higher EV. When both differ, use CV.

### 6.8 Scenario Analysis

**What it is**: Evaluate outcomes under a small number of defined scenarios (typically best case, base/most likely case, worst case). Less data-intensive than simulation.

```
Process:
1. Define scenarios (e.g., pessimistic / base / optimistic)
2. Assign probabilities to each scenario
3. Calculate outcome (NPV, profit, etc.) for each
4. Calculate EV = Σ(P × Outcome)
5. Calculate σ for risk measurement
6. Decision: choose highest EV (or use CV for risk adjustment)
```

**When to use**: When you have a limited number of distinct futures (e.g., regulatory approval yes/no, market grows fast/slowly/not at all).

### 6.9 Simulation (Monte Carlo Analysis)

**What it is**: Generate thousands of random scenarios by assigning probability distributions to each uncertain variable, then compute outcomes for all combinations.

**Result**: A full probability distribution of outcomes (e.g., "there's an 80% probability NPV > 0").

**When to use**: When multiple variables are uncertain simultaneously and you want a full risk picture.

**Limitation**: Requires software (Excel add-ins, etc.) and assumes you know the correct probability distributions.

### 6.10 Decision Trees

**What it is**: A diagram showing sequential decisions and chance events, with probabilities and payoffs at each branch. Roll back through the tree using expected values.

```
Structure:
- Square □ = Decision node (you choose which branch)
- Circle ○ = Chance node (probability determines which branch)
- At each chance node: EV = Σ(P × Payoff)
- At each decision node: Choose branch with highest EV (or lowest cost)
```

#### Worked Example:

A company can launch Product A or Product B.

**Product A**:
- High demand (60%): profit = $500,000
- Low demand (40%): profit = $100,000
- EV(A) = (0.60 × $500,000) + (0.40 × $100,000) = $300,000 + $40,000 = **$340,000**

**Product B**:
- High demand (40%): profit = $700,000
- Low demand (60%): profit = $50,000
- EV(B) = (0.40 × $700,000) + (0.60 × $50,000) = $280,000 + $30,000 = **$310,000**

**Decision**: Launch Product A (EV $340,000 > $310,000).

**Multi-stage trees**: Work backwards (right to left). Calculate EV at rightmost chance nodes first, then use those as payoffs for earlier decision nodes.

### 6.11 Expected NPV

```
Expected NPV = Σ (Probability_i × NPV_i)

Where NPV_i = Net Present Value if scenario i occurs
```

Used when a project's cash flows are uncertain. A positive expected NPV generally means "accept the project."

### 6.12 Risk Analysis Advantages and Disadvantages

**Advantages**:
- Forces managers to think ahead about what could go wrong.
- Quantifies impact of risks in dollar terms.
- Detects early warning signs; improves controls.
- Guides resource allocation to highest-risk areas.

**Disadvantages**:
- Relies heavily on estimates (garbage in, garbage out).
- Cannot predict truly unpredictable "black swan" events.
- May underestimate risk magnitude, creating overconfidence.
- Time-consuming and potentially expensive to implement properly.

### 6.13 Risk Mitigation Options

After analysis, management can:
- **Accept** the risk (do nothing, budget for it)
- **Avoid** the risk (don't pursue the project)
- **Reduce** the risk (add controls, change design)
- **Transfer** the risk (buy insurance, use derivatives/hedging)
- **Share** the risk (joint venture, partnership)

---

## 7. Terminology / Synonym Cheat Sheet

This is critical — exams often use different words for the same concept.

| Term used in exam | Synonyms / Also called |
|---|---|
| **Sales / Revenue** | Net sales, Revenue, Turnover (British), Top line |
| **Cost of Goods Sold (COGS)** | Cost of sales, Cost of merchandise sold |
| **Gross Profit** | Gross margin |
| **Operating Income** | Income from operations, EBIT (Earnings Before Interest & Taxes), Net operating income |
| **Net Income** | Net profit, Net earnings, Bottom line |
| **Contribution Margin** | Marginal income, CM |
| **Contribution Margin Ratio** | CMR, P/V ratio (profit-volume ratio), Contribution ratio |
| **Break-Even Point** | BEP, zero-profit point |
| **Fixed Costs** | Period costs, Overhead (sometimes), FC |
| **Variable Costs** | Direct costs (sometimes), VC |
| **Activity Ratios** | Efficiency ratios, Turnover ratios |
| **Leverage Ratios** | Solvency ratios, Debt ratios, Gearing ratios |
| **Liquidity Ratios** | Short-term solvency ratios |
| **Accounts Receivable Turnover** | Debtor turnover |
| **Inventory Turnover** | Stock turnover |
| **Times Interest Earned** | Interest coverage ratio |
| **Return on Assets** | ROA, Return on investment (ROI) sometimes |
| **Stockholders' Equity** | Shareholders' equity, Owners' equity, Net assets, Book value |
| **Market Price per Share** | Stock price, Share price |
| **Earnings Per Share** | EPS |
| **Standard Deviation** | σ (sigma), measure of spread |
| **Coefficient of Variation** | CV, risk per unit of return |
| **Expected Value** | EV, weighted average outcome, mean |
| **Relevant Range** | Normal operating range |
| **Common-Size Statement** | Component percentage, Vertical analysis |
| **Horizontal Analysis** | Dollar/percentage change analysis |
| **Trend Analysis** | Trend percentages |
| **Sunk Cost** | Already spent — NOT included in future decisions |
| **Incremental / Marginal** | The CHANGE caused by one more unit or one decision |

---

## 8. Exam Tactics & Common Traps

### 8.1 Big-Picture Strategy

1. **Read the whole question first** before calculating. Identify: What ratio/technique is being tested? What information is given vs. what must be derived?
2. **Label every number** with units and what it represents as you write it.
3. **Check your ratio direction**: More is better for turnover ratios and profitability ratios. Less is better for debt ratio. Context matters.
4. **Verify with a sanity check**: Does the answer make sense? A quick ratio of 150 is impossible. An ROA of 200% is suspicious.

### 8.2 The Most Common Traps

#### Trap 1: Using wrong "average" for denominator
- ROA, ROE, AR Turnover, Inventory Turnover all use **AVERAGES** (beginning + ending ÷ 2).
- If the problem says "use year-end figures," use only the ending balance. Read carefully.

#### Trap 2: Confusing Sales with Credit Sales for AR Turnover
- AR Turnover strictly = **credit sales** ÷ average AR.
- If only "net sales" is given, use that (it's a simplification the exam accepts).

#### Trap 3: Inventory in Quick Ratio
- Inventory is NOT a quick asset. Prepaid expenses are NOT quick assets.
- Quick Assets = Cash + Marketable Securities + Accounts Receivable only.

#### Trap 4: COGS vs. Sales in Inventory Turnover
- Always use **COGS** in numerator of inventory turnover. Sales is used for AR turnover.

#### Trap 5: Fixed vs. Variable Cost Misclassification
- Stepped/stair-step costs look fixed but jump at capacity thresholds — treat as fixed within relevant range.
- Salary with commissions = mixed cost (semi-variable). Separate the fixed and variable portions.

#### Trap 6: Division by Zero / Undefined Percentage Change
- If base period value = 0 (e.g., a line item that didn't exist last year), percentage change is **not calculable**. Write "N/A" or "undefined."

#### Trap 7: Negative Contribution Margin
- If variable cost per unit > selling price, UCM is negative. Every unit sold increases the loss. Stop production immediately — this is never fixed by selling more.
- In BEP formula with negative UCM, the formula gives a negative number — there IS no break-even point because losses grow with volume.

#### Trap 8: Sunk Costs in Decision Making
- Costs already incurred (sunk costs) should NEVER affect forward-looking decisions. If the exam gives historical development costs and asks about proceeding with a project, ignore sunk costs. Only incremental future costs matter.

#### Trap 9: BEP formula uses OPERATING income, not Net Income
- Fixed costs, CM, and BEP all relate to **operating income** (before interest and taxes). Do not use net income in the BEP numerator.

#### Trap 10: Target Profit includes operating income only
- When the question says "target operating income of $X," plug that X into the formula directly.
- If it says "target net income after tax," you must gross it up: Required OI = Net Income ÷ (1 − Tax Rate).

#### Trap 11: Sensitivity — always rebuild the income statement
- Don't just estimate. Recalculate revenue, variable costs, CM, fixed costs, and operating income from scratch under the new scenario. Small errors compound.

#### Trap 12: Multi-product BEP is in dollars, not units
- You cannot get a single "units" BEP for multiple products with different prices. Always compute the BEP in **sales dollars** using the blended CMR.

#### Trap 13: EV is not guaranteed
- Expected value is a long-run average, not a certain outcome. The project could still go bust even with positive EV.

#### Trap 14: Higher DOL = higher risk
- A company with high fixed costs (high DOL) will see profits swing more violently. In a downturn, it's dangerous. In an upturn, it's powerful. The exam may ask you to identify which company is riskier based on cost structure.

### 8.3 Formula Quick-Access

```
# LIQUIDITY
Current Ratio       = Current Assets ÷ Current Liabilities
Quick Ratio         = (Cash + Mkt Sec + AR) ÷ Current Liabilities
Working Capital     = Current Assets − Current Liabilities

# ACTIVITY
AR Turnover         = Net Sales ÷ Average AR
Inventory Turnover  = COGS ÷ Average Inventory

# PROFITABILITY
Gross Profit Rate   = Gross Profit ÷ Sales
Net Profit Margin   = Net Income ÷ Sales
ROA                 = Net Income ÷ Average Total Assets
ROE                 = Net Income ÷ Average Equity
EPS                 = Net Income ÷ Average Shares

# MARKET
P/E Ratio           = Market Price ÷ EPS
Dividend Yield      = Dividends/Share ÷ Market Price

# LEVERAGE
Debt Ratio          = Total Liabilities ÷ Total Assets
Times Interest Earned = EBIT ÷ Interest Expense

# ANALYSIS TOOLS
% Change            = (Analysis − Base) ÷ Base × 100%
Trend %             = Analysis ÷ Base × 100%
Component %         = Item ÷ Base Amount × 100%

# CVP / BEP
UCM                 = Selling Price − Variable Cost per Unit
CMR                 = UCM ÷ Selling Price
BEP (units)         = Fixed Costs ÷ UCM
BEP (dollars)       = Fixed Costs ÷ CMR
Target (units)      = (Fixed Costs + Target OI) ÷ UCM
Target (dollars)    = (Fixed Costs + Target OI) ÷ CMR
Margin of Safety    = Actual Sales − BEP Sales
DOL                 = Total CM ÷ Operating Income

# RISK
EV                  = Σ(P × Outcome)
Variance            = Σ[P × (Outcome − EV)²]
Std Dev (σ)         = √Variance
CV                  = σ ÷ EV
Risk Value          = Probability × Cost of Event
```

### 8.4 Unit Check Protocol

Before submitting any answer:
1. Is the unit correct? (ratio = unitless, dollar amount = $, percentage = %, turnover = times)
2. Is the sign correct? (losses are negative, decreases in ratios may signal problems)
3. Are you using the right base? (BEP needs Total Fixed Costs, not partial; ROA needs average assets)
4. Does the number make business sense? (a company with $500M revenue cannot have $50B inventory turnover)

### 8.5 Which Tool/Formula to Use — Decision Guide

| Question type | Tool to use |
|---|---|
| "How much did X change from last year?" | Dollar & Percentage Change (Horizontal) |
| "Is X growing faster than Y over 5 years?" | Trend Percentages |
| "What % of sales is each expense?" | Common-Size (Vertical Analysis) |
| "Can the company pay short-term debts?" | Current Ratio, Quick Ratio, Working Capital |
| "How fast does the company collect money?" | AR Turnover |
| "How fast does inventory move?" | Inventory Turnover |
| "Is the company profitable?" | ROA, ROE, Net Profit Margin, Gross Profit Rate |
| "Is debt level safe?" | Debt Ratio, Times Interest Earned |
| "How many units to not lose money?" | BEP in Units |
| "How much revenue to not lose money?" | BEP in Dollars |
| "How many units/$ to hit profit target?" | Target Profit formula |
| "How safe are we above break-even?" | Margin of Safety |
| "What if we change price/cost/volume?" | Sensitivity Analysis (rebuild I/S) |
| "What's the probability-weighted return?" | Expected Value |
| "How risky is the project?" | Standard Deviation, CV |
| "Which decision at each stage?" | Decision Tree (roll back from right) |

---

*End of study guide. All content derived from BAS357 Class 9/10, 11/12, 13/14 slides plus all exercise and solution sets.*
