# Subscription Customer Analysis
![Dashboard](Screenshots/dashboard.png)
Python (cleaning) + Power BI (dashboard) project on 1,000 subscription customers from a deliberately messy dataset.

## Data cleaning (Python)
- Removed 20 duplicate rows (1,020 → 1,000)
- Standardised 8 date formats in signup_date and last_login
- Fixed income and purchase_amount (currency symbols, commas, "57k", bracket negatives)
- Merged 17 country spellings into 7 countries
- Standardised Yes/No fields (subscription, canceled), preferred_contact, email and phone
- Split the extra_json column into ref_id and promo_group
- Missing values were left empty, not guessed

## Key findings
1. **Promo group:** Group C has the most purchases (267 vs 237 for A and B). Its biggest age group is 26-35.
2. **Feedback by country:** Brazil is highest (3.26) and the UK lowest (2.92). The gap is small, and the overall average is 3.07.
3. **Cancellations:** 51.43% of customers canceled (360 of 700 with a known status). Their average feedback is 3.00, against 3.08 for active customers.
4. **Spending:** Canceled customers do not spend less. Median purchase is 124.98 for canceled and 122.56 for active.
5. **Sign-ups:** About 200 a year (2021: 201, 2022: 201, 2023: 194, 2024: 176, 2025: 193). 2020 has only December.
6. **Age:** 26-35 is the largest group (107 customers), followed by 36-45 (100).

## Limitations
- 496 customers have no age, so age results cover 504 customers.
- 300 customers have no cancel status, so the cancel rate uses 700.
- 11 purchase amounts are far above normal (up to $32,480), so the median is used. By total purchase value Promo A looks first, but only because of 6 of those amounts. Without them, C leads.
- 88 purchase amounts are negative (possibly refunds) and were kept.
- 25 incomes are in AUD, the rest in USD/EUR, and no currency conversion was done.

## Tools
Python (pandas), Power BI (DAX), VS Code