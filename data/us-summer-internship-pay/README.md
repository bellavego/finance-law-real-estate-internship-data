# US summer internship pay: finance, law, real estate

Pay stated by employers in open US summer internship and summer associate postings for 2027 and 2028, one line for each posting, with employer, type of work, city and the unit the employer used.

397 postings at 148 employers, as of January 1, 2027.

| Area | Employers | Postings | Median yearly rate |
| --- | ---: | ---: | ---: |
| Hedge Funds | 14 | 18 | $200,000 |
| Law Student Programs | 46 | 104 | $174,500 |
| Asset Management | 17 | 21 | $149,900 |
| Sales & Trading | 7 | 10 | $114,400 |
| Investment Banking | 29 | 131 | $110,000 |
| Private Equity | 7 | 10 | $109,200 |
| Wealth Management | 6 | 12 | $60,200 |
| Real Estate | 25 | 62 | $49,900 |

Median across employers, each counted once, at the middle of its range and as a full-year rate. All student levels are together, MBA and PhD included. Groups with fewer than 5 employers are not shown.

## Files

- [postings.csv](postings.csv): one line for each posting (397 rows)

## Columns

| Column | Type | Meaning |
| --- | --- | --- |
| `posting_id` | string | Short code made from the posting address. It stays the same in later versions, so versions can be joined. |
| `employer` | string | Employer named in the posting. |
| `program` | string | Job title as the employer wrote it. |
| `field` | string | Finance (real estate included) or Legal. |
| `area` | string | Type of work, sorted by BellAveGo from the title and the posting. |
| `summer` | string | Year of the summer. Blank when the posting does not say. |
| `level` | string | Undergraduate or not stated, MBA or summer associate, graduate student, or law student year. Read from the title. |
| `city` | string | City, or several separated by "; ". Blank when none is stated. |
| `state` | string | Two-letter US state code, in the same order without repeats. |
| `pay_low` | number | Lowest pay stated, in US dollars, for the time in pay_unit. |
| `pay_high` | number | Highest pay stated. Same as pay_low when one figure is given. |
| `pay_unit` | string | hour, week, month, half-month (paid twice a month), year, or whole program (one sum for the summer). |
| `yearly_low_usd` | integer | pay_low as a full year: hour x 2,080, week x 52, month x 12, half-month x 24. Blank for whole program. Interns work about 10 weeks, so this is a rate, not what they earn. |
| `yearly_high_usd` | integer | pay_high as a full year, the same way. |
| `pay_source` | string | "matched in posting text" = a program found the figure in the text; "read by hand" = a person read it on the posting; "same as one read by hand" = our daily scan took this figure from the posting and a person read the same figure on another posting of this employer. |
| `posting_url` | url | The employer's own posting. |
| `as_of` | date | Day of this version. |

## Method

BellAveGo, a US job board for finance, law and real estate, reads employers' own career sites once a day. This table takes the postings that are free to read on the site on January 1, 2027. Roles found on another job site, roles whose stated closing date has passed and roles posted in the last 3 days are left out. Pay is copied only as a figure and never estimated. No posting text is included beyond the job title.

## Limits

- Pay is only what the employer states. When we could not confirm a figure we left it out, so missing pay does not mean the employer states none.
- Several postings by one employer often repeat one rate. For a typical employer, take one line per employer first.
- Bonuses, housing and overtime are not included.
- It covers postings that were open on the date of the version. A posting that has closed or been filled is gone, so this is not a full history.
- It covers the employers BellAveGo reads, not every employer in the United States, and it is not a random sample. New York, California and other places that require pay in job ads appear more often among roles with pay.

## Ideas

- Compare pay across types of work and cities.
- Compare hourly and yearly quoting by employer.
- Practice cleaning and grouping: employers repeat across cities.

## Source

Source: [BellAveGo, summer intern pay report](https://www.bellavego.com/reports/summer-intern-pay), as of January 1, 2027.
