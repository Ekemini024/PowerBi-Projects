# Logistics Performance Dashboard

## Overview
This project analyzes the performance of a trucking company across revenue, customers and routes, fleet and maintenance, and drivers and safety.
The dashboard was designed to identify operational challenges affecting business growth, service delivery, and profit margins.

## Dataset
The analysis uses 14 related tables covering:
- Drivers, trucks, and trailers
- Customers, facilities, and routes
- Loads and trips
- Fuel purchases and maintenance records
- Delivery events and safety incidents
- Monthly performance metrics
The dataset covers 36 months (2022–2024) and contains 85,410 loads.

## Tools Used
- Power BI Desktop
- DAX
- PowerQuery
  
## What I Did
- Audited all tables for duplicates, missing values, and category errors.
- Verified the one-to-one relationship between loads and trips to prevent inflated counts.
- Calculated revenue at the loads table level to avoid double-counting from one-to-many relationships.
- Cross-checked key totals.

## Dashboard Pages
1. Executive Overview – Overall business performance and key KPIs.
2. Customer & Routes – Revenue and performance across customers and routes.
3. Fleet & Maintenance – Fleet performance, maintenance costs, and downtime.
4. Driver & Safety– Driver performance, safety incidents, and claims.

## Key Business Findings
- Revenue growth:Revenue remained almost flat across the three years: 99.9M in 2022, 98.9M in 2023, and 99.8M in 2024, totalling 298.6M.
- Delivery performance:Only 44.6% of deliveries arrived on time, highlighting a significant service reliability gap.
- Safety:The company recorded 170 incidents, including 64 preventable incidents, with 2.65M in claims. Incidents were concentrated among a small group of drivers.
- Maintenance:Total maintenance costs reached 5.73M. One truck stood out as a major cost outlier, while maintenance costs increased alongside downtime.

## Business Recommendations

1. Improve delivery reliability:Prioritize on-time delivery performance rather than focusing on increasing load volume alone.
2. Target driver coaching:Focus coaching and support on drivers with the highest incident counts instead of applying the same retraining approach across the entire fleet.
3. Strengthen preventive maintenance:Give additional attention to high-cost trucks to help reduce maintenance expenses and downtime.

## Skills Demonstrated
Data cleaning, data modeling, DAX, KPI design, dashboard design, data validation, and business storytelling.

## Project Files
- Power BI dashboard (`.pbix`)
- Dashboard screenshots
