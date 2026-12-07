# Corporate Financial & Margin Performance Dashboard (Power BI)

**Intern:** Nikita Mhatre  
**Internship:** Datheon — Data Analytics & Power BI Internship (Task 4)  
**Dataset:** Microsoft Financial Sample Dataset  

---

## Objective
To model a corporate income statement (`Gross Sales → Discounts → Net Sales → COGS → Profit`) and build dynamic scenario forecasting using `Price Growth %` and `COGS Change %` parameters in Power BI.

---

## Data Modeling & Scenario Parameters
* **Dataset & Waterfall Steps:** Built on the **Microsoft Financial Sample** dataset along with a `Waterfall Steps` table representing the income statement progression.
* **Scenario Sliders (`Price Growth %` & `COGS Change %`):** Created parameter tables using `GENERATESERIES(-0.2, 0.3, 0.01)` covering a `-20%` to `+30%` range in `1%` increments.

---

## DAX Forecast Measures
* **Forecasted Net Sales:** `[Total Net Sales] * (1 + SELECTEDVALUE('Price Growth %'[Price Growth %], 0))`
* **Forecasted COGS:** `[Total COGS] * (1 + SELECTEDVALUE('COGS Change %'[COGS Change %], 0))`
* **Forecasted Profit & Margin %:** Dynamically recalculates net profit and margin performance as slider values change.

---

## Dashboard Layout & Visuals
* **Header:** Title (`Corporate Financial & Margin Performance Dashboard`) in `Segoe UI` (22–24 pt Bold, dark navy blue) with a concise subtitle.
* **Sliders & KPI Cards:** Interactive `Price Growth %` and `COGS Change %` sliders paired with KPI cards displaying `Forecasted Net Sales` and `Forecasted Profit`.
* **Waterfall Chart:** Visual bridge from `Gross Sales` through `Discounts`, `Net Sales`, and `COGS` to `Profit`.
* **Design & Formatting:** Clean off-white/light grey background, white cards, consistent `Segoe UI` typography, clear alignment, and balanced spacing.

---

## Repository Files
* `Datheon_Task4_Corporate_Financial_Dashboard.pbix`
* `Datheon_Task4_Corporate_Financial_Dashboard.pdf`
