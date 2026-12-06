# Subscription Customer Analysis

![Dashboard](Screenshots/dashboard.png)

A data cleaning and analysis project on 1,000 subscription customers. The dataset was messy on purpose (mixed date formats, misspelled countries, prices written as text, fake emails and more). I cleaned it with **Python (pandas)** and built an interactive dashboard in **Power BI** to answer 6 business questions.

## Project files

| File | What it is |
|---|---|
| `data_cleaning_challenge.csv` | The original messy data |
| `data_cleaning.ipynb` | Python notebook with every cleaning step |
| `cleaned_data.csv` | The cleaned data (feeds Power BI) |
| `subscription_customer_dashboard.pbix` | The Power BI dashboard |
| `analysis_questions.txt` | The 6 questions the project answers |
| `Screenshots/dashboard.png` | Picture of the dashboard |

## The 6 questions

1. Which promo group makes the most purchases, and which age group buys it most?
2. What is the average feedback score in each country?
3. What percentage of customers canceled, and what is their average feedback score?
4. Do canceled customers spend less than active customers?
5. How many customers signed up per year?
6. What is the age distribution of customers, and which age group is the biggest?

## Data cleaning (Python)

The file was loaded with every column as text, so nothing was changed by accident. It started with **1,020 rows and 19 columns**.

**Step 1: Remove duplicates.** 20 exact duplicate rows were removed, leaving **1,000 rows**.

**Step 2: Clean each column.**

| Column | Problem found | What I did |
|---|---|---|
| `name` | 5 rows had the text `name,signup_date,age,income` instead of a name, 30 were empty, extra spaces, mixed upper/lower case, `Jr`/`Sr` stuck to the surname (`ChenJr.`) | Fake text made empty, spaces trimmed, case fixed, suffix separated (`Chen Jr`), all 35 empty names set to `Unknown` |
| `signup_date` | 8 different date formats, a time added to some, `—` symbols | Time removed, `—` made empty, converted to real dates. 24 empty |
| `last_login` | Same date problems, plus `never` (108 rows) | Same fix. `never` made empty (no login date exists). 135 empty |
| `age` | `24 yrs` style values, `unknown` (252 rows) | Turned into whole numbers, `unknown` made empty. 496 empty |
| `income` | `$`, `€`, `USD`, `AUD`, commas, `$57k`, brackets for negatives `($92,095)` | Symbols removed, `k` turned into 000, brackets turned into a minus sign, converted to numbers. 43 empty |
| `country` | 17 spellings of 7 countries (`Uk`, `Untied States`, `AUS`, `DEU`, `Brasil`, `España`) | Merged into 7 countries |
| `email` | Fake values (`@missing.com`, `unknown@`, `noemail`, `user at domain.com`), `at` instead of `@`, a dot at the end | Fake values made empty, `at` turned into `@`, dot removed. 47 empty |
| `phone` | Mixed formats, extensions (`ext.123`, `x99`) | Extensions, spaces, dashes and brackets removed. 31 empty |
| `purchase_amount` | `$` and commas, text instead of numbers | Symbols removed, converted to numbers |
| `preferred_contact` | `Phone`/`phone`, `email`/`Email`/`E-mail`, `—` | Merged into `Phone` and `Email`, `—` made empty. 382 empty |
| `subscription` | `Y`, `Yes`, `TRUE`, `1`, `Subscribed`, `N`, `No`, `FALSE`, `0`, `unsubscribed` | Made `Yes` or `No`. 89 empty |
| `latitude` | `9999` placeholder (34 rows), `N` letter at the end, 18 impossible values (above 90 or below -90) | Placeholder and impossible values made empty, letter removed. 52 empty |
| `longitude` | `9999` placeholder (34 rows), `E` letter at the end | Placeholder made empty, letter removed. 34 empty |
| `comments` | Extra spaces, `no comment`, reference codes (`REF: 000123`), script code | Spaces trimmed, the last three kinds made empty. Only 3 real comments remain (361 rows) |
| `product_codes` | Some separated with `\|`, some with a comma at the end | One format: `P123,P456` |
| `feedback_score` | The word `five`, and `no score` | `five` turned into 5, `no score` made empty. 85 empty |
| `canceled` | `Y`, `yes`, `N`, `no` | Made `Yes` or `No`. 300 empty kept as empty |
| `extra_json` | Two values stored in one text field | Split into `ref_id` and `promo_group` (A, B, C). 259 have no promo |

**Result:** 1,000 rows and 21 columns (the original 19 plus `ref_id` and `promo_group`), with the right data type in every column.

**Rule I followed:** missing values were left empty and never guessed. Filling in 496 missing ages or 300 missing cancel statuses would have added invented data to the analysis.

## Dashboard (Power BI)

- 5 summary cards with trend lines: total customers, cancel %, average feedback, median purchase, feedback of canceled customers
- 5 charts, one for each question
- Filters: year, country, promo group, canceled, age group
- A `Dim_Date` calendar table linked to `signup_date`
- DAX measures and calculated columns for age groups and the cancel rate

## Key findings

**1. Promo group.** Group **C** has the most purchases (267), ahead of A (237) and B (237). In group C, the biggest age group is **26-35** (32 customers).

**2. Feedback by country.** Brazil is highest and the UK is lowest, but the gap is small. The overall average is 3.07.

| Country | Average feedback |
|---|---|
| Brazil | 3.26 |
| Australia | 3.20 |
| Germany | 3.12 |
| France | 3.06 |
| Spain | 3.02 |
| United States | 2.99 |
| United Kingdom | 2.92 |

**3. Cancellations.** **51.43%** of customers canceled (360 of the 700 with a known status). Their average feedback is **3.00**, against **3.08** for active customers.

**4. Spending.** Canceled customers do **not** spend less. The median purchase is **124.98** for canceled and **122.56** for active customers, so the two groups spend about the same.

**5. Sign-ups per year.** About 200 a year.

| Year | Sign-ups |
|---|---|
| 2020 | 11 (December only) |
| 2021 | 201 |
| 2022 | 201 |
| 2023 | 194 |
| 2024 | 176 |
| 2025 | 193 |

**6. Age.** The biggest group is **26-35** (107 customers), followed by 36-45 (100).

| Age group | Customers |
|---|---|
| Under 18 | 32 |
| 18-25 | 46 |
| 26-35 | 107 |
| 36-45 | 100 |
| 46-55 | 77 |
| 56-65 | 55 |
| 65+ | 87 |

## Limitations

- **Missing ages.** 496 customers have no age, so the age results cover only 504 customers.
- **Missing cancel status.** 300 customers have no cancel status, so the cancel rate is 360 out of 700, not out of 1,000.
- **Missing sign-up dates.** 24 customers have no sign-up date and do not appear in the yearly chart. 2020 is only December, and December 2025 is only the first two days.
- **Very large purchases.** 11 purchase amounts are far above normal (10 between 5,972 and 32,480, and one of -3,357), while most purchases are between 60 and 180. For this reason I used the **median** purchase and not the average. These amounts also change question 1: by total purchase value, promo A comes first, but only because 6 of these amounts are in group A. Without them, group C leads again, which matches the purchase count.
- **Negative purchases.** 89 purchase amounts are negative. They could be refunds, so I kept them.
- **Currencies.** Incomes appear in USD, EUR and AUD, and no conversion was done. Income is not used in the 6 questions.
- **Date format assumption.** Dates with slashes (`22/02/2023`) were read as day/month/year, and dates with dashes (`12-15-22`) as month-day-year. This was based on the values in the file.
- **Other assumptions.** In `subscription`, `1` was read as Yes and `0` as No. `Jr` and `Sr` were kept as part of the name. Phone numbers were cleaned for format only, not checked to be real.
- **Small differences.** The gaps in feedback between countries, and between canceled and active customers, are small. This analysis shows patterns in the data, not causes.

## Tools

Python (pandas, numpy), Jupyter in VS Code, Power BI (DAX), Git and GitHub.
