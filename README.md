# Attendance & Payroll System

**Google Sheets | 2026 | Freelance, for retail branches and an online team**

> This repository is a demo rebuilt with made-up sample data. It shows the design and logic of the real project; no client or employer data is included.

## The problem
Attendance was recorded daily, but salaries were calculated by hand at the end of each month: hours, overtime, absences, advances and bonuses for every employee. It was slow and mistakes were common.

## What the system does
- Keeps one **employee record** per person: branch or team, monthly salary, daily hours, incentive, join and exit dates.
- Records **daily attendance** per month: status, check-in, check-out, worked hours and overtime.
- Pays only the days an employee was employed that month (**pro-rated** for people who join or leave).
- Calculates **overtime pay, absence deductions, advances, bonuses and incentives**.
- Produces the **net salary** for every employee and the monthly totals.
- Rules such as working days and overtime rate live in one **Settings** tab.

## Sheet structure
| Tab | Purpose |
|---|---|
| Payroll_Jan | Monthly payroll with net salary per employee |
| Employees | Employee master data |
| Settings | Working days, overtime rate, absence rule |
| Attendance_Jan | Daily attendance with hours and overtime |
| Advances | Salary advances during the month |
| Bonuses | One-off bonuses with the reason |

## Key formulas
```
Worked hours        =IF(D2="Present",ROUND((F2-E2)*24,2),0)
Overtime hours      =MAX(0,G2-VLOOKUP(B2,Employees!$A:$E,5,FALSE))
Days present        =COUNTIFS(Attendance_Jan!B:B,A2,Attendance_Jan!D:D,"Present")
Salary due          =ROUND(MIN(D2,D2*E2/Settings!$B$2),2)
Overtime pay        =ROUND(J2*K2*Settings!$B$3,2)
Net salary          =ROUND(F2+L2+O2+P2-M2-N2,2)
```

## Sample file
[`sample/attendance_payroll_sample.xlsx`](sample/attendance_payroll_sample.xlsx): 12 employees across 2 branches and an online team, one full month of attendance.

## Skill this project added
Building a linked multi-sheet system where one master tab feeds monthly sheets, and turning HR payroll rules into formulas.
