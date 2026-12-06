
# India E-Commerce Lifecycle BI (`India-Ecommerce-Lifecycle-BI`)

An end-to-end, 5-page Power BI portfolio report analyzing an Indian B2C e-commerce marketplace in INR (`₹`)—connecting top-line sales and promotional performance, post-purchase returns and refund leakage, fulfillment speed and delays, customer reach and review sentiment, and actionable business recommendations.

---

## Executive Headline Metrics

* **Gross Revenue:** `₹560M` (`₹56,01,72,251` total) | **Net Revenue:** `₹516.77M`
* **Order Volume:** `90K` total orders | **AOV:** `₹6.22K` | **Avg Discount:** `30.70%`
* **Returns & Refunds:** `21K` returned items (`12.62%` item return rate) | `₹43.40M` total refunds (`7.75%` refund leakage) | `4.99` avg refund days
* **Logistics & Fulfillment:** `2.79`–`3` avg delivery days | `25.25%` late delivery rate | `4.25%` cancellation rate | `1.11%` RTO rate
* **Customers & Sentiment:** `20K` unique customers | `4.00` average review rating

---

## Dashboard Pages & Key Insights

### 1. Executive Sales & Revenue
![Executive Sales & Revenue](assets/Sales_&_Revenue.png)

* **Top-Line Scale:** Generates `₹560M` in gross revenue and `₹516.77M` in net revenue across `90K` orders, with an average order value of `₹6.22K` and an average discount of `30.70%`.
* **Category & Event Drivers:** `Mobiles` (`₹251M`) and `Electronics` (`₹174M`) lead category gross revenue, while monthly demand climbs through August–October and sales events include `Festive Mega Sale` (`₹31M`), `End of Season Sale` (`₹28M`), `Diwali Sale` (`₹18M`), `Republic Day Sale` (`₹16M`), and `Independence Day Sale` (`₹16M`).
* **Regional & Tier Mix:** `South` (`₹19,70,04,760`), `West` (`₹14,07,35,347`), and `North` (`₹13,06,92,237`) lead gross revenue across `Tier 1` (`₹31,36,24,317`), `Tier 2` (`₹16,48,27,907`), and `Tier 3` (`₹8,17,20,027`).

### 2. Returns & Refunds
![Returns & Refunds](assets/Returns_&_refunds.png)

* **Leakage Overview:** Across `21K` returned items (`12.62%` item return rate), total refunds reach `₹43.40M` (`7.75%` refund leakage) with an average refund turnaround of `4.99` days.
* **Category & Regional Hotspots:** `Mobiles` (`₹15.2M`) and `Electronics` (`₹12.4M`) account for the largest refund totals, while `Fashion - Men` has the highest return rates (`21.39%` in `Tier 1` and `22.33%` in `Tier 2`) versus low-return categories such as `Books` (`2.46%` in `Tier 1` and `2.62%` in `Tier 2`). Regionally, `South` (`₹15.6M`), `North` (`₹10.7M`), and `West` (`₹10.6M`) lead total refunds.

### 3. Logistics & Fulfillment
![Logistics & Fulfillment](assets/Logistics.png)

* **Fulfillment Benchmarks:** Overall performance averages `3` delivery days (`2.79` days in summary KPI view), with a `25.25%` late delivery rate, `4.25%` cancellation rate, and `1.11%` RTO rate.
* **Regional & Tier Friction:** `East` records the highest regional late delivery rate (`26.22%`), followed closely by `North` (`25.98%`) and `South` (`25.48%`), while `North-East` is lowest (`19.78%`). Across city tiers, `Tier 1` averages `2.01` delivery days (`24.30%` late delivery rate; `0.69%` RTO rate) compared to `3.06` delivery days (`21.58%` late delivery rate) in `Tier 2`.

### 4. Customers & Ratings
![Customers & Ratings](assets/Customers_&_ratings.png)

* **Customer Base & Ratings:** Tracks `20K` unique customers and a `4.00` average review rating across the year.
* **Segment Patterns:** `South` (`6.9K`), `West` (`5.1K`), and `North` (`4.7K`) lead unique customer counts by region. By category, `Mobiles`, `Electronics`, and `Appliances` sit near `4.1`, whereas `Footwear` and `Fashion - Women` sit around `3.8` (with `Fashion - Men` around `3.83` in `Tier 1` and `3.80` in `Tier 2`, keeping overall tier ratings near `4.02`).

### 5. Insights & Strategic Actions
![Insights & Strategic Actions](assets/Insights.png)

* **Curb Return & Refund Leakage (`12.62%` Return Rate | `7.75%` Refund Leakage):** Focus on high-return categories like `Fashion - Men` (`~22%`), improve product fit tools and size guides, and strengthen pre-shipment quality checks.
* **Speed Up Fulfillment & Reduce Late Deliveries (`25.25%` Late Rate | `2.79` Avg Delivery Days):** Prioritize inventory placement in `East` and `Tier 2` markets, negotiate stricter carrier SLAs for speed, and automate order processing to reduce cancellation risk.
* **Protect Customer Satisfaction & Retention (`4.00` Avg Rating | `20K` Unique Customers):** Target `Footwear` and `Fashion - Women` for rating improvements, launch loyalty programs for `Tier 1` and `South`/`West` high-value customers, and leverage positive reviews in marketing.

---

## Data Model & Architecture

* **Fact Table:** `india_ecommerce_orders_returns`
* **Dimension Tables:** `Dim_Date`, `Dim_customer`, `Dim_product`, and related dimension tables connected via one-to-many (`1:*`) relationships in a **star schema**
* **Measures Table (`_Measures`):** 19 centralized DAX measures organized into 4 logical display folders (`Sales & Revenue`, `Returns & Refunds`, `Logistics & Fulfillment`, and `Customers & Ratings`)
* **Consistent UX:** 16:9 widescreen pages with slicer controls (`Year`, `city_tier`, `region`, `category`) across the report

---

## Repository Structure

```text
India-Ecommerce-Lifecycle-BI/
├── assets/
│   ├── Sales_&_Revenue.png
│   ├── Returns_&_refunds.png
│   ├── Logistics.png
│   ├── Customers_&_ratings.png
│   └── Insights.png
├── README.md
└── India_Ecommerce_Lifecycle_BI.pbix
