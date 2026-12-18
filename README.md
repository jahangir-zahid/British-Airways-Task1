# ✈️ British Airways — Lounge Eligibility Lookup Model

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3000&pause=1000&color=4DA6FF&center=true&vCenter=true&width=700&lines=British+Airways+Data+Science+Project;Lounge+Demand+Forecasting;Turning+Flight+Data+Into+Insights" alt="Animated project introduction" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Forage-British%20Airways-075AAA?style=for-the-badge&logo=britishairways&logoColor=white" />
  <img src="https://img.shields.io/badge/Domain-Data%20Science-39A9DB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge" />
</p>

---

## 🛫 Project Overview

**How many passengers on each flight are likely to be eligible for airport lounge access?**

This project addresses a business problem faced by **British Airways**: estimating lounge demand at London Heathrow (LHR) to support better capacity planning.

Using the British Airways Summer Schedule dataset, I explored passenger eligibility patterns and developed an explainable **Lounge Eligibility Lookup Model**.

The model estimates the expected percentage of passengers eligible for Tier 1, Tier 2 and Tier 3 lounge access based on flight groups.

### 🎯 Project Objectives

- Analyse lounge eligibility patterns across different flight groups.
- Identify the strongest factors influencing eligibility.
- Develop a simple and reusable lookup table.
- Estimate future lounge demand using available seat capacity.
- Communicate findings through an Excel-based business deliverable.

---

## 📊 Dataset Overview

| Dataset Information | Details |
|:---|:---|
| **Source** | British Airways Summer Schedule Dataset (Forage) |
| **Total Flights** | 10,000 |
| **Departure Airport** | London Heathrow (LHR) |
| **Destinations** | 15 airports |
| **Missing Values** | None |
| **Data Format** | Excel (.xlsx) |

### Important Features

- `HAUL`
- `ARRIVAL_REGION`
- `ARRIVAL_STATION_CD`
- `AIRCRAFT_TYPE`
- `FIRST_CLASS_SEATS`
- `BUSINESS_CLASS_SEATS`
- `ECONOMY_SEATS`
- `TIER1_ELIGIBLE_PAX`
- `TIER2_ELIGIBLE_PAX`
- `TIER3_ELIGIBLE_PAX`

---

## ⚙️ Methodology

The project followed a structured data analysis workflow.

**01 — Data Exploration**

Explored eligibility rates across haul, arrival region, destination, aircraft type and time of day.

**02 — Pattern Identification**

Identified haul length as the strongest differentiator. Short-haul flights showed higher eligibility percentages than long-haul flights.

**03 — Flight Grouping**

Grouped flights using two important features:

- `HAUL`
- `ARRIVAL_REGION`

This produced four meaningful flight groups.

**04 — Eligibility Rate Calculation**

Calculated the percentage of eligible passengers against total seat capacity.

**Formula:**

```python
Total Seats = (
    FIRST_CLASS_SEATS
    + BUSINESS_CLASS_SEATS
    + ECONOMY_SEATS
)

Tier Eligibility % = (
    Total Tier Eligible Passengers
    / Total Seats
) * 100
```

**05 — Lookup Table Development**

Created an Excel lookup table that can estimate lounge eligibility for future flight schedules.

---

## 🏆 Lounge Eligibility Results

The analysis produced the following lookup table:

| Flight Group | Tier 1 | Tier 2 | Tier 3 |
|:---|---:|---:|---:|
| Short-haul Europe | 0.34% | 4.40% | 16.85% |
| Long-haul North America | 0.20% | 2.76% | 10.55% |
| Long-haul Middle East | 0.21% | 2.69% | 10.29% |
| Long-haul Asia | 0.19% | 2.70% | 10.35% |

### 🌍 Destination Groups

| Group | Example Destinations |
|:---|:---|
| Short-haul Europe | FRA, AMS, CDG, MAD, BCN, MUC, VIE, ZRH, IST |
| Long-haul North America | JFK, LAX, ORD, DFW |
| Long-haul Middle East | DXB |
| Long-haul Asia | HND |

---

## 💡 Practical Business Example

Suppose British Airways has a flight with 180 seats travelling to Europe.

Using the Tier 3 eligibility rate:

```python
Total Seats = 180
Tier 3 Eligibility = 16.85%

Expected Eligible Passengers = (
    180 * 16.85 / 100
)

# Result ≈ 30 passengers
```

**Business Insight:** The lookup model allows lounge demand to be estimated before actual passenger bookings are available.

---

## 🔍 Key Findings

| Finding | Business Insight |
|:---|:---|
| Haul length | Strongest eligibility differentiator |
| Arrival region | Helps distinguish long-haul flight groups |
| Destination | Airports within the same region behave similarly |
| Time of day | Tier 3 eligibility remains relatively stable |
| Aircraft type | Can improve long-haul estimates through further segmentation |

### Why This Model Works

- **Data-driven:** Based on observed eligibility patterns.
- **Explainable:** Easy for business teams to understand.
- **Scalable:** Can be applied to future flight schedules.
- **Practical:** Uses information available before departure.
- **Maintainable:** Rates can be recalculated when new data becomes available.

---

## 📝 Assumptions & Limitations

1. Eligibility is calculated as a percentage of total seat capacity because actual booked passenger counts are unavailable.
2. Eligibility counts in the dataset are assumed to be accurate.
3. Each flight group is represented by its average eligibility rate.
4. Time of day and aircraft type are excluded from the primary lookup model for simplicity.
5. Summer 2025 patterns are assumed to provide a reasonable baseline for future schedules.
6. The model applies only to flights departing from London Heathrow (LHR).

---

## 🚀 Future Improvements

- Introduce aircraft-specific eligibility rates.
- Incorporate passenger booking information.
- Explore more advanced statistical and machine learning approaches.
- Recalculate lookup rates using updated flight schedules.
- Develop an automated Python-based lookup pipeline.
- Build a dashboard for visualising predicted lounge demand.

---

## 📈 Scalability

The lookup model can support future flight schedules through a straightforward process:

```text
       Future Flight Schedule
                |
                ▼
       Identify HAUL & REGION
                |
                ▼
        Find Matching Group
                |
                ▼
       Retrieve Eligibility %
                |
                ▼
        Multiply by Seat Count
                |
                ▼
       Estimate Lounge Demand
```

---

## 🛠️ Tools & Technologies

<p align="left">
  <img src="https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/Data_Analysis-0A66C2?style=for-the-badge" />
</p>

| Tool | Purpose |
|:---|:---|
| Microsoft Excel | Data exploration and lookup table development |
| Pivot Tables | Grouping and analysing eligibility patterns |
| Percentage Calculations | Estimating lounge eligibility rates |
| Python (Pandas) | Possible reproduction and automation of group calculations |

---

## 📁 Project Files

| File | Description |
|:---|:---|
| `Lounge_Eligibility_Lookup__Task1_.xlsx` | Completed lookup table and justification |
| `British_Airways_Summer_Schedule_Dataset.xlsx` | Original Forage dataset |

---

## 👨‍💻 Author

**Jahangir Ali**

Data Science Enthusiast | Aspiring Machine Learning Engineer

Interested in Data Engineering, Machine Learning, Data Analytics and building intelligent solutions to real-world problems.

<p align="center">
  <img src="https://img.shields.io/badge/Project-British%20Airways%20Forage-075AAA?style=flat-square" />
  <img src="https://img.shields.io/badge/Focus-Data%20Science-39A9DB?style=flat-square" />
</p>

<p align="center">
  <i>Turning raw data into meaningful insights, one project at a time.</i>
</p>

---

<p align="center">
  <sub>British Airways Data Science Virtual Experience — Forage | Task 1</sub>
</p>
