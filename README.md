# IOTBtech International School — Student Result Dashboard

## Introduction
This project is an Excel-based student result dashboard built for IOTBtech International School. It holds academic records for 30 students across 11 departments and 7 subjects, and turns that raw data into a single-student report card: type in a Student ID, and the dashboard pulls that student's name, department, subject scores, grades, total, average, and class position automatically.

## Data Overview
The workbook has two sheets built from the same underlying data:
- **Result DB** — the master table (as an Excel Table object named `Result`), with one row per student (30 rows) and columns for Student ID, Name, Department, 7 subject scores (Maths, English, Physics, Biology, Chemistry, Agric, Geography), total, average, and position.
- **Sheet2 (Dashboard)** — a report-card layout that looks up and displays one student's record at a time, plus summary stats (class size, subject count, total, average) and a grade key.

Row and column counts are consistent across both sheets before and after the lookups run — no records are added, removed, or duplicated in the process.

## Methodology
1. **XLOOKUP** — retrieves the selected student's Name (with a "No Name" fallback) and their class Position from Result DB based on the Student ID entered on the dashboard.
2. **VLOOKUP** — retrieves the student's Department, and each of the 7 subject scores, from the `Result` table.
3. **Nested IF** — converts each subject score into a grade band (Excellent, V.Good, Good, Pass, Fail).
4. **SUM / AVERAGE / COUNTA** — compute the student's total score, average score, and the class size / subject count shown in the summary panel.

## Tools Used
Microsoft Excel (XLOOKUP, VLOOKUP, nested IF, SUM, AVERAGE, COUNTA, Excel Tables)

## Key Insights
- Class-wide average score across all 30 students is **68.96/100**, with the top performer (Chioma Okeke, Biology, 78.4 average) and the lowest performer (Tunde Balogun, Accounting, 58.9 average) about 20 points apart.
- **23 of 30 students (77%)** graded "V.Good" or higher overall; no student's overall average fell into the "Fail" band, though individual subject scores did.
- **Chemistry and English** were the strongest subjects (71.4 average each); **Maths** was the weakest (66.4 average).
- Maths had the most individual subject failures (4 students below 45), while English and Agric had none.
- By department, **Physics, Biology, and Computer Science** students posted the highest average scores (71–72.5), while **Accounting** students had the lowest department average (61.6).

## Dashboard
The dashboard sheet is a single-student report card: enter a Student ID, and it auto-populates the student's name, department, a subject-by-subject score and grade table, a total/average summary, class position, and a teacher's comments box — all driven by the lookup formulas above rather than manual entry.
<img width="660" height="542" alt="Iotbschool dashboard" src="https://github.com/user-attachments/assets/302a23d2-3eb3-4104-8787-8dddbee2a455" />


## Recommendations
- Introduce targeted Maths support/remediation, since it has both the lowest subject average and the highest fail count.
- Investigate the Accounting department's lower performance relative to other departments to identify whether it's a teaching, resource, or student-support gap.
- Add data validation (a dropdown) for Student ID entry to reduce lookup errors from typos.
- Add a class-wide summary dashboard alongside the individual one, so staff can see department and subject trends without opening the raw data.

## Conclusion
This project demonstrates how a small set of Excel lookup and logic functions (XLOOKUP, VLOOKUP, nested IF) can turn a flat student-records table into an interactive, self-service report card, cutting out repetitive manual work for teachers while giving a clear, at-a-glance view of individual and class performance.
