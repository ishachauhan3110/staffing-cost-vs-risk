# The Cheapest Staffing Plan Has a Hidden Risk

**What is the cheapest way to staff a busy bank desk, and what does that low cost put at risk?**

I built an Excel model for a textbook case about Chase Manhattan Bank's money transfer desk. The cheapest plan uses 60 people and costs $10,312 a day. It also leaves no spare staff in five of the ten working hours, so I would pay about $276 more a day for a safer plan.

**Tools:** Excel and Solver

**See the work:** [Excel model](bank_staffing_model.xlsx)

![Bar chart of the people needed and spare staff each hour. There are no spare staff from 1 to 4 PM or from 5 to 7 PM.](images/hourly_staffing.png)

## Why it matters

The desk needs 14 people at 9 AM and 60 people at 2 PM. Every transfer must be finished by 7 PM. Too many staff wastes money, and too few means late transfers.

This is resource planning: deciding who works when, within a budget and a set of rules.

## The rules

- **Full-time:** 9 AM to 5 PM, $30.10 an hour including benefits. Half take a paid lunch at 11 AM and half at noon.
- **Overtime:** 5 to 6 PM, $24.08 an hour, full-time staff only.
- **Part-time:** 4 to 7 hours in a row, $17.82 an hour.
- **Part-time limit:** no more than 40% of the 321 staff-hours needed, which is 128.4 hours.

## The cheapest plan

| Group | People | Paid hours | Daily cost |
| :--- | ---: | ---: | ---: |
| Full-time | 33 | 264 | $7,946.40 |
| Overtime | 5 of the 33 | 5 | $120.40 |
| Part-time | 27 | 126 | $2,245.32 |
| **Total** | **60** | **395** | **$10,312.12** |

| Part-time shift | People |
| :--- | ---: |
| 11 AM to 3 PM | 9 |
| 11 AM to 4 PM | 1 |
| 12 PM to 4 PM | 8 |
| 12 PM to 7 PM | 4 |
| 2 PM to 7 PM | 5 |

## What I would change

| Option | Daily cost | Change |
| :--- | ---: | ---: |
| Cheapest plan | $10,312.12 | |
| One spare person in each of the five tight hours | $10,588.56 | +$276.44 |
| Raise the part-time limit from 40% to 45% | $9,669.68 | -$642.44 |

1. **Pay for a small safety margin.** One spare person in each tight hour adds 2.7% to the daily cost, so one sick call would not leave the desk short in those hours. The 11 AM hour would still need watching, because it would have exactly enough people.
2. **Use the quiet hours.** The plan has 41 spare staff-hours: 27 before 11 AM, 13 from 4 to 5 PM, and 1 across the lunch hours. That time could go to checks and preparation.
3. **Test a higher part-time limit carefully.** It saves money on paper, but the model leaves out the cost of hiring, training and managing four more part-time staff.

## How I did it

1. Set up the pay, shifts and hourly needs in Excel.
2. Used Solver to find the lowest cost while covering every hour. Staff numbers must be whole people. Without that rule, Solver's answer includes about 32.4 full-time staff.
3. Used the same five part-time shifts to test the two changes above. Both are on the "What-If Tests" tab, with formulas that check every rule.

The five shifts are not every possible one. Allowing all 22 shifts of 4 to 7 hours gives the same lowest cost for the main plan, and slightly lower costs for the two what-if plans.

## Limits

- This is a textbook case, not work for Chase. The numbers do not describe the bank today.
- Hourly demand is treated as certain. Real days change.
- Every worker is assumed to be equally fast and accurate.
- It plans one day, not a full week with days off.

## How AI helped

**Claude** reviewed my coursework and pointed out that the whole-number rule matters. It also solved the two what-if tests and added them to the workbook, corrected some workbook notes, made the chart, and drafted this README from my report.

## Source

Case: "Chase Manhattan Bank", Chapter 3, in Balakrishnan, N., Render, B., and Stair, R. M. (2013). *Managerial Decision Modeling with Spreadsheets* (3rd ed.). Pearson. Completed for DAT 610, Decision Modeling, at Pace University.
