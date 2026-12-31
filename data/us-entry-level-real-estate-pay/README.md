# US entry-level real estate pay

Pay stated by employers in open US real estate internships and first jobs (analyst and associate titles that ask for at most 1 year as a minimum, or give no number), one line for each posting.

122 postings at 43 employers, as of December 30, 2026.

| Level | Employers | Postings | Median yearly rate |
| --- | ---: | ---: | ---: |
| first job | 17 | 20 | $90,000 |
| internship | 33 | 102 | $47,800 |

Median across employers, each counted once, at the middle of its range and as a full-year rate. All student levels are together, MBA and PhD included. Groups with fewer than 5 employers are not shown.

## Files

- [postings.csv](postings.csv): one line for each posting (122 rows)

## Columns

| Column | Type | Meaning |
| --- | --- | --- |
| `posting_id` | string | Short code made from the posting address. It stays the same in later versions, so versions can be joined. |
| `employer` | string | Employer named in the posting. |
| `program` | string | Job title as the employer wrote it. |
| `level` | string | internship or first job. |
| `summer` | string | For internships, the year when stated. |
| `city` | string | City, or several separated by "; ". Blank when none is stated. |
| `state` | string | Two-letter US state code, in the same order without repeats. |
| `experience_stated` | string | Years of experience the posting asks for. Blank = it gives no number or we found none. |
| `first_posted` | date | Day the employer first published the posting where its site tells us, otherwise the earliest posting date it showed. |
| `pay_low` | number | Lowest pay stated, in US dollars, for the time in pay_unit. |
| `pay_high` | number | Highest pay stated. Same as pay_low when one figure is given. |
| `pay_unit` | string | hour, week, month, half-month (paid twice a month), year, or whole program (one sum for the summer). |
| `yearly_low_usd` | integer | pay_low as a full year: hour x 2,080, week x 52, month x 12, half-month x 24. Blank for whole program. Interns work about 10 weeks, so this is a rate, not what they earn. |
| `yearly_high_usd` | integer | pay_high as a full year, the same way. |
| `posting_url` | url | The employer's own posting. |
| `as_of` | date | Day of this version. |

## Method

BellAveGo, a US job board for finance, law and real estate, reads employers' own career sites once a day. This table takes the postings that are free to read on the site on December 30, 2026. Roles found on another job site, roles whose stated closing date has passed and roles posted in the last 3 days are left out. Pay is copied only as a figure and never estimated. No posting text is included beyond the job title.

## Limits

- Pay is only what the employer states. When we could not confirm a figure we left it out, so missing pay does not mean the employer states none.
- This is a small table. Use it for ranges and examples, not for a national average.
- Summer internships here also appear in us-summer-internship-pay.
- It covers postings that were open on the date of the version. A posting that has closed or been filled is gone, so this is not a full history.
- It covers the employers BellAveGo reads, not every employer in the United States, and it is not a random sample. New York, California and other places that require pay in job ads appear more often among roles with pay.

## Ideas

- Compare internship and first-job rates.
- Compare cities.
- Compare employers that quote by the hour and by the year.

## Source

Source: [BellAveGo, entry-level real estate pay report](https://www.bellavego.com/reports/entry-level-real-estate-pay), as of December 30, 2026.
