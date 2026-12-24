# Clinic Appointments Performance Analysis

An Excel project (Power Query, Power Pivot, DAX, Pivot Charts) that analyzes **720 appointments** across **6 clinics** and **18 doctors**, from **January to August 2026**.

![Home](home.png)

## 1. Business Problem

The clinic owner says: *"Doctors say they are busy, but at the end of the month the money is less than expected. What should I fix first?"*

This business scenario was used to guide the analysis. My questions were:

1. How many appointments are cancelled or missed (no-show)?
2. Do people who book early cancel or miss more?
3. Which doctors have more missed appointments, and how much revenue do they bring per hour?
4. Why do some clinics earn more than others?
5. Are some months weaker than others?

## 2. Data Preparation (Power Query)

The data was one flat table. I split it into one fact table and dimension tables:

| Table | Columns |
|---|---|
| Fact_Appointment | AppointmentID, AppointmentDate, AppointmentStatus, VisitType, BilledAmountEGP, DurationMinutes, BookedDaysInAdvance, PatientID, ID_Insurance, DoctorID, ID_Clinic |
| Dim_Patient | PatientID, PatientName, Gender, AgeGroup, PatientCity |
| Dim_Doctor | DoctorID, DoctorName, Specialty, ExperienceLevel, DoctorShift |
| Dim_Clinic | ID_Clinic, ClinicName, ClinicCity, ClinicType, ClinicManager |
| Dim_Insurance | ID_Insurance, InsurancePlan, InsuranceCompany, CoverageLevel, NetworkType, CopayPct |

I added IDs (`ID_Clinic`, `ID_Insurance`) to the tables that did not have them.

## 3. Data Model (Star Schema)

I created `Dim_Date` during data modeling. The final model has **1 fact table and 5 dimension tables**.

```mermaid
erDiagram
    Dim_Date ||--o{ Fact_Appointment : "AppointmentDate"
    Dim_Patient ||--o{ Fact_Appointment : "PatientID"
    Dim_Doctor ||--o{ Fact_Appointment : "DoctorID"
    Dim_Clinic ||--o{ Fact_Appointment : "ID_Clinic"
    Dim_Insurance ||--o{ Fact_Appointment : "ID_Insurance"
```
![Schema](StarSchema.png)

## 4. DAX

### Measures

```dax
Total_Billed_Amount := SUM(Fact_Appointment[BilledAmountEGP])

Total_Appointments := COUNTROWS(Fact_Appointment)

No-Show_Rate :=
DIVIDE(
    CALCULATE(COUNTA(Fact_Appointment[AppointmentStatus]), Fact_Appointment[AppointmentStatus] = "No Show"),
    [Total_Appointments]
)

Cancellation_Rate :=
DIVIDE(
    CALCULATE(COUNTA(Fact_Appointment[AppointmentStatus]), Fact_Appointment[AppointmentStatus] = "Cancelled"),
    [Total_Appointments]
)

Duration_Hours := DIVIDE(SUM(Fact_Appointment[DurationMinutes]), 60)

Revenue_per_Hour := DIVIDE([Total_Billed_Amount], [Duration_Hours])

Average_Visit_Value :=
DIVIDE(
    [Total_Billed_Amount],
    CALCULATE(COUNTA(Fact_Appointment[AppointmentStatus]), Fact_Appointment[AppointmentStatus] = "Completed")
)
```

### Calculated Column: booking lead time groups

```dax
= IF(Fact_Appointment[BookedDaysInAdvance] = 0, "Same Day",
    IF(Fact_Appointment[BookedDaysInAdvance] < 8, "1-7 Days",
        IF(Fact_Appointment[BookedDaysInAdvance] < 15, "8-14 Days",
            IF(Fact_Appointment[BookedDaysInAdvance] < 22, "15-21 Days",
                "22-31 Days"))))
```

## 5. How I Analyzed

For every question I followed these steps:

1. **Question:** what is the owner worried about?
2. **Measure:** use rates, not only counts, because groups have different sizes.
3. **Compare:** between lead time groups, doctors, clinics or months.
4. **Action:** what can the owner do, and how sure am I?

Notes about the data:
- Cancelled and No Show appointments have **0** billed amount and **0** duration.
- "Revenue" means **billed amount**. It is not profit, and it does not prove that the money was collected.
- **Missed** means Cancelled + No Show.

## 6. Analysis and Results

### 6.1 Overview

| Total Appointments | Billed Revenue (EGP) | Cancellation Rate | No-Show Rate |
|---|---|---|---|
| 720 | 503,725 | 9.44% | 8.33% |

- 68 appointments were cancelled and 60 were no-shows.
- About **18%** of appointments were not completed.

| Visit Type | Appointments |
|---|---|
| New Consultation | 268 |
| Follow-up | 203 |
| Routine Check-up | 172 |
| Procedure | 77 |

### 6.2 Booking Lead Time

First, I compared the number of days booked in advance for each status:

| Status | Min | Average | Max |
|---|---|---|---|
| Cancelled | 0 | 11 | 26 |
| Completed | 0 | 10 | 31 |
| No Show | 0 | 9 | 23 |

The averages are very close, so I grouped the days and compared the rates:

| Lead Time | Appointments | Completed | Cancelled | No Show | Cancellation Rate | No-Show Rate | Missed |
|---|---|---|---|---|---|---|---|
| Same Day | 97 | 77 | 8 | 12 | 8.25% | 12.37% | 20.62% |
| 1-7 Days | 196 | 167 | 15 | 14 | 7.65% | 7.14% | 14.80% |
| 8-14 Days | 232 | 184 | 25 | 23 | 10.78% | 9.91% | 20.69% |
| 15-21 Days | 149 | 125 | 14 | 10 | 9.40% | 6.71% | 16.11% |
| 22-31 Days | 46 | 39 | 6 | 1 | 13.04% | 2.17% | 15.22% |

- There is **no steady pattern** between early booking and missed appointments.
- Same-day bookings have the highest no-show rate (12.37%).
- Bookings made 22-31 days ahead have the highest cancellation rate (13.04%), but this group is small (46).

### 6.3 Doctors

| Doctor | Appointments | Billed (EGP) | Hours | Revenue per Hour | Cancellation | No-Show | Missed |
|---|---|---|---|---|---|---|---|
| Dr. Youssef Khalil | 40 | 17,800 | 13.1 | 1,355 | 10.00% | 20.00% | 30.00% |
| Dr. Mona Ibrahim | 41 | 33,625 | 15.3 | 2,193 | 14.63% | 9.76% | 24.39% |
| Dr. Karim Nassar | 45 | 28,575 | 15.3 | 1,862 | 13.33% | 8.89% | 22.22% |
| Dr. Mahmoud Adel | 33 | 33,375 | 13.6 | 2,460 | 15.15% | 6.06% | 21.21% |
| Dr. Tarek Hassan | 43 | 42,975 | 15.4 | 2,791 | 16.28% | 4.65% | 20.93% |
| Dr. Nour Ibrahim | 44 | 23,600 | 16.9 | 1,392 | 9.09% | 11.36% | 20.45% |
| Dr. Aya Samir | 45 | 34,325 | 17.8 | 1,928 | 8.89% | 11.11% | 20.00% |
| Dr. Salma Hamdy | 46 | 29,250 | 16.2 | 1,802 | 17.39% | 2.17% | 19.57% |
| Dr. Dina Mansour | 48 | 27,950 | 17.0 | 1,646 | 14.58% | 4.17% | 18.75% |
| Dr. Mariam Adel | 38 | 18,750 | 15.1 | 1,239 | 2.63% | 15.79% | 18.42% |
| Dr. Mostafa Farouk | 40 | 38,075 | 16.0 | 2,377 | 10.00% | 7.50% | 17.50% |
| Dr. Ahmed Hassan | 35 | 16,700 | 14.1 | 1,187 | 8.57% | 8.57% | 17.14% |
| Dr. Reem Ali | 41 | 23,225 | 14.9 | 1,559 | 9.76% | 7.32% | 17.07% |
| Dr. Sara Fathy | 46 | 28,200 | 18.5 | 1,524 | 2.17% | 10.87% | 13.04% |
| Dr. Omar Samir | 27 | 24,325 | 11.9 | 2,041 | 3.70% | 7.41% | 11.11% |
| Dr. Khaled Rashad | 36 | 21,425 | 14.8 | 1,444 | 5.56% | 2.78% | 8.33% |
| Dr. Amr Soliman | 38 | 36,000 | 14.8 | 2,441 | 2.63% | 5.26% | 7.89% |
| Dr. Hana Mahmoud | 34 | 25,550 | 14.7 | 1,744 | 0.00% | 5.88% | 5.88% |

- **Dr. Youssef** has the highest missed rate (30%), followed by **Dr. Mona** (24%).
- **Dr. Hana** has the lowest (6%).
- **Dr. Salma** has the highest cancellation rate (17%).
- **Dr. Tarek** has the highest revenue per hour (2,791 EGP), and **Dr. Ahmed** the lowest (1,187 EGP).

Each doctor has only 27 to 48 appointments, so these results are signals to follow up, not a judgment. Revenue per hour may also depend on the specialty.

### 6.4 Clinics

| Clinic | Appointments | Completed | Cancelled | No Show | Cancellation | No-Show | Missed | Billed (EGP) | Avg Visit Value |
|---|---|---|---|---|---|---|---|---|---|
| Mansoura Medical Hub | 131 | 111 | 13 | 7 | 9.92% | 5.34% | 15.27% | 96,850 | 872.52 |
| Tanta Care Clinic | 116 | 98 | 13 | 5 | 11.21% | 4.31% | 15.52% | 86,400 | 881.63 |
| Nasr City Family Clinic | 126 | 98 | 14 | 14 | 11.11% | 11.11% | 22.22% | 83,000 | 846.94 |
| Alexandria Health Center | 124 | 97 | 11 | 16 | 8.87% | 12.90% | 21.77% | 82,875 | 854.38 |
| Cairo Downtown Medical Center | 116 | 99 | 8 | 9 | 6.90% | 7.76% | 14.66% | 81,825 | 826.52 |
| Giza Specialist Clinic | 107 | 89 | 9 | 9 | 8.41% | 8.41% | 16.82% | 72,775 | 817.70 |

- **Mansoura** has the highest revenue, mostly because it has more completed visits.
- **Giza** has the lowest revenue, mainly because it has fewer bookings and completed visits.
- **Nasr City** and **Alexandria** have the highest missed rates (about 22%).
- **Alexandria** has more bookings than **Tanta** but less revenue: they have almost the same completed visits (97 and 98), and Tanta's average visit value is higher.

### 6.5 Months

| Month | Appointments | Billed (EGP) | Cancellation | No-Show | Missed |
|---|---|---|---|---|---|
| January | 80 | 57,275 | 6.25% | 7.50% | 13.75% |
| February | 85 | 64,425 | 7.06% | 5.88% | 12.94% |
| March | 93 | 61,825 | 10.75% | 6.45% | 17.20% |
| April | 96 | 65,050 | 14.58% | 7.29% | 21.88% |
| May | 95 | 57,000 | 17.89% | 9.47% | 27.37% |
| June | 73 | 57,225 | 5.48% | 6.85% | 12.33% |
| July | 108 | 76,150 | 8.33% | 9.26% | 17.59% |
| August | 90 | 64,775 | 3.33% | 13.33% | 16.67% |

- Revenue moved up and down with no clear trend. Changes were bigger after March.
- **July** was the best month (76,150 EGP, 108 appointments).
- **June** had the fewest appointments (73).
- **May** had many more bookings than June (95 vs 73) but almost the same revenue: 26 May appointments were not completed, compared with 9 in June. June visits also had a slightly higher average value (894 vs 826 EGP).
- **May** had the highest cancellation rate (17.89%), and **August** the highest no-show rate (13.33%).

## 7. Recommendations

1. **Confirm appointments in advance** for all bookings, not only early ones.
2. **Nasr City and Alexandria:** start the confirmation process there.
3. **Giza:** focus on getting more bookings.
4. **Doctors with high missed rates:** review their schedules and follow up with their patients.
5. **Track missed appointments every month**, not only the number of bookings.
6. **Start recording** the cancellation date and the actual start time of each visit.

## 8. Limitations and Next Steps

- 8 months of data is not enough to confirm seasonal patterns.
- There is no planned or actual start time, so waiting time cannot be measured.
- There is no cost data, so profit cannot be calculated.
- Not analyzed yet: insurance companies, patient groups, returning patients, and morning vs evening shifts.

## 9. Dashboard

The dashboard has a home page and three interactive pages.

### Overview (filter: clinic)
![Overview](Overview.png)

### Doctors (filters: shift, month)
![Doctors](Doctor.png)

### Clinics (filters: shift, month)
![Clinics](Clinic.png)

## Tools
![Microsoft Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-0F766E?style=for-the-badge)
![Power Pivot](https://img.shields.io/badge/Power_Pivot-115E59?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=for-the-badge)
![Pivot Tables](https://img.shields.io/badge/Pivot_Tables-14A396?style=for-the-badge)
![Pivot Charts](https://img.shields.io/badge/Pivot_Charts-0E7490?style=for-the-badge)
![Slicers](https://img.shields.io/badge/Slicers-E8A87C?style=for-the-badge)
