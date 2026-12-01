# DAX Measures & Data Model

I kept all measures in a separate `Measure data` table so they don't get mixed in with the data columns.

## Data model

![Model view](images/model-view.png)

It is a standard star schema with one fact table and five dimension/date tables:

- **`Fact Table`** (3,510 rows, 2020 to 2024): one row per order line with units sold, price, discount, net sales, and profit.
- **`Dim Product`** (30 products across 8 product lines)
- **`Dim Customers`** (50 customers across 16 cities and 12 states)
- **`Dim Promotion`** (5 promotions with ad type, coupon code, and discount type)
- **`Date Table 1` and `Date Table 2`**: created with `CALENDARAUTO()` to support the period comparison page.

All relationships are many-to-one, single direction (dimensions filter the fact table). `Date Table 1` is the active date relationship; `Date Table 2` is inactive and only turned on inside the Period 2 measures.

## Power Query steps

The raw transaction sheet (`Sheet3` in `Store_Data.xlsx`) came with blank columns for unit price, total sales, discount, and net sales. Promotions were also stored as text like `"20% off "` or `"Buy 1 Get 1 Free"`. Before loading the tables into the model, I did the following in Power Query:

1. Added a conditional column in `Dim Promotion` to turn the text labels into numbers (`10% off` -> 10, `20% off` -> 20, `Buy 1 Get 1 Free` / `50% off` -> 50, Clearance -> 70).
2. Merged `Fact Table` with `Dim Product` (Left Outer Join) to pull in `Price (INR)`, and with `Dim Promotion` to pull in the discount rate. Orders without a promotion got `null`, which I replaced with `0`.
3. Calculated `Total Sales`, `Discount`, `Net Sales`, and `Profit` (`10%` of Net Sales, since unit cost is not in the source file), then added a 1-based index column as `Order ID`.

## DAX measures

### Date tables

```DAX
Date Table 1 = CALENDARAUTO()
Date Table 2 = CALENDARAUTO()
```

### Period 1 (active date relationship)

```DAX
Dim Sum =
SUM('Fact Table'[Net Sales ])
```

### Period 2 (inactive date relationship)

On the Period Comparison page, the user picks two date ranges side by side. Using two slicers from the same date table doesn't work because both slicers filter the same rows.

Instead, the second slicer uses `Date Table 2`. Each Period 2 measure clears the filter coming from `Date Table 1` using `ALL()`, and turns on the inactive relationship with `USERELATIONSHIP()`:

```DAX
Sum of Net Sales =
CALCULATE(
    SUM('Fact Table'[Net Sales ]),
    ALL('Date Table 1'),
    USERELATIONSHIP('Date Table 2'[Date], 'Fact Table'[Date (dd/mm/yyyy)])
)
```

```DAX
Profit 2 =
CALCULATE(
    SUM('Fact Table'[Profit]),
    ALL('Date Table 1'[Date]),
    USERELATIONSHIP('Date Table 2'[Date], 'Fact Table'[Date (dd/mm/yyyy)])
)
```

```DAX
Date 2 QTY =
CALCULATE(
    SUM('Fact Table'[Units Sold]),
    ALL('Date Table 1'[Date]),
    USERELATIONSHIP('Date Table 2'[Date], 'Fact Table'[Date (dd/mm/yyyy)])
)
```

## Things I want to improve in the next version

- Rename `Dim Sum` and `Sum of Net Sales` to clearer names like `Net Sales (P1)` and `Net Sales (P2)`.
- Add YoY % and YTD measures (`SAMEPERIODLASTYEAR`, `TOTALYTD`) on a marked date table and turn off Auto date/time to drop the hidden local date tables.
- Replace the implicit sums on the KPI cards with explicit measures (`Total Orders`, `Total Profit`, `Profit Margin %`).
