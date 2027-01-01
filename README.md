<p align="center"><img src="assets/banner.svg" alt="HR, Attendance & Payroll System in Google Sheets" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets"> <img src="https://img.shields.io/badge/2026-13807A?style=for-the-badge" alt="2026"> <img src="https://img.shields.io/badge/Demo%20data-6E7781?style=for-the-badge" alt="Demo data"></p>

# HR, Attendance & Payroll System in Google Sheets

**Google Sheets | 2026 | Freelance, for a retail shop and an online team (first version Feb 2026, rebuilt Dec 2026)**

One system that takes daily attendance and turns it into each employee's net salary every month, with leave rules, advances, bonuses and a yearly total, all by formula.

> [!NOTE]
> This is a demo rebuilt with **made-up data**. It shows how the real system was designed and built; no client or employer data is included.

### Real project vs this demo

| | Real project | This demo |
|---|---|---|
| Employees on payroll | 30+ | 12 |
| Teams | Retail shop teams and an online team | Shop and online team |
| Months of attendance | All 12 months of 2026 | 2 months |

<sub>Real figures are counts only, from my CV and the client's sheets. No salaries or names are shared.</sub>


### Project details

| | |
|---|---|
| **Role** | Designed and built it on my own as a freelance project, then rebuilt it into one standard layout |
| **Client** | A perfume retail business: shop staff and an online team, 30+ employees |
| **Timeline** | First version: about a week, closed in February 2026. Rebuild: about two days, closed in December 2026, with all 12 months of 2026 moved into the new layout. The formulas and layout take under an hour; most of the time goes into entering and checking the data (dates are when the last task was done) |
| **Rules in the sheet** | 4 leave days a month, an absence beyond them deducted as one day, an absence without notice deducted as a day and a half, and an alert when a fifth leave day is given |
| **Automation** | Day notes such as deduction, advance and bonus are read by formula into their own columns, and deductions given in parts of a day are worked out from the daily wage |
| **Yearly total** | Salary and advances shown side by side per person, with nothing counted twice |
| **Time saved** | Month-end payroll for 30+ employees went from about two days to less than an hour |

## Contents

[Problem](#the-problem-it-solved) · [Before and after](#before-and-after) · [How it works](#how-it-works) · [Preview](#preview) · [Walkthrough](#walkthrough-every-tab-in-order) · [How I built it](#how-i-built-it) · [Key formulas](#key-formulas) · [Try it](#try-the-sample)

## The problem it solved

- Salaries were worked out by hand at the end of every month.
- Each month's sheet had a different layout, so mistakes were common and months could not be compared.
- Advances, bonuses and deductions were written as notes and had to be added up one by one.
- There was no single yearly figure for what each person was paid.

## Before and after

| Before | After |
|---|---|
| Salaries worked out by hand every month. | Net salary comes straight out of the attendance sheet. |
| A different layout each month. | Same layout every month; rules in one Settings tab. |
| Advances and bonuses added up from notes one by one. | Notes turn into numbers by formula; yearly total ready any time. |

## Results

- **Payroll for 30+ employees across a retail shop and an online team.**

<sub>Scale of the real system, from my CV.</sub>

## How it works

```mermaid
flowchart LR
    S0["Names"] --> H["Payroll (monthly)"]
    S1["Settings"] --> H["Payroll (monthly)"]
    S2["Attendance (monthly)"] --> H["Payroll (monthly)"]
    H --> Z["Year_Total"]
    classDef hub fill:#0B2545,color:#fff,stroke:#13807A
    class H,Z hub
```

| Tab / File | What it holds |
|---|---|
| Settings | Working days, overtime rate, leave allowance and deduction rules |
| Names | Every employee once, each with their own colour |
| Attendance_Jan, Attendance_Feb | Daily attendance, notes and leave alerts |
| Payroll_Jan, Payroll_Feb | Monthly payroll with net salary per employee |
| Year_Total | What each person was paid per month, with advances shown on their own |

## Preview

**Monthly payroll: from salary due to net salary**

<img src="assets/payroll.png" alt="Monthly payroll: from salary due to net salary" width="100%">

**Daily attendance with notes read automatically and leave alerts**

<img src="assets/attendance.png" alt="Daily attendance with notes read automatically and leave alerts" width="100%">

**Yearly total with advances shown on their own**

<img src="assets/year-total.png" alt="Yearly total with advances shown on their own" width="100%">

## Walkthrough: every tab in order

The same order the work is done in. All data is made up.

**1. Settings**

All the rules in one place: working days per month, overtime rate, paid leave days, and how many days each absence type deducts. Change a number here and every payroll updates.

<img src="assets/walkthrough/01-settings.png" alt="1. Settings" width="100%">

**2. Names**

The employee list with team, salary, daily hours, incentive eligibility, and start and end dates. Each name has its own colour so it is easy to follow across the month.

<img src="assets/walkthrough/02-names.png" alt="2. Names" width="100%">

**3. Monthly attendance (January)**

One row per employee per day: status, check-in and check-out, worked and overtime hours. Notes like "Bonus 300" or "Deduction 0.25" are read by formulas into their own columns.

<img src="assets/walkthrough/03-attendance-jan.png" alt="3. Monthly attendance (January)" width="100%">

**Status dropdown**

Present, Leave, Absent (no notice), each with its own colour.

<img src="assets/walkthrough/03b-status-dropdown.png" alt="Status dropdown" width="100%">

**Leave alert**

When an employee goes over the paid leave allowance, the alert column flags it on that day.

<img src="assets/walkthrough/03c-leave-alerts.png" alt="Leave alert" width="100%">

**4. Monthly attendance (February)**

The next month in the same layout, with its own working days from Settings.

<img src="assets/walkthrough/04-attendance-feb.png" alt="4. Monthly attendance (February)" width="100%">

**5. Payroll (January)**

Salary due, days present, leave, absence, overtime pay, deductions, advances, bonus, incentive and the final net salary, all calculated from the attendance tab.

<img src="assets/walkthrough/05-payroll-jan.png" alt="5. Payroll (January)" width="100%">

**6. Payroll (February)**

Same calculation for February, including a part-month salary for an employee who left mid-month.

<img src="assets/walkthrough/06-payroll-feb.png" alt="6. Payroll (February)" width="100%">

**7. Year total**

Everything paid per employee across the months, with advances shown separately from net salary.

<img src="assets/walkthrough/07-year-total.png" alt="7. Year total" width="100%">

## How I built it

| Step | What I did | Tools |
|:---:|---|---|
| **1** | Built one Names tab with every employee once: team, salary, daily hours, incentive, start and end dates | Google Sheets, colour coding |
| **2** | Put all the pay rules in one Settings tab, so a rule changes in one place | Named settings cells |
| **3** | Made one monthly attendance tab in a fixed layout that is copied for each new month | Dropdowns, data validation |
| **4** | Calculated worked hours and overtime from check-in and check-out | Time formulas, MAX |
| **5** | Made the notes column read itself: Advance, Bonus and Deduction amounts move into their own columns | LEFT, MID, VALUE |
| **6** | Added the leave rule and an alert when someone goes over the allowance | COUNTIFS, conditional formatting |
| **7** | Built the monthly payroll: salary due (pro-rated for joiners and leavers), overtime, deductions, advances, bonus, incentive and net salary | SUMIF, COUNTIFS, VLOOKUP |
| **8** | Built the yearly total with advances shown on their own, so nothing is counted twice | SUMIF across month tabs |
| **9** | Checked every total against the source rows before using it | Manual review |

## Outcome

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

`Google Sheets` · `SUMIF / COUNTIFS` · `VLOOKUP` · `Text formulas (LEFT, MID, VALUE)` · `Data validation dropdowns` · `Conditional formatting`

## Try the sample

Download [`sample/attendance_payroll_sample.xlsx`](sample/attendance_payroll_sample.xlsx): 12 employees (shop and online team), two full months of attendance, payroll and a yearly total.

## Skill this project added

A linked HR system: one master list feeding every month, rules in one place, and free-text notes turned into numbers by formula.

---

<p align="center"><b>Elhousain Salah Moustafa</b> · Operations &amp; Data Analytics · <a href="https://www.linkedin.com/in/elhousain-salah-moustafa">LinkedIn</a> · <a href="https://github.com/elhousainsalah">All projects</a></p>
