# Attendance, Payroll & HR System

**Google Sheets | 2026 | Freelance, for a retail shop and an online team (first version Feb 2026, rebuilt Dec 2026)**

> This repository is a demo rebuilt with made-up sample data. It shows the design and logic of the real project; no client or employer data is included.

## The problem
Attendance was recorded daily, but salaries were worked out by hand at the end of each month: hours, overtime, leave, absences, advances and bonuses for every employee. Each month's sheet had a different layout, and the yearly salary cost was hard to total.

## What the system does
- One **Names** tab holds every employee once: team, salary, daily hours, incentive eligibility, start and end dates. Each person keeps the same colour in every tab.
- One **attendance tab per month**, all in the same layout, so a new month is a copy of the last one.
- **Notes are read automatically:** typing "Advance 500", "Bonus 300" or "Deduction 0.25" in the notes column moves the amount into the right column.
- **Leave rules:** a set number of paid leave days per month; leave beyond it is deducted as one day, and an absence without notice as a day and a half. A row is flagged as soon as someone goes over the leave allowance.
- Pays only the days a person was employed that month (**pro-rated** for people who join or leave).
- Calculates **overtime pay, deductions, advances, bonuses, incentives and net salary** for every employee.
- A **Year_Total** tab shows what each person was paid per month, with advances shown on their own so nothing is counted twice.
- All rules (working days, overtime rate, leave allowance, deduction days, incentive) live in one **Settings** tab.

## Sheet structure
| Tab | Purpose |
|---|---|
| Year_Total | Paid per person per month, advances and net salary paid |
| Payroll_Feb, Payroll_Jan | Monthly payroll with net salary per employee |
| Attendance_Feb, Attendance_Jan | Daily attendance, notes and leave alerts |
| Names | Employee master data |
| Settings | Working days, overtime rate, leave and deduction rules |

## Key formulas
```
Worked hours         =IF(D2="Present",ROUND((F2-E2)*24,2),0)
Advance from notes   =IF(LEFT(I2,7)="Advance",VALUE(TRIM(MID(I2,8,20))),0)
Leave alert          =IF(AND(D2="Leave",COUNTIFS($B$2:B2,B2,$D$2:D2,"Leave")>Settings!$B$4),"Over leave allowance","")
Salary due           =ROUND(MIN(D2,D2*E2/Settings!$B$2),2)
Days deducted        =MAX(0,H2-Settings!$B$4)*Settings!$B$5+I2*Settings!$B$6+SUMIF(Attendance_Jan!B:B,A2,Attendance_Jan!L:L)
Net salary           =ROUND(F2+M2+Q2+R2-O2-P2,2)
```

## Sample file
[`sample/attendance_payroll_sample.xlsx`](sample/attendance_payroll_sample.xlsx): 12 employees (shop and online team), two full months of attendance, payroll and a yearly total.

## Skill this project added
Building a linked HR system where one master tab feeds every month, rules live in one place, and free-text notes are turned into numbers by formula.
