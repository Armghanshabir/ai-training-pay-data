# AI Training Pay Data

How much AI training jobs pay, by type of work and by platform. The numbers come from 3,105 open listings on 24 December 2026.

**See the charts: https://armghanshabir.github.io/ai-training-pay-data/**

- Median pay: **$65 an hour**
- Half of listings pay between $36 and $110 an hour

## Pay by type of work

| Type of work | Median | Middle half | Listings |
|---|---:|---:|---:|
| Legal | $120 | $83–$130 | 149 |
| Medical and health | $100 | $63–$130 | 323 |
| Engineering | $90 | $57–$125 | 223 |
| Finance | $90 | $65–$125 | 182 |
| Data science | $83 | $65–$100 | 45 |
| Science (STEM) | $83 | $45–$125 | 289 |
| Coding | $75 | $63–$90 | 318 |
| Mathematics | $73 | $32–$100 | 32 |
| Business | $67 | $36–$105 | 182 |
| Creative | $45 | $35–$77 | 76 |
| AI evaluation | $41 | $15–$115 | 200 |
| Language | $37 | $36–$37 | 497 |
| Audio and voice | $30 | $23–$36 | 193 |
| Data annotation | $20 | $12–$30 | 70 |

## Pay by platform

| Platform | Median | Middle half | Listings |
|---|---:|---:|---:|
| Alpheva AI | $183 | $128–$205 | 130 |
| HUMXN | $163 | $73–$194 | 27 |
| Prolific | $130 | $130–$130 | 179 |
| DataAnnotation | $125 | $40–$125 | 157 |
| Workbolt | $100 | $100–$108 | 27 |
| Micro1 | $90 | $50–$125 | 335 |
| RemoExperts | $90 | $68–$100 | 31 |
| Mercor | $85 | $50–$105 | 332 |
| Sovrano AI | $83 | $83–$83 | 20 |
| Patronus AI | $80 | $80–$100 | 72 |
| AfterQuery | $77 | $50–$111 | 296 |
| YPAI | $72 | $40–$103 | 282 |
| Alignerr | $65 | $30–$83 | 167 |
| Braintrust | $54 | $23–$93 | 38 |
| Anyone AI | $50 | $40–$65 | 46 |
| Claru | $45 | $29–$78 | 20 |
| Grayder | $44 | $26–$76 | 32 |
| Meridial | $37 | $36–$37 | 571 |
| Rise Data Labs | $30 | $30–$35 | 95 |
| Innodata | $16 | $15–$18 | 34 |
| Truelancer | $16 | $13–$81 | 32 |
| Volga Partners | $13 | $8–$23 | 62 |
| Visora | $12 | $12–$12 | 21 |

A high platform median often means it lists more expert roles, not that it pays more for the same job.

## Files

| File | What's in it |
|---|---|
| [`data/pay-by-work-type.csv`](data/pay-by-work-type.csv) | Pay for each type of work |
| [`data/pay-by-platform.csv`](data/pay-by-platform.csv) | Pay for each platform |

Columns: name, number of listings, number of platforms, 25th percentile, median and 75th percentile (US dollars per hour), and the snapshot date.

## Where the data comes from

[AITrainerGigs](https://aitrainergigs.com) collects open AI training, data annotation and AI evaluation jobs from 77 platforms and checks them daily. This repo has summary numbers only, not individual listings.

- Only jobs with a clear hourly rate in US dollars are used. For a range, the midpoint is used.
- Identical listings from one platform count once.
- Left out: jobs with no pay listed, pay per task, "up to" rates, and pay per hour of recorded audio.
- Groups with fewer than 20 usable listings aren't shown.
- These are rates offered in listings, not what workers end up earning.

## Use the data

Free to use under [CC BY 4.0](LICENSE). Please credit it like this:

> Source: [AITrainerGigs](https://aitrainergigs.com), AI Training Pay Data, December 2026

## About

Made by the owner of AITrainerGigs. That site earns a referral fee from some of the platforms listed here. It has no effect on these numbers.
