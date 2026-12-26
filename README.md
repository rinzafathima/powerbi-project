# Company Reputation & Job Market Dashboard

A three-page Power BI report on how companies are rated and reviewed by employees, and how jobs, interviews and ratings vary across companies and sectors. The data appears to come from AmbitionBox, based on the source file name.

## Dashboard pages

### 1. Company Reputation & Employee Perception
- **KPIs:** total companies, average rating, total reviews, highly rated companies (rating of 4 or more)
- **Visuals:** top companies by rating, top 10 most reviewed companies, rating distribution, average rating by sector (top 10)
- **Filters:** Sector, Rating, Location, Company

### 2. Hiring & Job Market Analysis
- **KPIs:** total companies, jobs, interviews, salaries, benefits
- **Visuals:** top 10 companies by jobs, top 10 sectors by jobs, jobs vs rating (top 5 companies), interviews vs jobs (top 10 companies)
- **Filters:** Sector, Location, Rating group, Company

### 3. Sector & Location Analysis
- **KPIs:** total companies, sectors, locations, highest rated sector, top company location
- **Visuals:** companies by sector (top 10), average rating by sector (top 10), sector performance scatter chart
- **Filters:** Sector, Location, Rating, Company

## Dataset

One table, `ambitionbox_500_pages_final_R`, with 9,712 rows.

| Column | Type | Description |
|---|---|---|
| Company | Text | Company name |
| Rating | Decimal | Employee rating, 1 to 5 |
| Reviews | Whole number | Number of reviews |
| Sector | Text | Industry sector |
| Location | Text | Main location, often with a count of others (e.g. "Pune +112 other locations") |
| Salaries | Decimal | Salary count |
| Interviews | Whole number | Interview count |
| Jobs | Whole number | Job count |
| Benefits | Whole number | Benefit count |
| Rating  group | Text | Rating band (the column name has two spaces) |

## Data preparation (Power Query)

1. Load the Excel sheet and promote headers.
2. Set data types.
3. Filter to a list of sector values.
4. Remove rows with errors in Company, Rating, Reviews, Sector or Location.
5. Replace errors in Salaries, Interviews, Jobs and Benefits with 0.

## Main DAX measures

| Measure | Purpose |
|---|---|
| `total companies` | Distinct count of companies |
| `average rating` | Average of Rating |
| `total review`, `total jobs`, `total interview`, `total salaries`, `total benefits` | Column totals |
| `highly rated companies` | Distinct companies rated 4 or more |
| `total sector`, `total location` | Distinct counts |
| `Highest Rated Sector` | Sector with the highest average rating |
| `Top Company Location` | Location value with the most companies |
| `company rank`, `exact company rank` | Rank companies by average rating |


## Known limitations

- The table contains 355 fully duplicated rows, which inflate totals such as reviews and jobs.
- About 35% of rows show 0 jobs. This may mean missing data as well as no openings.
- 8 rows have no rating.
- A few Sector values contain location text (e.g. "Mangaluru +5 other locations").
- Location values combine a city with a count of other locations, so `total location` is not a count of distinct cities.
