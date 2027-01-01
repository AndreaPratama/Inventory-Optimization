# Inventory Optimization Dashboard (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4)
![ZoomCharts](https://img.shields.io/badge/ZoomCharts-Drill%20Down%20Visuals-6C5CE7)

> **Which products should we reorder first, and where is cash tied up in stock?**
> A two-page interactive Power BI report for a fictional European distributor, built for the **4U Reports Challenge, December 2026**.

<!-- Replace the path below with your own screenshot, e.g. images/dashboard_overview.png -->
[![Dashboard overview](images/dashboard_overview.png)](images/dashboard_overview.png)

---

## 1. Introduction

In 2025, a European distributor ran one of the leanest warehouse networks you could ask for: stock turned 32 times a year, and inventory sat on the shelf for only 11 days. On paper, that looked like efficiency. In practice, it meant that 12% of customer demand (121,562 units) went unfilled. Electronics was hit hardest, with only 78% of demand met, and Vistula Hub fulfilled just 79%. Meanwhile, €696K was tied up in stock and another €844K was already committed to open purchase orders, with some of that cash sitting in products that were discontinued and could never be reordered. Suppliers made things harder. Half of Meridian Imports' deliveries arrived late or short. The business needed to know one thing: which products to reorder first, and where its cash was actually stuck.

The dataset covers **2025** for a fictional distributor: **48 products, 6 warehouses, 8 suppliers** and about **99K daily product-warehouse records**.

| Page | Purpose |
|---|---|
| **Inventory Performance & Working Capital** | Where is cash tied up, how efficiently does stock turn, and how well is demand met? |
| **Replenishment Priorities & Supplier Performance** | Which lanes to reorder first, how much to order, and how reliable are the suppliers? |

---

## 2. Problem Statement

Stock that is too low causes lost sales. Stock that is too high ties up cash. Stakeholders need to answer, from one report:

1. Where is capital committed (by category, product and warehouse), and is it earning its keep (turnover, days inventory outstanding)?
2. How much customer demand is being lost, and where?
3. Which product-warehouse lanes need an order now, what quantity, and how urgent is each?
4. Which suppliers deliver late or short, and does that explain the stock-outs?

---

## 3. Skills Demonstrated

- **Data modeling:** star schema, single-direction relationships, a dedicated `_Measure` table with display folders, hidden helper measures, a date hierarchy.
- **Power Query (ETL):** parameterised source, staging query, type enforcement, data-quality checks and reconciliation of control totals.
- **Advanced DAX:** snapshot versus flow measures, per-lane iterator logic (`SUMX` over `VALUES`), variables, time intelligence (prior period, 30 days earlier), selection-aware dynamic titles, conditional-formatting colour measures.
- **Business rules:** order-up-to replenishment policy with safety stock, lead time, open purchase orders, MOQ and pack-size compliance.
- **Data validation:** every headline figure reconciled independently; all 271 lanes checked against the replenishment rules.
- **Visual design:** dark theme, third-party ZoomCharts visuals, and a custom HTML visual generated entirely from a DAX measure.
- **Storytelling:** KPI cards with comparison sub-labels, consistent colour semantics, and insights tied to a single business question.

---

## 4. Data Sourcing

The challenge dataset holds daily 2025 records for inventory, demand, sales, purchase orders and suppliers. Key points:

| Item | Overview |
|---|---|
| **Period** | 1 Jan to 31 Dec 2025 (365 days) |
| **Grain** | Date x Product x Warehouse, 271 active lanes x 365 days = **98,915 rows** |
| **Products** | 48 products in 4 categories (Electronics, Furniture, Outdoor, Home Essentials), with a lifecycle status (Continuing, Introduced in 2025, Discontinued in 2025) |
| **Warehouses** | 6 regional hubs (Rhine, Vistula, Danube, Benelux, Iberia, Nordic) |
| **Suppliers** | 8 suppliers with planned lead time, transit buffer and receipt history |
| **Measures in the data** | Opening and closing units, demand, sold and lost units, received units, open PO units and due date, safety stock, MOQ, pack size, unit cost (EUR) |

**Findings that shaped the model** (all validated, none assumed):

- `Closing = Opening + Received - Sold`. The gap versus a demand-based formula equals total lost units exactly (121,562).
- Open purchase orders are **not** included in closing stock, so they are reported separately.
- `PlannedLeadDays` already includes the transit buffer, so it is not added twice.
- The source orders follow a periodic-review, order-up-to policy: 99.7% of historical order quantities reproduce from it. The same rule drives the report's recommendations.
- Non-orderable lanes are all discontinued-product lanes.

---

## 5. Data Transformation

ETL is done in **Power Query** (parameterised source, staging query, explicit data types, de-duplication and null checks), with control totals compared before and after each refactor. Business logic lives in **DAX**, in one `_Measure` table organised into display folders (01 to 12). Below are the core formulas.

#### Inventory efficiency

```dax
Average Inventory Value =
DIVIDE (
    SUMX ( FactInventoryDaily, FactInventoryDaily[ClosingUnits] * RELATED ( DimProduct[UnitCostEUR] ) ),
    DISTINCTCOUNT ( FactInventoryDaily[DateKey] )
)

COGS (EUR) =
SUMX ( FactInventoryDaily, FactInventoryDaily[SoldUnits] * RELATED ( DimProduct[UnitCostEUR] ) )

Inventory Turnover (Annualised) =
DIVIDE ( [COGS (EUR)], [Average Inventory Value] ) * DIVIDE ( 365, [Days in Period] )

Days Inventory Outstanding =
DIVIDE ( [Average Inventory Value], [COGS (EUR)] ) * [Days in Period]
```

#### Demand and availability

```dax
Demand Fulfillment Rate % =
DIVIDE ( [Sold Units], [Total Demand Units] )

Stock Coverage Days =
DIVIDE ( [Snap Closing Units], [Snap Demand Rate] )
```

#### Replenishment engine (evaluated per lane at the snapshot date)

```dax
Snapshot Date =
MAX ( DimDate[Date] )      -- stock and PO measures always report the end of the selected period

Lane Target Stock =
[Snap Demand Rate] * ( [Snap Planned Lead Days] + [Snap Review Days] ) + [Snap Safety Stock Units]

Lane Priority Rank =
SWITCH (
    TRUE (),
    [Lane Is Orderable] = 0, 5,                                              -- No Action
    [Snap Demand Rate] <= 0, 4,                                              -- Low
    [Lane Stockout Before Supply] = 1, 1,                                    -- Critical
    [Lane Position] <= [Lane Reorder Point]
        || [Snap Closing Units] < [Snap Safety Stock Units], 2,              -- High
    [Lane Requirement] >= [Lane MOQ], 3,                                     -- Medium
    4                                                                        -- Low
)

Lane Order Qty =
VAR req = [Lane Requirement]
RETURN
    IF ( [Lane Priority Rank] <= 3 && req > 0,
         MAX ( [Lane MOQ], CEILING ( req, [Lane Pack Size] ) ),
         0 )

Recommended Order Qty (Units) =
SUMX ( VALUES ( FactInventoryDaily[LaneKey] ), [Lane Order Qty] )

Products Requiring Reorder =
COUNTROWS ( FILTER ( VALUES ( FactInventoryDaily[ProductKey] ), [Recommended Order Qty (Units)] > 0 ) ) + 0
```

#### Supplier performance

```dax
Supplier OTIF % =
DIVIDE ( [OTIF Receipt Lines], [Receipt Lines] )
```

#### Comparison and conditional formatting

```dax
DIO vs Prior Period Color =
VAR d = [DIO vs Prior Period (Days)]
RETURN
    IF ( ISBLANK ( d ), "#95A5A6",
         IF ( d > 0, "#FF5C7A",          -- DIO rising is worse
              IF ( d < 0, "#2EE6A6", "#95A5A6" ) ) )
```

The same pattern (green good, red bad, orange watch, grey neutral) is applied to OTIF, fulfillment, lost sales, turnover, inventory value and lead-time gap.

---

## 6. Modeling

A **star schema** with one daily fact table and four dimensions. All relationships are one-to-many, single direction, from dimension to fact.

```
DimDate ─┐
DimProduct ─┼──< FactInventoryDaily >── DimWarehouse
DimSupplier ─┘
```

| Table | Role | Notes |
|---|---|---|
| `FactInventoryDaily` | Fact | 98,915 rows, Date x Product x Warehouse |
| `DimDate` | Dimension | 365 days, date hierarchy (Year, Quarter, Month, Day) |
| `DimProduct` | Dimension | Category, lifecycle, unit cost, static efficiency group and colour columns |
| `DimWarehouse` | Dimension | Region, country, flag URL |
| `DimSupplier` | Dimension | Supplier attributes |
| `ref_PriorityClass` | Reference | Priority names, order and colours (Critical to No Action) |
| `_Measure` | Measures only | About 165 measures in display folders 01 to 12 |

Modelling decisions worth noting:

- **Snapshot versus flow:** closing stock and open POs are snapshots (read at the last selected date). Demand, sales, lost and received units are flows (summed over the period). This avoids the common error of summing stock across days.
- **Receipt KPIs use receipt events** as the denominator, not days or lanes.
- **Lane logic stays in measures**, not columns, so the recommendations respond to every slicer.

---

## 7. Analysis & Visualization

The report uses **ZoomCharts** visuals plus a custom **HTML** visual. It is dark-themed, with five KPI cards and three to four slicers on each page.

### Page 1: Inventory Performance & Working Capital

<!-- images/page1.png -->
![Page 1](dasboard_1.png)

**Visuals and purpose**
- **KPI cards:** inventory value, DIO, annualised turnover, fulfillment rate and lost sales, each with a prior-period comparison.
- **Sold units and lost sales trend:** tracks demand being met or missed over time. Clicking a month drives the other visuals.
- **Capital distribution by category:** shows where cash is committed.
- **Efficiency scatter (turnover vs average inventory value, per product):** colour zones separate fast movers from slow, capital-heavy products.
- **Warehouse map:** inventory value by hub, coloured by DIO.
- **Stock versus demand by region:** compares days of cover with supplier lead time.

**Key insights (31 Dec 2025)**
- **€696.6K** is held in stock, with a further **€843.9K** on open purchase orders.
- Stock turns **32.0x** a year, equal to **11.4 days** of inventory. The portfolio is lean overall.
- Demand fulfillment is **88.0%**, and **121,562 units** of demand were lost.
- **Electronics** holds 38% of inventory value but has the lowest fulfillment at **77.8%**. Furniture holds a similar amount (€257.5K) and fulfils **93.1%**.
- **Vistula Hub** has the weakest fulfillment at **79.4%**. **Rhine Hub** holds the most stock (€145.6K) and is the slowest turning (18.8 days).

### Page 2: Replenishment Priorities & Supplier Performance

<!-- images/page2.png -->
![Page 2](dashboard_2.png)

**Visuals and purpose**
- **KPI cards:** products requiring reorder (with order-now split), critical stock-out risk, recommended order value, actual lead time and supplier OTIF.
- **Delivery performance by supplier (100% stacked):** splits receipts into on time and in full, late only, short only, and late and short.
- **Reorder value by category:** how much to order, split into "order now" and "plan at next review".
- **Replenishment risk by product lifecycle (HTML visual):** priority mix, cover, zero-stock lanes and lost-sales rate per lifecycle stage.
- **Priority matrix (table):** the lanes to reorder first, ranked by priority score, with coverage gap, open PO cover, recommended quantity and the reason.

**Key insights**
- Of 271 lanes: **53 Critical, 14 High, 106 Medium, 52 Low, 46 No Action**.
- **40 products** need a reorder (31 order now, 9 plan at next review). Recommended orders total **€430.2K**, of which **€242.2K** should be ordered now.
- **Electronics accounts for about 55% of recommended order value** (€238.3K of €430.2K).
- Overall supplier OTIF is **81.6%** over 8,020 receipts. **Meridian Imports is lowest at 51.9%** and Pacific Link is next at 67.7%. CoreHouse Goods leads at 97.2%.
- **Products introduced in 2025 carry the most risk:** 24.5% lost sales and 5.5 days of cover, compared with 11.1% and 7.6 days for continuing products.
- **46 discontinued lanes hold €31.7K of stock that cannot be reordered.** They are flagged "No Action" instead of being chased.

### Design choices

- **Colour semantics are consistent:** red `#FF5C7A` critical or worse, orange `#FF8A4C` watch, yellow `#FFC857` medium, green `#2EE6A6` good.
- **Selection-aware titles and subtitles** update to the chosen months and slicers.
- **No duplicated outputs** between pages, and no slicer dimension reused as a visual category on the same page.

---

## 8. Conclusion

The distributor is lean overall (11.4 days of stock, 32x turnover), so the problem is **not too much stock in total**. The problem is **stock in the wrong places and late supply**. Lost sales (12% of demand) are concentrated in Electronics and at Vistula Hub, and several suppliers fall well short on delivery reliability, which is a likely contributor (the data shows both patterns but does not prove the link). Meanwhile some cash sits in discontinued lanes that can no longer be reordered.

## 9. Recommendation

1. **Place the €242K "order now" batch first.** Start with the 53 Critical lanes, beginning with Electronics, because they will run out before the next supply arrives.
2. **Escalate with Meridian Imports (51.9% OTIF) and Pacific Link (67.7%).** Agree a delivery-reliability plan, or move volume to suppliers that deliver above 90%.
3. **Raise safety stock on products introduced in 2025.** They show the highest lost-sales rate (24.5%) and the thinnest cover (5.5 days).
4. **Stop reordering the 46 discontinued lanes** and run down or liquidate their €31.7K of stock.
5. **Review Vistula Hub separately.** It has the lowest fulfillment (79.4%) and the largest order requirement (€115.7K).

---

## Project Contents

| File | Description |
|---|---|
| `Inventory Optimization.pbix` | Power BI report and semantic model |
| `images/` | Dashboard screenshots used in this README |
| `README.md` | Project documentation |

## Notes

- Figures are as at **31 Dec 2025** with no slicers applied.
- Unit costs are static per product. The source has no cost history or transaction-level COGS, so COGS is `Sold Units x Unit Cost`.
- The dataset is fictional and was provided for the 4U Reports Challenge.
