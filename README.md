# CRM Funnel and Channel Partner Analysis (Excel / Google Sheets)

Analysis of a real-estate CRM export to find which channel partners (CPs) to focus on, where the sales funnel leaks, and what to change to improve conversion. Built entirely with spreadsheet formulas, no code.

> The dataset is a fictional sample in the format of a CRM export, provided as part of a take-home case study for a resale property brokerage. It is not real company data.

## Dashboard

![Funnel and CP segments](images/Funnel_And_Cp_segments.png)

![Locality and RM views](images/Locality_and_RM_views.png)

## Business problem

A resale brokerage gets buyers through channel partners (local property brokers). A CP schedules a site visit for a buyer, who may revisit, make an offer, book by paying a token, and finally register the property. If the buyer backs out after booking, the booking is forfeited.

Three questions:

1. Which CPs should the sales team focus on?
2. Where does the funnel lose buyers, and why?
3. What should the team and the CRM change?

## Data

| Tab | Rows | What it holds |
| --- | --- | --- |
| Visits | 2,770 | One row per scheduled site visit (16 columns) |
| CP_Master | 240 | Channel partner details |
| Properties | 180 | Listed properties |

Period covered: 1 Jun to 23 Nov 2026.

## Approach

1. **Understand the grain.** One row is one visit, not one buyer.
2. **Clean.** Removed 60 exact duplicate rows, standardised locality names, flagged blank fields.
3. **Helper columns.** Stage flags, lead-to-visit gap, days to booking, visit-on-sold-property flag.
4. **Funnel.** Scheduled → done → revisit → offer → booked → registered, plus forfeited.
5. **CP table.** One row per CP with volume, show-up %, conversion %, forfeit %, days to booking.
6. **Segmentation.** Rule-based segments on volume and conversion.
7. **Loss drivers.** Funnel cut by lead gap, revisits, feedback, token size, locality and RM.
8. **Action plan.** Five actions, each with expected impact, owner and CRM change.

Conversion % is defined as bookings divided by done visits.

## Key findings

| Finding | Number |
| --- | --- |
| Scheduled visits that actually happen | 65% (1,759 of 2,710) |
| Bookings | 133 (7.6% of done visits) |
| Bookings forfeited | 25% (33 of 133) |
| No-show rate, same-day visit vs 7 days out | 18% vs 49% |
| Conversion with no revisit vs two revisits | 4.5% vs 19.5% |
| High-volume, low-conversion CPs | 24 CPs: 55% of visits, 19% of bookings |
| Hidden high-potential CPs | 12 CPs: 34.9% conversion on 4% of visits |
| Visits scheduled on already-registered properties | 319 |
| Done visits with no feedback recorded | 461 (none converted) |

## CP segments

| Segment | Rule | CPs | Conversion % |
| --- | --- | --- | --- |
| Star | 20+ visits, conversion 10% or more | 7 | 22.9% |
| High volume, low conversion | 20+ visits, conversion under 10% | 24 | 2.7% |
| Hidden high-potential | Under 20 visits, 2+ bookings | 12 | 34.9% |
| Occasional closer | Under 20 visits, 1 booking | 33 | 19.9% |
| Low volume, unproven | Under 20 visits, no booking | 74 | 0% |
| Dormant | No visit ever, or none in 45+ days | 90 | - |

## Recommendations

1. Schedule visits within 48 hours of the lead, with automatic reminders.
2. Make visit feedback mandatory within 24 hours and auto-create revisit tasks.
3. Check buyer budget against listed price before scheduling a visit.
4. Take booked and registered properties off the market automatically.
5. Set a minimum token linked to price and check loan status before booking.

Estimated combined effect: 35 to 45 more bookings per six months on a base of 133, and forfeitures down from 25% to about 19%. These are estimates from current rates, not tested results.

## Formulas used

| Task | Formula |
| --- | --- |
| Find duplicates | `COUNTA`, `COUNTUNIQUE`, `TEXTJOIN` |
| Clean text | `PROPER`, `TRIM`, `EXACT`, `SUMPRODUCT` |
| Funnel and CP counts | `COUNTIF`, `COUNTIFS`, `SUMIFS` |
| Averages and latest dates per CP | `AVERAGEIFS`, `MAXIFS`, `MINIFS` |
| Lookups across tabs | `INDEX` + `MATCH` |
| Segmentation | nested `IF`, `AND` |
| Leaderboard | `RANK`, `INDEX` + `MATCH` |

Example, bookings for one CP:

```
=COUNTIFS(Visits_Clean!D:D, A2, Visits_Clean!O:O, "<>")
```

Example, no-show rate for visits scheduled 7 days after the lead:

```
=COUNTIFS(S:S, 7, I:I, "No-show") / COUNTIFS(S:S, 7)
```

## Files

| File | Contents |
| --- | --- |
| `CRM_Dashboard.xlsx` | Dashboard, CP analysis, funnel, locality and RM views, data gaps, cleaned data |
| `Writeup.pdf` | Findings, data gaps and the action plan |
| `images/` | Dashboard screenshots |

## Limitations

- Many per-CP, per-RM and per-locality rates rest on fewer than 20 bookings.
- There is no buyer ID, so buyers cannot be followed across visits.
- Links such as token size and forfeiture are correlations, not proven causes.

## Tools

Google Sheets / Excel. An AI assistant was used to help with data cleaning and analysis.

## Author

B Nikhileshwar · https://www.linkedin.com/in/nikhileshwar-b-3b681b210/ · nikhileshwar2270@gmail.com

