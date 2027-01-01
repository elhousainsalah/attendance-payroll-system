# HR, Attendance & Payroll System in Google Sheets

**Google Sheets | 2026 | Freelance, for a retail shop and an online team (first version Feb 2026, rebuilt Dec 2026)**

One system that takes daily attendance and turns it into each employee's net salary every month, with leave rules, advances, bonuses and a yearly total, all by formula.

> **Note:** This is a demo rebuilt with made-up data. It shows how the real system was designed and built; no client or employer data is included.

## The problem it solved

- Salaries were worked out by hand at the end of every month.
- Each month's sheet had a different layout, so mistakes were common and months could not be compared.
- Advances, bonuses and deductions were written as notes and had to be added up one by one.
- There was no single yearly figure for what each person was paid.

## What's inside

| Tab / File | What it holds |
|---|---|
| Year_Total | What each person was paid per month, with advances shown on their own |
| Payroll_Jan, Payroll_Feb | Monthly payroll with net salary per employee |
| Attendance_Jan, Attendance_Feb | Daily attendance, notes and leave alerts |
| Names | Every employee once, each with their own colour |
| Settings | Working days, overtime rate, leave allowance and deduction rules |

## How I built it

| Step | What I did | Tools |
|---|---|---|
| 1 | Built one Names tab with every employee once: team, salary, daily hours, incentive, start and end dates | Google Sheets, colour coding |
| 2 | Put all the pay rules in one Settings tab, so a rule changes in one place | Named settings cells |
| 3 | Made one monthly attendance tab in a fixed layout that is copied for each new month | Dropdowns, data validation |
| 4 | Calculated worked hours and overtime from check-in and check-out | Time formulas, MAX |
| 5 | Made the notes column read itself: Advance, Bonus and Deduction amounts move into their own columns | LEFT, MID, VALUE |
| 6 | Added the leave rule and an alert when someone goes over the allowance | COUNTIFS, conditional formatting |
| 7 | Built the monthly payroll: salary due (pro-rated for joiners and leavers), overtime, deductions, advances, bonus, incentive and net salary | SUMIF, COUNTIFS, VLOOKUP |
| 8 | Built the yearly total with advances shown on their own, so nothing is counted twice | SUMIF across month tabs |
| 9 | Checked every total against the source rows before using it | Manual review, AI assistant (Claude) for formula checks |

## Result

- Payroll for the whole team comes out of the attendance sheet with no manual sums.
- Every month has the same layout, so months can be compared and totalled.
- The yearly salary cost per person is ready at any time.

## Key formulas

```
Worked hours        =IF(D2="Present",ROUND((F2-E2)*24,2),0)
Advance from notes  =IF(LEFT(I2,7)="Advance",VALUE(TRIM(MID(I2,8,20))),0)
Leave alert         =IF(AND(D2="Leave",COUNTIFS($B$2:B2,B2,$D$2:D2,"Leave")>Settings!$B$4),"Over leave allowance","")
Salary due          =ROUND(MIN(D2,D2*E2/Settings!$B$2),2)
Net salary          =ROUND(F2+M2+Q2+R2-O2-P2,2)
```

## Tools used

Google Sheets, SUMIF / COUNTIFS, VLOOKUP, Text formulas (LEFT, MID, VALUE), Data validation dropdowns, Conditional formatting, AI assistant (Claude)

## Try the sample

Download [`sample/attendance_payroll_sample.xlsx`](sample/attendance_payroll_sample.xlsx): 12 employees (shop and online team), two full months of attendance, payroll and a yearly total.

## Skill this project added

A linked HR system: one master list feeding every month, rules in one place, and free-text notes turned into numbers by formula.
