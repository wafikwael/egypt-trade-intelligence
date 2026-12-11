# Egypt Trade Intelligence

A Power BI diagnosis of Egypt's external trade from 2010 to 2024. Seven pages that start from a deficit, show where the value leaks out, and end with a set of actions, each tied to the finding that produced it.

**What this repo is.** A written case study of the project: the question, the data pipeline, the star schema, the DAX, what each page answers, and what the analysis found. The Power BI file is not published here; the seven report pages are shown as screenshots below.

## The question

The trade deficit is usually reported as one number. This project asked a narrower question: is the deficit a problem of activity, meaning Egypt does not trade enough, or a problem of value capture, meaning Egypt trades a lot and keeps too little of it?

The evidence points to value capture. Over the fifteen years covered, imports grew at roughly twice the pace of exports, and the deficit widened year after year rather than oscillating around a level. That is not a country that trades too little. It is a country that sells raw, under-priced commodities and buys processed, essential goods, so the same volume of trade leaves less money behind.

> **On the figures.** The extract behind this report is a subset of the full public trade data, so its totals sit below the published national figures from CAPMAS and UN Comtrade. Read the values on the pages as the shape and the ratios, not as Egypt's official totals.

## The data

Fifteen years of public trade data, from CAPMAS 2024, UN Comtrade, World Bank, WTO and ITC TradeMap. The sources were consolidated into a single workbook of fact and dimension sheets, then loaded into the data model rather than left in the query grid, typed and keyed so the relationships resolve.

Every table passed through Power Query first, and the numbers depend on four cleaning steps:

1. **Missing values.** Every column was audited, and blanks in trade values and prices were imputed or flagged, so no metric silently under- or over-counts.
2. **Trim and clean.** Leading and trailing spaces and non-printing characters were stripped from country, product and sector text, so joins and filters match exactly.
3. **Duplicates.** Transaction and partner records were de-duplicated, so export and import values are not double counted.
4. **Types and keys.** Dates and decimals were enforced, and naming and casing unified (for example "Export" and "Import"), so relationships resolve cleanly.

## The model

A star schema rather than a snowflake: one central transaction fact surrounded by descriptive dimensions, one-to-many relationships, single-direction filters. `DIM_DATE` is marked as the date table, which is what makes the time intelligence measures work.

```
fact tables
  FACT_TRADE_FLOW         central transaction table
  FACT_KPI_PROGRESS       Vision 2030 KPI values against target
  FACT_EXPORT_UNIT_PRICE  export value over volume, by product
  FACT_IMPORT_UNIT_PRICE  import value over volume, by product
  FACT_PRICE_GAP_SUMMARY  the gap between the two
  FACT_PEER_BENCHMARK     Egypt against the peer set
  FACT_BILATERAL_FLOWS    exports by partner country

dimension tables
  DIM_DATE  DIM_COUNTRY  DIM_PRODUCT  DIM_TRADE_TYPE
  DIM_CHANNEL  DIM_VISION2030_KPI  DIM_INDICATORS_META

support tables
  KPI_BENCHMARKS  JOURNEY_COMPARISON  WHATIF_SCENARIOS
  REGIONAL_FLOWS  TRADE_ROUTES
```

Each dimension filters the central fact one way. The analytical facts (unit prices, the peer benchmark) join through the shared product, country and KPI keys, so one filter flows across the whole model instead of each page being its own query.

## The measures

Around 40 measures sit on the model. Two of them carry the argument.

**Non-Oil Export Share %** answers whether Egypt is reducing its dependence on oil, which is the Vision 2030 diversification question. It filters the fact by direction and by the petroleum flag on the product dimension, then divides by total exports.

```dax
Non-Oil Export Share % =
DIVIDE (
    CALCULATE (
        SUM ( FACT_TRADE_FLOW[trade_value_usd_million] ),
        DIM_TRADE_TYPE[direction] = "Export",
        DIM_PRODUCT[is_petroleum] = "No"
    ),
    [Total Exports USD M],
    0
) * 100
```

**Geographic HHI** answers how concentrated the export map is. It is the Herfindahl-Hirschman index computed in DAX over the bilateral flows fact: each partner's share of total exports, squared, summed. One number replaces a map you cannot compare year to year.

```dax
Geographic HHI =
VAR TotalExp =
    SUMX (
        SUMMARIZE (
            FACT_BILATERAL_FLOWS,
            [partner_country_en],
            "E", SUM ( [export_usd_m] )
        ),
        [E]
    )
RETURN
    SUMX (
        SUMMARIZE (
            FACT_BILATERAL_FLOWS,
            [partner_country_en],
            "E", SUM ( [export_usd_m] )
        ),
        POWER ( DIVIDE ( [E], TotalExp, 0 ), 2 )
    )
```

## The seven pages

1. **P1 Executive.** The whole argument on one screen: three KPI cards, a trade balance waterfall from 2010 to 2024 with a running total, and an export against import area chart.
2. **P2 Trends.** Two growth-rate cards, oil against non-oil exports, a sector ribbon chart across the fifteen years, and year-on-year growth bars. The point of the page is that this is not one bad year but two rates drifting apart.
3. **P3 Geography.** Eighty active partners on a map, with MENA and the EU taking 54.5% of exports and Asia 45.5%, the Geographic HHI on a card, a partner treemap and the regional flow of exports.
4. **P4 Products.** What the export basket is made of: energy at 69.0% of exports, the top five products at 88.8%, and 18 products with a revealed comparative advantage above 1. The complexity against value scatter puts energy at the top of the value axis and the far end of the complexity axis: the largest earner is the least complex product.
5. **P5 Price Intel.** Egyptian unit prices against competitors: citrus at $333 a ton against Spain's $426, a 9.6% import premium, and four products Egypt exports raw and re-imports processed. A dumbbell chart lines Egypt up against the competitor price product by product, and a bar chart ranks the revenue loss by product.
6. **P6 Benchmark.** Egypt against Turkey, Morocco and Vietnam: headline export cards, a grouped bar across the four countries, a KPI selector over 14 benchmarks, and a country journey timeline from 1995 with the policy reform annotations. Egypt ranks last of the four on nearly every metric, and each peer broke out on one decisive reform.
7. **P7 Vision 2030.** Eighteen Vision 2030 KPIs tracked against their targets: average achievement, how many are on track and how many are critical, the trend of each KPI since 2015, a gauge per KPI, and the years left to the deadline.

## What the data shows

- **The deficit is structural.** Imports grew at roughly twice the pace of exports across the fifteen years, and the gap widened year after year. One good export year does not change that.
- **The basket is narrow and thin.** Energy at 69.0% of exports, the top five products at 88.8%, and only 18 products with a comparative advantage above 1. A basket that depends on one sector and a handful of products has little to fall back on.
- **The price gap is large and consistent.** Citrus at $333 a ton against Spain's $426 on the same basis, a 9.6% premium paid on imports, and four products Egypt exports raw and re-imports processed.
- **The export map is split two ways.** MENA and the EU take 54.5% of exports and Asia 45.5%, across 80 active partners, with the Geographic HHI measuring how concentrated that split is.
- **The peer gap is about policy, not destiny.** Egypt ranks last of the four on nearly every metric, while peers that were poorer in 2000 broke out. Each of them did it on one decisive reform.

## What it implies

Six actions, each tied to the page that produced it:

| Action | What it means | Evidence |
| --- | --- | --- |
| Fix export pricing | Certification, branding, cold chain, contracted sales | Recovers much of the under-pricing loss (P5) |
| Climb the value chain | Process at home: gas to petrochemicals, cotton to garments | Captures the margin now earned abroad (P4) |
| Close circular trade | Substitute the imports Egypt exports raw and re-imports processed | Cuts the import bill (P5) |
| Target Asia and Africa | A dedicated strategy for high-growth markets, using AfCFTA | Builds on the partner mix on the map (P3) |
| Adopt the peer playbook | Branding programme and FDI-led export zones, as the peers did | Lifts sophistication toward Turkey and Vietnam (P6) |
| Accelerate lagging KPIs | Focus on garments, ICT, pharma, food and FDI | Closes the gap to the 2030 export target (P7) |

Each action also carries a scenario model: a return, a delivery horizon and a modelled annual gain, built as a set of scenarios across the three biggest levers. Those figures are being re-checked with the team along with the 2024 headline values, so they are not quoted here yet.

## Team and my part

This was a team graduation project for the DEPI Data Analysis track, and the credit is shared. The ETL, the star schema and the measure library were built across the team.

My part was the visual layer and the report design across the seven pages, part of the data model, and part of the cleaning. This README describes the project as a whole; it does not claim the model or all of the DAX as mine.

**Team:** Waem Ahmed, Abdlrahman Safaa, and me.

## Screenshots

Seven pages, in order. Every file sits in the repo root.

### P1 Executive

![P1 Executive](WhatsApp%20Image%202026-12-11%20at%204.57.00%20PM.jpeg)

### P2 Trends

![P2 Trends](WhatsApp%20Image%202026-12-11%20at%204.57.01%20PM.jpeg)

### P3 Geography

![P3 Geography](WhatsApp%20Image%202026-12-11%20at%204.57.03%20PM.jpeg)

### P4 Products

![P4 Products](WhatsApp%20Image%202026-12-11%20at%204.57.04%20PM.jpeg)

### P5 Price Intel

![P5 Price Intel](WhatsApp%20Image%202026-12-11%20at%204.57.05%20PM.jpeg)

### P6 Benchmark

![P6 Benchmark](WhatsApp%20Image%202026-12-11%20at%204.57.07%20PM.jpeg)

### P7 Vision 2030

![P7 Vision 2030](WhatsApp%20Image%202026-12-11%20at%204.57.08%20PM.jpeg)

## Notes and limits

- Unit prices are reported trade value over volume. A change in the mix inside a product category moves the average, so a price gap is evidence of where to look, not proof of the exact loss.
- The scenario figures are arithmetic on stated assumptions, not forecasts. They assume the reforms land and that prices and volumes move as modelled.
- The peer benchmark uses four countries. A wider peer set could change the ranking.
- The 2024 values were the latest available when the project was built, and trade data of this kind gets revised.
