# Student Performance Dashboard

## Project Overview
The Student Performance Dashboard is an interactive data visualization project created using **Microsoft Power BI**.

The main purpose of this project is to analyze student academic performance, attendance records, and behavior patterns through interactive reports
and visualizations.

## Objectives
- Analyze overall student performance.
- Monitor student attendance percentage.
- Compare subject-wise average scores.
- Understand student behavior patterns.
- View individual student details.
- Make data analysis easier through interactive dashboards.

## Tools & Technologies
- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV Files

## Dataset
This project uses four CSV datasets:

1. Students
2. Scores
3. Attendance
4. Behavior

The tables are connected using the `StudentID` field.

## Dashboard Pages

### 1. Main Dashboard
The Main Dashboard provides an overall view of student performance.

KPI Cards:
- Average Score
- Behavior Count
- Attendance %
- Total Students

Visualizations:
- Subject-wise Average Score
- Performance Trend
- Behavior Distribution
- Student Performance Table

Slicers:
- Class
- Gender
- Subject

### 2. Student Profile
The Student Profile page provides detailed student-related information.

KPI Cards:
- Total Students
- Top Score
- Average Score
- Pass Rate
- Attendance %

Visualizations:
- Subject-wise Performance Chart
- Behavior Summary Donut Chart
- Student Academic Details Table

Interactive Feature:
- Drill-through functionality to view student-related details.

### 3. Student Tooltip
The Student Tooltip page displays additional student information.

Details displayed:
- Student Name
- Student ID
- Class
- Average Score
- Attendance Percentage

The report page tooltip provides additional information when hovering over the connected visual.

## DAX Measures

### Total Students
```DAX
Total Students =
DISTINCTCOUNT('Students - Students csv'[StudentID])
```

### Average Score
```DAX
Average Score =
AVERAGE('Scores - Scores csv'[Score])
```

### Attendance Percentage
```DAX
Attendance % =
DIVIDE(
    CALCULATE(
        COUNTROWS('Attendance - Attendance csv'),
        'Attendance - Attendance csv'[Status] = "Present"
    ),
    COUNTROWS('Attendance - Attendance csv'),
    0
)
```

### Behavior Count
```DAX
Behavior Count =
COUNTROWS('Behavior - Behavior csv')
```

### Top Score
```DAX
Top Score =
MAX('Scores - Scores csv'[Score])
```

### Pass Rate
```DAX
Pass Rate =
DIVIDE(
    CALCULATE(
        DISTINCTCOUNT('Scores - Scores csv'[StudentID]),
        FILTER(
            'Scores - Scores csv',
            DIVIDE(
                'Scores - Scores csv'[Score],
                'Scores - Scores csv'[MaxScore],
                0
            ) >= 0.50
        )
    ),
    DISTINCTCOUNT('Scores - Scores csv'[StudentID]),
    0
)
```

## Key Features
- Interactive slicers
- KPI Cards
- Subject-wise performance analysis
- Performance trend analysis
- Behavior distribution analysis
- Student details table
- Drill-through navigation
- Report page tooltips

## Project Outcome
This project provides an interactive way to analyze student academic performance, attendance, and behavior.

It helps users understand student performance patterns and explore student-related information through Power BI visualizations.

## Conclusion
The Student Performance Dashboard demonstrates the use of Power BI, DAX, data modeling, and interactive visualizations to create an informative student 
analytics report.



Project Title: Student Performance Dashboard
Created by: prachi bhuva

<img width="1162" height="672" alt="Screenshot 2026-12-01 190746" src="https://github.com/user-attachments/assets/ed0b9aad-93e4-492c-8071-e66451f8ded1" />
<img width="1306" height="678" alt="Screenshot 2026-12-01 185215" src="https://github.com/user-attachments/assets/2cd1d870-208d-45a1-96cb-cced138dd543" />
<img width="1165" height="662" alt="Screenshot 2026-12-01 190804" src="https://github.com/user-attachments/assets/faece5db-dcf2-4e2e-ad9a-a34104e09b98" />
<img width="737" height="510" alt="Screenshot 2026-12-01 145933" src="https://github.com/user-attachments/assets/aacc8398-2dee-4849-8cb9-f0604e70b505" />
