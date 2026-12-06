# India E-Commerce Lifecycle BI (`India-Ecommerce-Lifecycle-BI`)

An end-to-end, 5-page Power BI portfolio report analyzing a B2C Indian e-commerce marketplace in INR (`₹`)—connecting top-line sales growth, return and refund leakage, fulfillment speed and delays, customer reach and review sentiment, and actionable business recommendations.

---

## Executive Summary

Rather than evaluating sales in isolation, this report traces the full order-to-experience lifecycle across five interactive pages:

* **Executive Sales:** Tracks marketplace demand, revenue performance, and commercial trends across time, categories, regions, and city tiers.
* **Returns & Refunds:** Quantifies post-purchase friction (**12.62%** item return rate and **7.75%** refund leakage) and highlights high-return categories such as `Fashion - Men` alongside low-return categories like `Books`.
* **Logistics & Fulfillment:** Evaluates delivery speed and bottlenecks (**3** average delivery days, **25.25%** late delivery rate, **4.25%** cancellation rate, and **1.11%** RTO rate), exposing regional variations (such as higher late delivery rates in `East`) and city-tier delivery gaps (`Tier 2` vs. `Tier 1`).
* **Customers & Ratings:** Connects operational execution to shopper experience (**20K** unique customers and a **4.00** average review rating), comparing customer volume and category/tier rating patterns across segments.
* **Insights & Strategic Actions:** Synthesizes cross-functional findings into three actionable business pillars focused on curbing return and refund leakage, accelerating fulfillment and reducing late deliveries, and protecting customer satisfaction and retention[cite: 1, 2, 4, 5, 7].

---

## Data Model & Architecture

The report is built on a clean **star schema** designed for maintainable analytics, predictable filtering, and clear separation between fact transactions, descriptive dimensions, and calculation logic:

* **Fact Table:** `india_ecommerce_orders_returns`
* **Dimension Tables:** `Dim_Date`, `Dim_customer`, `Dim_product`, and supporting `Dim_*` dimension table(s) connected via one-to-many (`1:*`) relationships
* **Measure Hub (`_Measures`):** 19 centralized DAX measures organized into 4 logical display folders (`Sales & Revenue`, `Returns & Refunds`, `Logistics & Fulfillment`, and `Customers & Ratings`), with redundant raw fields hidden from report view where appropriate[cite: 3, 6]

---

## Report Structure (5 Pages)

| Page | Focus Area | Key Metrics & Analytical Views |
| :--- | :--- | :--- |
| **1. Executive Sales** | Top-line commercial performance | Gross/net sales and order metrics across months, categories, regions, and city tiers |
| **2. Returns & Refunds** | Post-purchase returns & refund leakage | **12.62%** return rate, **7.75%** refund leakage, category/tier return breakdowns, and monthly trends[cite: 1, 2] |
| **3. Logistics & Fulfillment** | Delivery speed, delays, cancellations & RTO | **3** avg delivery days, **25.25%** late delivery rate, **4.25%** cancellation rate, **1.11%** RTO rate, regional/category charts, and `city_tier` × `category` matrix[cite: 4, 5, 7] |
| **4. Customers & Ratings** | Customer reach & review sentiment | **20K** unique customers, **4.00** avg review rating, monthly trends, category/regional breakdowns, and `city_tier` × `category` matrix[cite: 7] |
| **5. Insights & Actions** | Executive synthesis & recommendations | KPI callouts paired with structured recommendations across returns/refunds, logistics, and customer retention[cite: 7] |

---

## Design & UX Standards

* **Canvas & Layout:** 16:9 widescreen horizontal layout with a cohesive coral/professional visual palette[cite: 5, 6, 7].
* **Consistent Filtering:** Uniform slicer controls (`Year`, `city_tier` / `City_Tier`, `region` / `Region`, and `category` / `Category`) across pages for seamless cross-filtering and executive walkthroughs[cite: 4, 5, 6, 7].
* **Scannable Hierarchy:** Top-level KPI cards paired with time-series trends, dimensional comparisons, and structured matrices/action summaries[cite: 4, 5, 6, 7].

---

## Key Recommendations Highlighted

1. **Curb Return & Refund Leakage:** Focus quality checks, sizing guidance, and fit transparency on high-return categories (such as `Fashion - Men`) to reduce post-purchase returns and refund leakage[cite: 1, 2, 7].
2. **Speed Up Fulfillment & Reduce Late Deliveries:** Target high-delay regions (such as `East`) and narrow `Tier 2` vs. `Tier 1` delivery gaps through regional inventory positioning, carrier SLA monitoring, and faster order processing[cite: 4, 7].
3. **Protect Customer Satisfaction & Retention:** Address lower-rated categories (such as `Footwear` and `Fashion - Women`) while reinforcing loyalty across core customer segments (`Tier 1`, `South`, and `West`)[cite: 7].

---

## Tools & Skills Demonstrated

* **Power BI Desktop:** Star schema modeling, `1:*` relationships, DAX measure organization (`_Measures` display folders), combo charts, matrices, slicers, and report design[cite: 3, 4, 5, 6, 7].
* **Business & Product Analytics:** Funnel/lifecycle storytelling, margin and operational bottleneck diagnosis, KPI design, and stakeholder-ready recommendations[cite: 7].

---

## Repository Contents

* `*.pbix` — Interactive 5-page Power BI report file
* `README.md` — Project documentation, architecture overview, and key takeaways
* `assets/` *(optional)* — Dashboard screenshots and supporting presentation visuals
