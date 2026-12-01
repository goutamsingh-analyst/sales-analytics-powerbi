# Retail Sales Performance Dashboard (Power BI)

A 4-page interactive Power BI report on **3,510 orders (2020–2024)** from an Indian electronics and FMCG store. Built to track top products, promotion discounts, and period-over-period sales.

> Started from a Udemy course project. I built the star schema, Power Query merges, period-comparison DAX, and wrote all findings myself.

![Overview page](images/2-overview.png)

## Key findings

1. **Top 5 electronics carry the business.** iPhone 14 (₹22.5M), MacBook Air (₹20.8M), Sony Bravia 55" TV (₹20.5M), Galaxy S21 (₹16.1M), and HP Pavilion (₹15.5M) lead both sales and profit.
2. **Price matters more than volume.** Units sold are close across products (about 200 to 280), so the revenue gap comes from unit price.
3. **Most discount spend sits in 3 promos.** Summer Sale averages ₹26K off per order, Weekend Flash Sale ₹23K, and Clearance Sale ₹18K. New Year Special and Festive Diwali are near zero.
4. **Front-loaded sales.** Jan 2020 to Jun 2022 generated ₹65M out of the ₹112M 5-year total (58%).

**Recommendations**
- Keep stock and pricing tight on the top 5 electronics items.
- Check whether Summer Sale and Weekend Flash Sale actually lift unit volume enough to justify ₹23K–₹26K discounts per order.
- Bundle low-ticket FMCG items (bottom 5: ₹22K–₹279K total) with electronics instead of discounting them alone.

> **Data notes:** Unit cost isn't in the source file, so `Profit` is set to 10% of `Net Sales` in Power Query (which is why Profit vs Net Sales is a straight line). The sharp drop at the end of 2024 is an incomplete final period.

## Data model & DAX

Star schema with one fact table (`Fact Table`), three dimensions (`Dim Product`, `Dim Customers`, `Dim Promotion`), and two `CALENDARAUTO()` date tables. `Date Table 2` uses an inactive relationship turned on with `USERELATIONSHIP` + `ALL` so the user can compare any two date ranges side by side.

![Model view](images/model-view.png)

Full Power Query steps and DAX formulas: **[DAX_Measures.md](DAX_Measures.md)**

## Other report pages

<details>
<summary>Show Top/Bottom 5, Period Comparison, and Order Table screenshots</summary>

**Top/Bottom 5 products**
![Top and bottom 5](images/1-top-bottom-5.png)

**Period comparison (two independent date slicers)**
![Period comparison](images/3-period-comparison.png)

**Order-level table with filters**
![Table visual](images/4-table-visual.png)

</details>

## Files

| File | What it is |
|---|---|
| `Sales_Analytics.pbix` | Power BI report (open in Power BI Desktop; repoint data source to `Store_Data.xlsx` if prompted) |
| `Store_Data.xlsx` | Source Excel workbook (fact + 3 dimension sheets) |
| `DAX_Measures.md` | Star schema, Power Query steps, and DAX measures |
| `images/` | Dashboard and model view screenshots |

---

**Goutam Singh Mandloi** · [LinkedIn](https://www.linkedin.com/in/goutam-singh-mandloi-21b459191/) · [GitHub](https://github.com/goutamsingh-analyst)
