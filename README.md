# Subscription Customer Analysis

![Dashboard](Screenshots/dashboard.png)

This is a customer dataset that came very messy on purpose. I cleaned it in Python (pandas), then built a dashboard in Power BI to answer 6 questions about the customers.

## What's in this folder

- `data_cleaning_challenge.csv` - the original messy data
- `data_cleaning.ipynb` - my Python notebook with all the cleaning steps
- `cleaned_data.csv` - the cleaned data I loaded into Power BI
- `subscription_customer_dashboard.pbix` - the dashboard
- `analysis_questions.txt` - the 6 questions
- `Screenshots/dashboard.png` - a picture of the dashboard

## The questions

1. Which promo group makes the most purchases, and which age group buys it most?
2. What is the average feedback score in each country?
3. What percentage of customers canceled, and what is their average feedback score?
4. Do canceled customers spend less than active customers?
5. How many customers signed up per year?
6. What is the age distribution of customers, and which age group is the biggest?

## How I cleaned the data

I loaded everything as text first, so pandas wouldn't change anything on its own. The file had 1,020 rows. I removed 20 exact duplicates, which left 1,000 rows. After that I went through the columns one by one.

| Column | What was wrong | What I did |
|---|---|---|
| name | 5 rows had the text "name,signup_date,age,income" instead of a name. 30 were empty. Extra spaces, mixed capital letters, and Jr/Sr stuck to the surname ("ChenJr.") | Made the fake text empty, trimmed spaces, fixed the capitals, put a space before Jr/Sr, and wrote "Unknown" for the 35 empty names |
| signup_date | 8 different date formats, a time on some, and "—" symbols | Removed the time, made "—" empty, converted to real dates. 24 are empty |
| last_login | Same date problems, and 108 rows say "never" | Same fix. "never" became empty because there's no date to show. 135 are empty |
| age | Values like "24 yrs", and 252 say "unknown" | Kept only the number, made "unknown" empty. 496 are empty |
| income | $, €, USD, AUD, commas, "$57k", and brackets for negatives like ($92,095) | Removed the symbols, turned k into 000, turned brackets into a minus sign, and converted to numbers. 43 are empty |
| country | 17 spellings for 7 countries (Uk, Untied States, AUS, DEU, Brasil, España) | Merged them into 7 countries |
| email | Fake emails (@missing.com, unknown@, noemail, user at domain.com), "at" instead of "@", and a dot at the end | Made the fake ones empty, fixed the "@", removed the dot. 47 are empty |
| phone | Mixed formats and extensions (ext.123, x99) | Removed the extensions, spaces, dashes and brackets. 31 are empty |
| purchase_amount | Had $ and commas, so it was text | Removed them and converted to numbers |
| preferred_contact | Phone/phone, email/Email/E-mail, and "—" | Two values left (Phone, Email). "—" became empty. 382 are empty |
| subscription | Y, Yes, TRUE, 1, Subscribed, N, No, FALSE, 0, unsubscribed | Made everything Yes or No. 89 are empty |
| latitude | 34 rows with 9999, an "N" letter at the end, and 18 values that can't be real (above 90 or below -90) | Made the 9999 and the impossible values empty, removed the letter. 52 are empty |
| longitude | 34 rows with 9999 and an "E" at the end | Same idea. 34 are empty |
| comments | Extra spaces, "no comment", reference codes, and some script code | Trimmed spaces and made the rest empty. Only 361 real comments are left, and they're just 3 different ones |
| product_codes | Some used "\|" and some had a comma at the end | One format: P123,P456 |
| feedback_score | The word "five" and "no score" | "five" became 5, "no score" became empty. 85 are empty |
| canceled | Y, yes, N, no | Yes or No. The 300 empty ones stayed empty |
| extra_json | Two values packed into one text field | Split into ref_id and promo_group (A, B or C). 259 have no promo |

In the end I had 1,000 rows and 21 columns (the 19 original ones plus ref_id and promo_group).

One decision I kept the same everywhere: I left missing values empty instead of guessing them. I didn't want to invent 496 ages or 300 cancel statuses and show them like real data.

## The dashboard

I built it in Power BI. It has five cards at the top (total customers, cancel %, average feedback, median purchase and feedback of canceled customers), each with a small trend line. Under them are five charts, one for each question, and a filter panel for year, country, promo group, canceled and age group.

I also made a date table linked to signup_date, and used DAX for the age groups and the cancel rate.

## What I found

1. **Promo group:** group C has the most purchases (267), ahead of A and B (237 each). Inside group C, the biggest age group is 26-35 (32 customers).

2. **Feedback by country:** Brazil is the highest and the UK is the lowest, but the gap is small. The overall average is 3.07.

| Country | Average feedback |
|---|---|
| Brazil | 3.26 |
| Australia | 3.20 |
| Germany | 3.12 |
| France | 3.06 |
| Spain | 3.02 |
| United States | 2.99 |
| United Kingdom | 2.92 |

3. **Cancellations:** 51.43% of customers canceled (360 out of the 700 where I know the status). Their average feedback is 3.00, and for active customers it's 3.08.

4. **Spending:** canceled customers don't spend less. The median purchase is 124.98 for canceled and 122.56 for active customers, so they spend about the same.

5. **Sign-ups per year:** roughly 200 a year.

| Year | Sign-ups |
|---|---|
| 2020 | 11 (December only) |
| 2021 | 201 |
| 2022 | 201 |
| 2023 | 194 |
| 2024 | 176 |
| 2025 | 193 |

6. **Age:** the biggest group is 26-35 (107 customers), then 36-45 (100).

| Age group | Customers |
|---|---|
| Under 18 | 32 |
| 18-25 | 46 |
| 26-35 | 107 |
| 36-45 | 100 |
| 46-55 | 77 |
| 56-65 | 55 |
| 65+ | 87 |

## Things to keep in mind

- 496 customers have no age, so the age results only cover 504 customers.
- 300 customers have no cancel status, so the cancel rate is out of 700, not 1,000.
- 24 customers have no signup date, so they're missing from the yearly chart. 2020 is only December, and December 2025 is only the first two days.
- 11 purchase amounts are way bigger than the rest (10 between 5,972 and 32,480, plus one of -3,357). Most purchases are between 60 and 180. Because of those, I used the median instead of the average for purchases. They also change question 1: if you add up the purchase amounts, promo A comes first, but only because 6 of those big amounts are in group A. Without them, C is first again, same as the purchase count.
- 89 purchase amounts are negative. They might be refunds, so I kept them.
- Incomes are in USD, EUR and AUD and I didn't convert them. Income isn't used in any of the 6 questions.
- I read dates with slashes (22/02/2023) as day/month/year and dates with dashes (12-15-22) as month-day-year. I picked this by looking at the values in the file, so it's an assumption.
- In subscription I read 1 as Yes and 0 as No. I kept Jr and Sr as part of the name, and I only fixed the format of the phone numbers, I didn't check if they're real.
- The differences in feedback between countries, and between canceled and active customers, are small. This shows patterns in the data, not reasons.

## My notes

The date columns took me the longest, because the same format could mean two different things depending on the separator. The most useful decision was to leave the missing values empty and say so, instead of filling them in.

If I did this again, I would check the large purchase amounts with whoever owns the data before deciding what to do with them.

## Tools

Python (pandas, numpy), Jupyter in VS Code, Power BI (DAX), Git and GitHub.