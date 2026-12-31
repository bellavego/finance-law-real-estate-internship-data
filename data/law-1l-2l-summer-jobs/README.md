# 1L and 2L summer jobs with closing dates

Open 1L and 2L summer positions in the United States: law firms, companies, public interest groups and government, with the summer, the closing date and the pay where the employer states them.

389 postings at 102 employers, as of December 30, 2026. 98 state a closing date. Pay is filled in for 86.

## Files

- [postings.csv](postings.csv): one line for each posting (389 rows)

## Columns

| Column | Type | Meaning |
| --- | --- | --- |
| `posting_id` | string | Short code made from the posting address. It stays the same in later versions, so versions can be joined. |
| `employer` | string | Employer named in the posting. |
| `program` | string | Job title as the employer wrote it. |
| `student_year` | string | 1L or 2L, by the year the program is named for. |
| `summer` | string | Year of the summer. Blank when we found none. |
| `city` | string | City, or several separated by "; ". Blank when none is stated. |
| `state` | string | Two-letter US state code, in the same order without repeats. |
| `class_year` | string | Who it is for: the graduation window the employer states when we found one, otherwise the class that summer normally hires. |
| `first_posted` | date | Day the employer first published the posting where its site tells us, otherwise the earliest posting date it showed. |
| `closing_date` | date | Closing date the employer states. Blank = none found. Many programs fill before it. |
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

- A 2L program for summer 2028 is open to students who are 1Ls during the 2026-27 school year. Use summer and class_year together.
- Pay is only what the employer states. When we could not confirm a figure we left it out, so missing pay does not mean the employer states none.
- It covers postings that were open on the date of the version. A posting that has closed or been filled is gone, so this is not a full history.
- Postings that went up in the last 3 days are left out.
- It covers the employers BellAveGo reads, not every employer in the United States, and it is not a random sample. New York, California and other places that require pay in job ads appear more often among roles with pay.

## Ideas

- Compare 1L and 2L timing.
- See which cities post most positions.
- Compare firms that state a closing date with firms that do not.

## Source

Source: [BellAveGo, 1L and 2L summer associate tracker](https://www.bellavego.com/summer-associate-tracker), as of December 30, 2026.
