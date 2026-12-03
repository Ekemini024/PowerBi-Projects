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
  
## Data Modelling
<img width="1165" height="737" alt="Screenshot 2026-12-03 085338" src="https://github.com/user-attachments/assets/9022a68e-e70f-4cae-b13c-010f22778caa" />

## Dashboard Pages
1. Executive Overview – Overall business performance and key KPIs.
    <img width="1147" height="642" alt="Screenshot 2026-10-01 112533" src="https://github.com/user-attachments/assets/040042fb-5ed1-4566-a386-389406bc2200" />

2. Customer & Routes – Revenue and performance across customers and routes.
 <img width="1145" height="636" alt="Screenshot 2026-09-30 171656" src="https://github.com/user-attachments/assets/50907670-74a6-4fdf-8c4b-9e75adb4b413" />

3. Fleet & Maintenance – Fleet performance, maintenance costs, and downtime.
   <img width="1142" height="640" alt="Screenshot 2026-09-30 171855" src="https://github.com/user-attachments/assets/a7e80af5-44e6-4f43-9e2f-702b2512b24c" />

4. Driver & Safety– Driver performance, safety incidents, and claims.
   <img width="1147" height="641" alt="Screenshot 2026-09-30 171024" src="https://github.com/user-attachments/assets/f9dd046e-b24c-4fc2-9556-e93a809d1bd1" />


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
[Logistics Analysis Dashboard][https://github.com/Ekemini024/PowerBi-Projects/blob/main/Logistics-Dashboard/Ekemini's%20Capstone%20Project.pbix]
