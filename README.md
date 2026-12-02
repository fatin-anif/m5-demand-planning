# Demand Planning Case Study: Walmart M5 (FOODS_3, Store CA_1)

An end-to-end demand planning project built in **Excel (Power Query)** and **Power BI**: data preparation, ABC/XYZ segmentation, stockout cleaning, weekly forecasting, accuracy measurement (MAPE, bias, forecast value add), event and price analysis, and a mock monthly demand review.

![Forecast accuracy dashboard](images/dashboard.png)

---

## 1. Problem
A retailer needs reliable weekly forecasts so it orders the right amount of stock: too much ties up cash and creates waste, too little means empty shelves and lost sales.

This project answers four questions a demand planner faces every month:
1. **Which products matter most, and which are hardest to forecast?**
2. **How accurate are simple forecasting methods, and do they beat a naive forecast?**
3. **Why did the biggest misses happen?**
4. **What should the business change next month?**

## 2. Data
- **Source:** [M5 Forecasting – Accuracy](https://www.kaggle.com/competitions/m5-forecasting-accuracy) (Kaggle), daily Walmart unit sales, 2011–2016.
- **Files used:** `sales_train_evaluation.csv`, `calendar.csv`, `sell_prices.csv`.
- **Scope:** store **CA_1**, department **FOODS_3** (823 products).
- **Analysis window:** 52 full weeks, 23 May 2015 – 14 May 2016.
- Raw data is not included in this repository (Kaggle competition rules). Download it from the link above.

## 3. Tools
Excel (Power Query, pivot tables, XLOOKUP, SUMIFS/AVERAGEIFS, FILTER), Power BI (Power Query, DAX measures, data modelling, conditional formatting).

## 4. Method

### Step 1: Data preparation (Power Query)
- Filtered to CA_1 / FOODS_3 and **unpivoted** 1,941 daily columns into rows (item | day | units).
- Joined the calendar and aggregated to **Walmart weeks (Saturday–Friday)**, then joined weekly prices to calculate revenue.
- **Check:** 228,794 rows = 823 products × 278 weeks, so no rows lost or duplicated.
- Excluded the final **partial week** (only 2 days of data).

### Step 2: ABC / XYZ segmentation
- **ABC (value):** products ranked by revenue over 52 weeks. A = top 80% of revenue, B = next 15%, C = last 5%.
  - Result: A 328, B 257, C 238 products. **40% of products generate 80% of revenue** (flatter than the classic 80/20, typical for grocery).
- **XYZ (predictability):** coefficient of variation (std dev ÷ mean) of weekly units. X < 0.5, Y 0.5–1.0, Z > 1.0.
  - Weeks before a product was listed (no price) were excluded.
- **Sample:** 21 products, the highest-revenue items in each of the 9 segments (3 per A segment, 2 per B and C segment).

### Step 3: Data cleaning (stockouts)
Sales are not the same as demand: an empty shelf records zero sales even when customers want the product.
- **Rule:** a week is flagged as a stockout if units fall below **30% of the trailing 8-week average**, and that average is at least 5 units/week.
- Flagged weeks are removed before forecasting and before measuring accuracy.

### Step 4: Forecasting
- **Methods:** Naive (last week), 4-week moving average (MA4), 8-week moving average (MA8), simple exponential smoothing (SES, α = 0.3).
- **One-week-ahead** forecasts, each using only weeks before it.
- **Train:** 23 May 2015 – 13 Feb 2016 · **Test (holdout):** 13 weeks, 20 Feb – 14 May 2016.

### Step 5: Accuracy measurement
- **MAPE:** average absolute % error (test weeks with sales, stockout weeks excluded). Lower is better.
- **Bias %:** total forecast ÷ total actual − 1. Positive = over-forecast, negative = under-forecast.
- **Forecast Value Add (FVA):** naive MAPE − method MAPE. Positive = the method beats the naive baseline.

### Step 6: Event and price analysis
- **Event lift** = department units in the event week ÷ average of the 4 weeks before.
- **Price lift / elasticity** for products with a price drop of 10% or more.

## 5. Key assumptions
- Weekly granularity; one-week-ahead forecast horizon.
- Stockout rule (30% of 8-week average, minimum 5 units/week) is a heuristic, not confirmed stock data.
- SES uses α = 0.3. Tuning α on training data was tested but did not carry over to the test period (see Findings).
- **Two products excluded** from accuracy results: FOODS_3_785 (stockout in most test weeks) and FOODS_3_444 (sales in only 2–3 test weeks). **19 products** are reported.

## 6. Findings
1. **Steady products are easiest to forecast.** Average best-method error: X **26%**, Y **30%**, Z **39%**. AX products averaged just **12%**. Error also rises from A (19%) to C (40%).
2. **Forecasting adds value.** **16 of 19 products (84%)** were forecast better than the naive baseline. Average best MAPE **31%**, bias **−5%**.
3. **No single method fits all.** MA8 won on the most products (8 of 19), but MA4 had the lowest average error (37% vs MA8 38%, naive 40%, SES 41%). For 3 erratic products, **naive was best** because it reacts fastest to sudden level changes.
4. **Tuned settings don't always carry over.** For FOODS_3_120, α = 0.9 had the lowest training error (19%) but the highest test error (28%), because training included stockouts and recovery while the test period was calm.
5. **Stockouts hid real demand.** For example, FOODS_3_764 sold 70–100 units/week, then zero for ~40 weeks while still priced. It was initially misclassified as erratic.
6. **Holidays had little weekly effect.** Normal week-to-week variation was ±8% (std dev 0.077), and most events fell inside that range. Super Bowl week was ~+10%. The larger effect was seasonal: **all of December ran ~20% below normal**, which a 4-week baseline cannot detect.
7. **Price was not a demand driver here.** Only 3 of 21 products had a price drop of 10% or more, and the results conflicted (one positive response, one negative, one not a real promotion). This is consistent with Walmart's Everyday Low Price strategy.

## 7. Monthly Demand Review Summary (mock)
**Scope:** FOODS_3 department, Walmart store CA_1 · 19 products · Review period: 20 Feb – 14 May 2016 (13 weeks)

### How did we do?
| KPI | Result |
|---|---|
| Average forecast error (best method, MAPE) | **31%** |
| Average bias | **−5%** (slight under-forecast) |
| Products where a method beat the naive forecast | **16 of 19 (84%)** |

### Why did we miss?
| Product | Error | What happened | Action |
|---|---|---|---|
| FOODS_3_073 (AZ) | +54% bias | Sales stopped completely from March 2016, likely a discontinuation or long stockout. Forecasts still reflected earlier spikes of 90–115 units/week. | Confirm product status with the category team. If discontinued, set the forecast to zero and stop replenishment. |
| FOODS_3_796 (BZ) | 75% MAPE | Low-volume, erratic seller (~9 units/week); small unit misses become large % errors. | Review weekly volumes rather than %, and hold a buffer instead of chasing accuracy. |
| FOODS_3_444 (AZ) | −41% bias (excluded) | Almost no sales for 11 months, then restarted at ~140 units/week in late April 2016 (likely re-listed). | Treat re-listed products as new launches; forecast from the new sales level or similar products. |
| FOODS_3_785 (AY) | Excluded | 11-week stockout (Jan–Apr 2016) covered most of the test period. | Investigate the supply issue with the replenishment team. |

### Supply and data issues
- Stockouts hid real demand on FOODS_3_120 (Oct–Nov 2015; Feb–Mar 2016), FOODS_3_785 (Jan–Apr 2016) and FOODS_3_764 (~40 weeks in 2015).

### Decisions and next steps
| # | Action | Owner (illustrative) |
|---|---|---|
| 1 | Use MA4/MA8 for steady (X/Y) products; add planner review for erratic (Z) products | Demand Planner |
| 2 | Confirm whether FOODS_3_073 is discontinued | Category Team |
| 3 | Investigate repeated stockouts on FOODS_3_120 and FOODS_3_785 | Supply / Replenishment |
| 4 | Correct the −5% under-forecast on products with rising sales | Demand Planner |
| 5 | Set safety stock by segment, so Z products get larger buffers | Next project (Inventory) |

## 8. Limitations and next steps
- **One store, one department, 19 products, one test quarter.** Results show the method, not general Walmart accuracy.
- **One-week-ahead only.** Real replenishment often needs forecasts several weeks ahead (matching supplier lead times).
- **MAPE penalises low-volume products.** A volume-weighted measure (WAPE) would give a fairer overall score.
- **Event baseline:** a year-on-year comparison would capture seasonal effects that a 4-week baseline misses.
- **Next project:** use these forecast errors to set safety stock and reorder points by segment, and flag excess/slow-moving stock.

## 9. Repository contents
| File | Description |
|---|---|
| `M5_Demand_Planning.xlsx` | Excel model: Power Query data prep, ABC/XYZ, forecast sheet (change the item in cell B1 to forecast any product), results, events, price analysis |
| `M5_Forecast_Accuracy.pbix` | Power BI dashboard |
| `images/dashboard.png` | Dashboard screenshot |

**To reproduce:** download the three M5 CSV files from Kaggle, open the Excel file, update the Power Query source paths (Data → Get Data → Data Source Settings), and refresh.

---
**Author:** Fatin · [LinkedIn](https://www.linkedin.com/in/fatin-anif-khan/)
