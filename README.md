#  Staff Attendance Dashboard

**Author:** Anzela Rizakova  
**Licence:** MIT

## Project Overview

The project uses Power BI, Power Query, and DAX to explore staff attendance trends, absence rates, punctuality, and early departures through KPI indicators, analytical measures, and interactive visualisations.

The analysis examines staff attendance using a synthetic dataset containing staff sign-in and sign-out records, attendance information, and absence-related attributes.

The dataset consists of four files:
1.	personal_attendance_A_site.csv: Staff sign-in and sign-out records for Site A.
2.	personal_attendance_B_site.csv: Staff sign-in and sign-out records for Site B.
3.	personal_info.xlsx: Staff information, including roles, scheduled start times, employment start dates, and leaving dates.
4.	calendar.xlsx: Business calendar containing information about working days 

![Dashboard Screenshot](Assets/dashboard_all_pages.png)
---

## What This Project Covers
- Creating a fictional dataset using Python
- Data loading, cleaning, and transformation using Power Query 
-  Appending staff attendance records from two sites 
-  Data modelling and development of custom DAX measures 
-  Development of an interactive multi-page Power BI dashboard: 
•	Executive Dashboard
•	Attendance Calendar
-  Staff attendance analysis, including working days, days attended, days absent, and attendance rates 
-  Absence trend analysis over time 
-  Individual staff attendance and absence analysis 
-  Punctuality analysis, including late arrival frequency and duration 
-  Early departure analysis, including sign-out reasons 
-  Attendance calculations accounting for individual employment start and leaving dates 
-  Interactive visualisations, including: 
•	KPI Cards
•	Gauge Charts
•	Line Charts
•	Bar and Column Charts
•	Matrix Tables
•	Calendar Visualisations
-  Interactive date selection and filtering 
-  Bookmark navigation and reset-filter functionality 
-  Data-driven insights into staff attendance patterns, punctuality, and absences

---

## Repository Structure

```text
Assets/                                     # Screenshots and visual outputs from the analysis
│
|── dashboard_all_pages.png # image created by AI
|── office_personel.png # image created by AI
└── designer.png #image created by AI

Data/      
├── calendar.xlsx
├── personel_info.xlsx                                 
   ── personal_attendance_A_site.csv # raw version of the dataset
└── personal_attendance_B_site.csv # raw version of the dataset

PBIX/
└── staff_attendance_pwbi_dashboard.pbix   # Power BI dashboard 

Docs/                                        # Project documentation and reports
├── dataset_info.png  # dataset structure
├── Python_dataset_generation.png  # Python code for dataset generation
└── staff_attendance_pwbi_dashboard.pdf            # Power BI dashboard's pdf copy

LICENSE                                      # MIT License
README.md                                    # Project overview and documentation

```

---

## Dataset Information
# calendar

| Column | Description |
|----------|------------|
| Calendar Date | January 2023 – December 2023 |
| Weekday| Days of the week (1-7) |
| General | Classification of days as working days or closure days |

# personal_info

| Column | Description |
|----------|------------|
| Forename | Staff member’s forename |
| Surname | Staff member’s surname |
| Job title | Staff member’s job title |
| Job category | Staff member’s job category |
| Site | Staff member’s work location |
| Start time | scheduled daily start time |
| Start date | Contract start date |
| Leave Date | Contract end date |

# personal_attendance_A_site

| Column | Description |
|----------|------------|
| First name | Staff member’s forename |
| Surname | Staff member’s surname |
| Event date/time | Date and time of staff sign-in or sign-out|
| Event type | IN – sign in, OUT – sign out |
| Reason | Reason for signing out |
| Location | Site name |


---

## Limitations
- Synthetic Data: The project uses artificially generated attendance records. While designed to simulate realistic attendance patterns, the findings do not represent actual organisational performance.
- Attendance Recording Accuracy: The analysis relies on recorded sign-in and sign-out events. Missing or incorrect records may affect attendance calculations.
- Absence Classification: The dataset does not provide detailed absence categories, limiting analysis of different absence types and their underlying causes.
- Scheduled Working Hours: Attendance calculations use scheduled start times but do not account for individual working patterns, flexible arrangements, or changes to staff schedules.
- External Factors: The analysis does not account for external influences such as seasonal illnesses, personal circumstances, or operational changes that may affect attendance.

## Key observations
- Overall Attendance: The average staff attendance rate is 92%. 
- Daily Absence: An average of 15 staff members are absent each working day, out of a total workforce of 196 employees. 
- Seasonal Trends: January, July, and August recorded the lowest attendance rates, each falling below 88%. 
- Individual Attendance: Femi Ogunleye and Isabella Walker recorded the lowest attendance rates at 78% each. 
- Punctuality: Niamh Walsh recorded the highest number of late sign-ins, with 53 out of 248 sign-ins (21.4%). 
- Late Arrivals: The average delay was 3 minutes, with a maximum recorded delay of 45 minutes. 
- Early Departures: A total of 814 early sign-outs were recorded due to sickness.

## How to Use the Dashboard

1. Download and install Power BI Desktop.
2. Clone the repository:
```Shell
git clone https://github.com/anzelary/staff_attendance_pwbi_dashboard.git
cd staff_attendance_pwbi_dashboard
```
3. Open:

```text
PBIX/ staff_attendance_pwbi_dashboard.pbix
```

4. If required, reconnect the dataset:

```text
Data/
```

4. Refresh the model.
5. Explore the report pages using the interactive filters and slicers.

---

## Technologies Used

- **Python: pandas, numpy, pathlib ** - Synthetic dataset generation 
- **Power BI Desktop** - Dashboard development and reporting
- **Power Query** - Data extraction, transformation and loading (ETL)
- **DAX** - KPIs, calculated columns and measures
- **CSV Dataset** - Source sales data
- **Data Modelling** - Relationships and analytical calculations
- **Interactive Visualisations** - KPI cards, charts, matrices, and interactive filters for exploring attendance patterns and trends.

---

## Visual Outputs

Dashboard screenshots can be found in the **Assets/** folder.  
A complete project report is available in:
```text
Docs/staff_attendance_dashboard.pdf
```

---

## License

This project is licensed under the [MIT License](LICENSE).

