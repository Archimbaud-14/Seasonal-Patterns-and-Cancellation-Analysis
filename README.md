# 🏨 Seasonal Patterns and Cancellation Analysis in Hotel Booking Data

> Analyze 119K hotel bookings using pivot tables and time-based aggregations to uncover demand patterns and cancellation drivers.

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.3-150458?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Level](https://img.shields.io/badge/Level-Intermediate-orange)

---

## 📖 About
Analysis of **119,390 hotel bookings** across City Hotel and Resort Hotel. Covers seasonal demand patterns, cancellation rate drivers, lead time analysis, market segment breakdown, and 4 revenue management insights.

## 📊 Dataset
| Property | Detail |
|----------|--------|
| **File** | `hotel_bookings.csv` |
| **Records** | 119,390 bookings |
| **Columns** | 32 features |
| **Hotels** | City Hotel, Resort Hotel |
| **Period** | 2015–2017 |

> 📥 **Download:** [Hotel Booking Demand — Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)
> Place `hotel_bookings.csv` in this folder

## 📁 Structure
```
├── 📓 Hotel_Booking_Analysis.ipynb
├── 📝 note.md · 📄 README.md · 📊 hotel_bookings.csv
├── 🖼️ chart1_heatmap_month_hotel.png       # Heatmap: Month × Hotel
├── 🖼️ chart2_monthly_cancel_rate.png       # Line: Monthly cancel rate
├── 🖼️ chart3_top10_countries.png           # Bar: Top 10 countries
├── 🖼️ chart4_market_segment_pie.png        # Pie: Market segments
├── 🖼️ chart5_adr_monthly_dual.png          # ⭐ Dual-axis: ADR + volume
└── 🖼️ chart6_segment_cancel_rate.png       # ⭐ Segment cancel rate
```

## 🔍 Key Findings
| Metric | Value |
|--------|-------|
| ❌ City Cancel Rate | ~41.7% |
| ✅ Resort Cancel Rate | ~27.8% |
| 📅 Peak Month | August |
| 🌍 Top Country | Portugal |
| 📊 Top Segment | Online TA (~47%) |

## ✅ Deliverables
- [x] Jupyter notebook with full analysis
- [x] note.md with methodology and 4 insights
- [x] Pivot table heatmap (Month × Hotel)
- [x] Monthly cancellation rate line chart
- [x] Top 10 countries bar chart
- [x] Market segment pie chart
- [x] ⭐ ADR dual-axis chart
- [x] ⭐ Lowest cancellation segment analysis

---
<p align="center"><i>Built with 🐍 Python | 📊 pandas | 🎨 matplotlib + seaborn</i></p>
