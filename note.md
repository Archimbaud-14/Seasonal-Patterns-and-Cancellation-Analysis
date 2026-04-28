# 📝 Note: Seasonal Patterns and Cancellation Analysis in Hotel Booking Data

## Methodology

### 1. Data Loading & Cleaning
- Loaded `hotel_bookings.csv`: **119,390 rows**, 32 columns
- Missing values: `country` → "Unknown", `agent`/`company` → 0, `children` → 0

### 2. Feature Engineering
- Mapped `arrival_date_month` to numeric for datetime construction
- Created `arrival_date` by combining year, month, day columns
- Calculated `total_nights` = weekend + weekday nights

### 3. Pivot Table Analysis
- Built pivot table: rows = `arrival_date_month`, columns = `hotel`, values = booking count
- Visualized as heatmap for seasonal demand comparison

### 4. Cancellation Analysis
- Monthly cancellation rate per hotel type
- Lead time comparison: cancelled vs non-cancelled bookings
- Country-level cancellation rates for top 10 booking countries

### 5. Market Segment Breakdown
- Aggregated bookings, cancellations, ADR, lead time by `market_segment`
- Identified lowest cancellation rate segment

### 6. Visualizations

| # | Chart | File |
|---|-------|------|
| 1 | Heatmap | Month × Hotel booking count | `chart1_heatmap_month_hotel.png` |
| 2 | Line Chart | Monthly cancellation rate | `chart2_monthly_cancel_rate.png` |
| 3 | Bar Chart | Top 10 countries | `chart3_top10_countries.png` |
| 4 | Pie Chart | Market segment share | `chart4_market_segment_pie.png` |
| 5 | Dual-Axis ⭐ | ADR by month + booking volume | `chart5_adr_monthly_dual.png` |
| 6 | Bar Chart ⭐ | Cancellation rate by segment | `chart6_segment_cancel_rate.png` |

---

## Key Findings

| Metric | Value |
|--------|-------|
| Total Bookings | 119,390 |
| Overall Cancel Rate | ~37% |
| City Hotel Cancel | ~41.7% |
| Resort Hotel Cancel | ~27.8% |
| Peak Month | August (13.8K) |
| Top Country | Portugal (28.2K) |
| Top Segment | Online TA (~47%) |
| Avg Lead Time | ~104 days |

---

## 💡 4 Revenue Management Insights

### 1. City Hotel = 50% Higher Cancellation Than Resort
Implement stricter deposits; offer non-refundable rate discounts.

### 2. Longer Lead Time = Higher Cancellation Risk
Cancelled bookings have ~40 days longer lead time. Send re-confirmation emails at 30/14/7 days.

### 3. August Peak but High Cancellation Risk
Require deposits for July–August; maintain waitlist; use dynamic pricing.

### 4. Online TA Dominates (47%) but High Cancellation
Invest in direct booking incentives; reduce OTA dependency for stable revenue.

---

## Technical Stack
- **Python 3.13**: pandas, matplotlib, seaborn, numpy
- **Dataset**: `hotel_bookings.csv` (119,390 × 32)
- **Source**: [Kaggle — Hotel Booking Demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)

*Analysis completed April 2026*
