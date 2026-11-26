# Weather Impact on Flight Operations Analysis

## Overview
An operational analysis of **10,000 flights** from **April 2023 to April 2025** measuring how weather conditions affect flight delays, cancellations, no-shows, and passenger satisfaction across **four travel classes** (**Business, Economy, First, Premium Economy**) and **four travel purposes** (**Business, Emergency, Family, Leisure**). The goal is to quantify weather's operational impact and identify where to act.

Built using **Power BI**.

---

## Dashboard Preview
![Weather Impact Flight Operations Analysis](image/Weather_impact_on_flight_operation.jpg)

---

## Business Problem
Weather impacted **1,507 flights** (about **15%** of **10,000**). These flights average a **10.26-minute** weather delay, only **77%** are on time, **83** were cancelled, and passenger satisfaction falls from **7.0** to **6.8**, while delays fluctuate widely over time.

---

## Key Operational KPIs

| Metric | Value | Context / Comparison |
| :--- | :--- | :--- |
| **Total Flights Analyzed** | 10,000 | Apr 2023 – Apr 2025 |
| **Weather-Impacted Flights** | 1,507 | ~15% of total flights |
| **Average Weather Delay** | 10.26 mins | Peaks observed in Oct 2024 and Apr 2025 |
| **Weather Impact On-Time Rate** | 77% | vs. delayed/disrupted operations |
| **Weather-Related Cancellations** | 83 | **5.3%** cancelled vs. **94.7%** not cancelled |
| **Weather Impact No-Show Rate** | 6% | Driven primarily by Business travelers |
| **Passenger Satisfaction** | 6.8 | vs. **7.0** with no weather impact (-0.2 pts) |

---

## No-Show Breakdown by Weather & Travel Purpose

| Travel Purpose | Weather Impact (Count & Share) | No Weather Impact (Count & Share) |
| :--- | :--- | :--- |
| **Business** | **30** (~34.5%) | **95** (~22.4%) |
| **Family** | **21** (~24.1%) | **110** (~25.9%) |
| **Emergency** | **19** (~21.8%) | **110** (~25.9%) |
| **Leisure** | **17** (~19.5%) | **109** (~25.7%) |
| **Total No-Shows** | **87** | **424** |

---

## Business Questions & Answers

1. **How many flights are weather-impacted?**  
   **1,507** out of **10,000** flights.

2. **What are the key KPIs?**  
   Weather delay average is **10.26 minutes**; on-time rate is **77%**; weather-related cancellations are **83**; no-show rate is **6%**.

3. **What share of bad-weather flights is cancelled?**  
   **5.3%** cancelled, and **94.7%** not cancelled.

4. **Does weather affect satisfaction?**  
   Average satisfaction is **7.0** with no weather impact vs. **6.8** with weather impact.

5. **Which travel purposes drive no-shows?**  
   * **Weather impact:** Business (**30**), Family (**21**), Emergency (**19**), Leisure (**17**).  
   * **No weather impact:** Emergency (**110**), Family (**110**), Leisure (**109**), Business (**95**).

6. **How do delays behave over time?**  
   Weather-impacted delays are significantly more volatile than non-weather delays, peaking around **October 2024** and **April 2025**.

---

## Key Insights
* **Minimal satisfaction drop:** The satisfaction gap between clear and weather-impacted flights is only **0.2 points** (**7.0 vs. 6.8**).
* **High completion rate in bad weather:** Most bad-weather flights still operate (**94.7% not cancelled**).
* **Behavioral shift in no-shows:** **Business** travelers represent the largest no-show group under weather impact (**30 of 87**, ~**34%**) despite being the smallest group during normal conditions (**95 of 424**, ~**22%**).

---

## Recommendations
1. **Investigate delay spikes:** Analyze the **October 2024** and **April 2025** delay peaks to identify root causes and plan seasonal schedule buffers.
2. **Proactive business traveler alerts:** Prioritize early status notifications and flexible rebooking options for **Business** travelers on weather-impacted flights to reduce no-shows.
3. **Streamline cancellation recovery:** Review rebooking support workflows for the **83** weather-related cancellations.
4. **Segment by travel class:** Repeat the analysis across **Business, Economy, First, and Premium Economy** using the dashboard's class filters to tailor service recovery.




https://github.com/user-attachments/assets/4748b4ed-129d-4932-b9ae-50126e0be0da

