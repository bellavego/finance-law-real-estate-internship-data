# US finance, law and real estate recruiting data

Four small tables for analysis, made from job postings on employers' own career sites. Version of December 30, 2026.

| Table | What it holds | Postings | Employers |
| --- | --- | ---: | ---: |
| [US summer internship pay: finance, law, real estate](data/us-summer-internship-pay/README.md) | Pay stated by employers in open US summer internship and summer associate postings for 2027 and 2028, one line for each posting, with employer, type of work, city and the unit the employer used. | 384 | 136 |
| [Summer 2028 finance internships: open and close](data/summer-2028-finance-internship-dates/README.md) | When employers posted summer 2028 finance internships in the United States and when they say applications close. One file has a line for each posting, the other a line for each employer. | 219 | 52 |
| [1L and 2L summer jobs with closing dates](data/law-1l-2l-summer-jobs/README.md) | Open 1L and 2L summer positions in the United States: law firms, companies, public interest groups and government, with the summer, the closing date and the pay where the employer states them. | 389 | 102 |
| [US entry-level real estate pay](data/us-entry-level-real-estate-pay/README.md) | Pay stated by employers in open US real estate internships and first jobs (analyst and associate titles that ask for at most 1 year as a minimum, or give no number), one line for each posting. | 122 | 43 |

Each folder has the CSV files, a data dictionary, the method and the limits. `datapackage.json` describes all files in [Data Package](https://datapackage.org/) form.

## Use it

```python
import pandas as pd
pay = pd.read_csv("data/us-summer-internship-pay/postings.csv")
pay.groupby("area")["yearly_high_usd"].median()
```

## Method

BellAveGo, a US job board for finance, law and real estate, reads employers' own career sites once a day. These tables take the postings that are free to read on the site on December 30, 2026. Roles found on another job site, roles whose stated closing date has passed and roles posted in the last 3 days are left out. Pay is copied only as a figure and never estimated. No posting text is included beyond the job title.

## Credit and license

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit: BellAveGo, with a link to the page the table comes from:

- [summer intern pay report](https://www.bellavego.com/reports/summer-intern-pay)
- [summer 2028 internship tracker](https://www.bellavego.com/summer-2028-tracker)
- [1L and 2L summer associate tracker](https://www.bellavego.com/summer-associate-tracker)
- [entry-level real estate pay report](https://www.bellavego.com/reports/entry-level-real-estate-pay)

Found a mistake? Open an issue with the `posting_id`.
