# US Credit Card Interest Rates & Top-15 Issuer Summary, 1972–2026

**What US credit cards have charged, how much Americans owe on them, how much goes unpaid, and which banks hold the cards, from 1972 to 2026.**

The package has 101 series in one file. 19 are nationwide: the Federal Reserve's average card interest rate (APR) since 1972, the rate on accounts that actually pay interest, revolving credit balances, bank card loans, card delinquency and charge-off rates, the Census count of US households, and three figures MarketSince computes from them (card rate minus the fed funds rate, the real card rate after inflation, and an estimate of card interest per household). 80 follow single banks: card loans, card yield, net charge-off rate and delinquency rate for the 15 biggest card banks today and 5 former leaders that have since merged into them. These come from each bank's own regulatory filings (call reports). The last two series are industry-wide figures from the same filings: the yield on all bank card loans and the share of card loans held by the 15 biggest card banks.

| | Latest | Highest | Lowest |
|---|---|---|---|
| Card rate, all accounts (Fed) | 21.19% (Aug 2026) | 21.76% (Aug 2024) | 11.82% (Aug 2014) |
| Card rate, accounts charged interest | 22.36% (Aug 2026) | | |
| Revolving credit, all holders (seasonally adjusted) | $1.361 trillion (Oct 2026) | | |
| Card delinquency rate, all commercial banks | 2.83% (2026 Q3) | 6.77% (2009 Q2) | 1.53% (2021 Q3) |
| Card charge-off rate, all commercial banks | 3.64% (2026 Q3) | 10.54% (2009 Q4) | 1.63% (2021 Q4) |
| Card yield, all banks (computed from call reports) | 15.57% (2026 Q3) | 18.79% (1984 Q1) | 8.19% (2006 Q4) |
| Share of bank card loans held by the 15 biggest card banks | 96.4% (2026 Q3) | | 33.0% (1976 Q2) |
| Estimated card interest per household (computed) | $2,085 a year (Aug 2026) | $2,206 (Aug 2024) | |

**Live versions and charts: https://marketsince.com/credit-card-rates/ and https://marketsince.com/credit-card-issuers/**. Those pages update as agencies publish new data. This file is a fixed snapshot (version 2026.1): card rates through August 2026, revolving credit through October 2026, bank and call-report series through the third quarter of 2026.

## Files

| File | What it is |
|---|---|
| `credit_card_rates_and_issuers_1972_2026.csv` | The data: one row per series per date, 14,090 rows, 6 columns (UTF-8, comma-separated, header row) |
| `series_info.csv` | One row per series (101 rows): name, unit, frequency, years covered, source, license, notes and links to the live pages |
| `README.md` | This file: method, sources, limits, data dictionary |
| `CITATION.cff` | Citation metadata |

## Layout

**Why one long file.** The series come at different frequencies (monthly balances, one card-rate reading per quarter, quarterly bank data, yearly household counts) and start in different years (1972 to 2019). A wide table with one column per series would be mostly blanks and would force one date grid on all of them. The long ("tidy") layout keeps each value with its own date and needs no blanks; filter on `series_id` and pivot if you want columns. `series_info.csv` holds everything that describes a series once, instead of repeating it on every row.

## What is in it

### Nationwide series (19) and industry-wide call-report figures (2)

| Series | What it is | Unit | Years |
|---|---|---|---|
| `rate_credit_card_m` | Average credit card interest rate (APR), all accounts, commercial banks (Fed G.19) | percent | 1972–2026 |
| `rate_credit_card_assessed_m` | Same, only accounts charged interest that month (people who pay in full are left out) | percent | 1994–2026 |
| `rate_credit_card_minus_fedfunds_m` | Card rate minus the average fed funds rate in the same quarter (computed) | percentage points | 1972–2026 |
| `rate_credit_card_real_m` | Card rate minus inflation over the previous 12 months, CPI-U (computed) | percent | 1972–2026 |
| `credit_card_interest_per_household_m` | Revolving credit × card rate ÷ US households: an estimate of yearly card interest per household (computed) | US dollars per household per year | 1972–2026 |
| `consumer_credit_revolving_m` | Revolving consumer credit outstanding, all holders, seasonally adjusted (Fed G.19). Mostly card balances | millions of US dollars | 1972–2026 |
| `consumer_credit_revolving_nsa_m` | Same, not seasonally adjusted | millions of US dollars | 1972–2026 |
| `consumer_credit_revolving_depository_m` | Revolving credit held by banks and savings institutions, not seasonally adjusted | millions of US dollars | 1972–2026 |
| `consumer_credit_revolving_securitized_m` | Revolving credit held in securitized pools, not seasonally adjusted | millions of US dollars | 1989–2026 |
| `bank_card_loans_q` | Credit card loans on the books of all commercial banks, end of quarter (Fed) | millions of US dollars | 1985–2026 |
| `bank_delinq_cards_q` | Card delinquency rate, all commercial banks, seasonally adjusted (Fed) | percent | 1991–2026 |
| `bank_delinq_cards_nsa_q` | Same, not seasonally adjusted | percent | 1991–2026 |
| `bank_delinq_cards_top100_q` | Card delinquency rate, 100 largest banks | percent | 1991–2026 |
| `bank_delinq_cards_other_q` | Card delinquency rate, banks outside the 100 largest | percent | 1991–2026 |
| `bank_chargeoff_cards_q` | Card net charge-off rate, all commercial banks, seasonally adjusted (Fed) | percent | 1985–2026 |
| `bank_chargeoff_cards_nsa_q` | Same, not seasonally adjusted | percent | 1985–2026 |
| `bank_chargeoff_cards_top100_q` | Card net charge-off rate, 100 largest banks | percent | 1985–2026 |
| `bank_chargeoff_cards_other_q` | Card net charge-off rate, banks outside the 100 largest | percent | 1985–2026 |
| `households_total_a` | Number of US households, Census (counted each March). Used for the per-household estimate | thousands of households | 1972–2026 |
| `card_yield_all_banks_q` | Card interest and fee income as a percent of average card loans, every bank that files a call report taken together (computed) | percent | 1984–2026 |
| `card_loans_top15_share_q` | Card loans of the 15 banks with the most card loans that quarter ÷ card loans of all banks (computed) | percent | 1976–2026 |

### Card banks (20 banks × 4 measures = 80 series)

Each bank has four series: `card_bank_<bank>_loans_q` (card loans at quarter end, as filed, millions of US dollars), `_yield_q` (card interest and fees as a percent of average card loans, annualized, computed), `_nco_q` (charge-offs minus recoveries as a percent of average card loans, annualized, computed) and `_delinq_q` (card loans 30 or more days late or not accruing interest, as a percent of card loans, computed).

| Bank charter | Series prefix | Group | Loans | Yield | Charge-offs | Delinquency |
|---|---|---|---|---|---|---|
| Capital One, N.A. | `card_bank_capital_one_na_` | top 15 | 1976–2026 | 1987–2026 | 1987–2026 | 2010–2026 |
| JPMorgan Chase Bank, N.A. | `card_bank_jpmorgan_chase_bank_` | top 15 | 1976–2026 | 1984–2026 | 1984–2026 | 2001–2026 |
| Citibank, N.A. | `card_bank_citibank_na_` | top 15 | 1976–2026 | 1984–2026 | 1984–2026 | 2001–2026 |
| American Express National Bank | `card_bank_amex_national_bank_` | top 15 | 1989–2026 | 1994–2026 | 1989–2026 | 2001–2026 |
| Bank of America, N.A. | `card_bank_bank_of_america_na_` | top 15 | 1976–2026 | 1984–2026 | 1984–2026 | 2005–2026 |
| Synchrony Bank | `card_bank_synchrony_bank_` | top 15 | 1989–2026 | 1989–2026 | 1989–2026 | 2001–2026 |
| Wells Fargo Bank, N.A. | `card_bank_wells_fargo_bank_` | top 15 | 1976–2026 | 1984–2026 | 1984–2026 | 2004–2026 |
| U.S. Bank, N.A. | `card_bank_us_bank_` | top 15 | 1976–2026 | 1986–2026 | 1986–2026 | 2001–2026 |
| Barclays Bank Delaware | `card_bank_barclays_bank_delaware_` | top 15 | 2001–2026 | 2001–2026 | 2001–2026 | 2001–2026 |
| Goldman Sachs Bank USA | `card_bank_goldman_sachs_bank_` | top 15 | 2019–2026 | 2019–2026 | 2019–2026 | 2019–2026 |
| USAA Federal Savings Bank | `card_bank_usaa_fsb_` | top 15 | 2012–2026 | 2012–2026 | 2012–2026 | 2012–2026 |
| Comenity Capital Bank | `card_bank_comenity_capital_bank_` | top 15 | 2005–2026 | 2005–2026 | 2005–2026 | 2005–2026 |
| TD Bank USA, N.A. | `card_bank_td_bank_usa_` | top 15 | 1995–2026 | 2013–2026 | 2013–2026 | 2013–2026 |
| First National Bank of Omaha | `card_bank_first_national_bank_of_omaha_` | top 15 | 1976–2026 | 1984–2026 | 1984–2026 | 2001–2026 |
| Merrick Bank | `card_bank_merrick_bank_` | top 15 | 1998–2026 | 2000–2026 | 2000–2026 | 2001–2026 |
| Discover Bank (into Capital One, N.A., 2025) | `card_bank_discover_bank_` | former leader | 1985–2025 | 1987–2025 | 1987–2025 | 2001–2025 |
| Capital One Bank (USA), N.A. (merged 2022) | `card_bank_capital_one_bank_usa_` | former leader | 1994–2022 | 1995–2022 | 1995–2022 | 2001–2022 |
| Chase Bank USA, N.A. (into JPMorgan Chase Bank, 2019) | `card_bank_chase_bank_usa_` | former leader | 1982–2019 | 1984–2019 | 1984–2019 | 2001–2019 |
| Citibank (South Dakota), N.A. (into Citibank, N.A., 2011) | `card_bank_citibank_south_dakota_` | former leader | 1981–2011 | 1984–2011 | 1984–2011 | 2001–2011 |
| FIA Card Services / MBNA (into Bank of America, N.A., 2014) | `card_bank_fia_card_services_` | former leader | 1991–2014 | 1991–2014 | 1991–2014 | 2001–2014 |

"Top 15" means the 15 banks with the most card loans at September 30, 2026. Years are the first and last year with a value; a bank can have gap quarters inside that span (see Known limits).

## Method

- **Fed series are as published.** Card rates, revolving credit, bank card loans, delinquency and charge-off rates are the Federal Reserve's own figures (G.19 Consumer Credit; Charge-Off and Delinquency Rates on Loans and Leases at Commercial Banks), read from the Fed's data files or FRED. Household counts are Census Table HH-1. Nothing in them is changed.
- **The card rate is one value per quarter.** The Fed surveys banks in the middle month of each quarter (February, May, August, November), so the card-rate series and the three computed from it have four values a year, dated to that month.
- **Card rate minus fed funds** = the card rate minus the average of the three monthly effective fed funds rates in the same calendar quarter.
- **Real card rate** = the card rate minus the change in CPI-U (all items, not seasonally adjusted) over the previous 12 months, both for the card rate's month. A simple difference, using past (not expected) inflation.
- **Card interest per household (estimate)** = revolving credit outstanding (seasonally adjusted) × the card rate ÷ the number of US households. It is what all households would pay in a year if every revolving dollar were charged the average card rate. It overstates interest actually paid (see Known limits).
- **Bank series come from each bank's call report**, the quarterly filing every US bank makes to its regulators: FFIEC bulk files from 2001 and the Federal Reserve Bank of Chicago's call report files for 1976–2000. Card loans are as filed (converted from thousands to millions of dollars). Yield = 4 × the quarter's card interest and fee income ÷ average card loans. Net charge-off rate = 4 × (the quarter's card charge-offs − recoveries) ÷ average card loans. Banks file income and charge-offs year to date, so each quarter is the year-to-date figure minus the one before. Average card loans = the bank's reported quarterly average where it has one, otherwise the mean of the two quarter-end balances. Delinquency = card loans 30–89 days late + 90 or more days late + not accruing ÷ quarter-end card loans.
- **Rates are left blank** in quarters where a bank absorbed another card bank or its card book moved by more than half (the year-to-date figures do not give that quarter's own flow), and where its average card book was under $50 million.
- **Industry figures.** All-bank card yield = the sum of every bank's quarterly card income ÷ the sum of their average card loans (banks in a merger quarter or with too little data that quarter are left out of both). Top-15 share = card loans of the 15 banks with the most card loans that quarter ÷ card loans of every bank that filed.
- **Rounding.** Values are written exactly as the site stores them: Fed figures to two decimals, bank loans to the thousand dollars, computed rates to full precision.

### Where a series changes or breaks

| When | Change |
|---|---|
| Nov 1994 | **Card rate break.** Before November 1994 the Fed asked each bank for its "most common rate" on card plans (FR 2835). From November 1994 it is the average APR over all accounts (FR 2835a). The Fed marks a break in the series; no quarter was published both ways. The drop from 16.32% (Aug 1994) to 15.69% (Nov 1994) is partly this change. The three computed series built on the card rate carry the same break. |
| 1984, 1991, 2001 | Call reports add card income and charge-offs (1984), past-due loans (1991) and the 30–89-days-late item (2001). That is why bank yield and charge-off series start no earlier than 1984 and bank delinquency series no earlier than 2001. |
| Mar 2001 | **Call-report definition change.** Through 2000 the item is "credit cards and related plans" (it includes check-credit and other revolving lines); from 2001 it is credit cards only. Industry card loans drop from $251.1 billion (2000 Q4) to $217.7 billion (2001 Q1) partly for this reason. |
| 2001 Q1–2006 Q3 | The Fed's nationwide card totals leave out Citibank (South Dakota) and Fleet Bank (RI), which file call reports. Industry card loans added up from call reports run 7–22% higher than the Fed's total in these quarters. The Fed series here are as the Fed publishes them. |
| 2010 | An accounting change (FAS 166/167) moved most securitized card balances back onto bank balance sheets. Bank card loans jump and the securitized-pool series falls from about $442 billion (Dec 2009) to about $35 billion (Mar 2010). |
| Mergers | Each bank series follows one bank charter, not the parent company. Charter mergers cause jumps: Chase Bank USA into JPMorgan Chase Bank (2019), Capital One Bank (USA) into Capital One, N.A. (2022), Discover Bank into Capital One, N.A. (2025), and others. |

## Sources

| Part | Years | Source |
|---|---|---|
| Card rate, all accounts | Nov 1994– | [Federal Reserve G.19 Consumer Credit](https://www.federalreserve.gov/releases/g19/current/default.htm), via [FRED TERMCBCCALLNS](https://fred.stlouisfed.org/series/TERMCBCCALLNS) |
| Card rate, all accounts | 1972–Aug 1994 | [Federal Reserve G.19 historical terms of credit file](https://www.federalreserve.gov/releases/g19/hist/cc_hist_tc.txt) |
| Card rate, accounts charged interest; revolving credit by holder (not seasonally adjusted) | 1972– | [Federal Reserve G.19 Consumer Credit](https://www.federalreserve.gov/releases/g19/current/default.htm) (Fed data download) |
| Revolving credit, seasonally adjusted | 1972– | Federal Reserve G.19, via [FRED REVOLSL](https://fred.stlouisfed.org/series/REVOLSL) |
| Card delinquency (seasonally adjusted, all banks) | 1991– | Federal Reserve charge-off and delinquency release, via [FRED DRCCLACBS](https://fred.stlouisfed.org/series/DRCCLACBS) |
| Other card delinquency and charge-off rates; bank card loans | 1985– | [Federal Reserve, Charge-Off and Delinquency Rates on Loans and Leases at Commercial Banks](https://www.federalreserve.gov/releases/chargeoff/) |
| Fed funds rate (input) | 1972– | [Federal Reserve H.15](https://www.federalreserve.gov/releases/h15/) ([FRED FEDFUNDS](https://fred.stlouisfed.org/series/FEDFUNDS)) |
| CPI-U (input) | 1971– | [BLS Consumer Price Index](https://www.bls.gov/cpi/) ([FRED CPIAUCNS](https://fred.stlouisfed.org/series/CPIAUCNS)) |
| US households | 1972– | [Census Table HH-1, Households by Type](https://www.census.gov/data/tables/time-series/demo/families/households.html) |
| Bank call reports | 2001– | [FFIEC Central Data Repository, bulk call report data](https://cdr.ffiec.gov/public/PWS/DownloadBulkData.aspx) |
| Bank call reports | 1976–2000 | [Federal Reserve Bank of Chicago, Commercial Bank Data, 1976–2000](https://www.chicagofed.org/banking/financial-institution-reports/commercial-bank-data-complete-1976-2000) |
| Call report item definitions | all | [Federal Reserve MDRM data dictionary](https://www.federalreserve.gov/apps/mdrm/) |

Every source is a US government agency. `series_info.csv` gives each series' own source, source code and link. MarketSince computed the bank yields, charge-off and delinquency rates, the industry yield, the top-15 share and the three derived nationwide series; everything else is the agency's figure.

## Known limits

- **Card rate break in November 1994** (see the table above). Before and after are different survey measures; compare across 1994 with care.
- **The card rate is the average stated APR, not what people pay.** The all-accounts rate includes people who pay in full and owe no interest. The rate on accounts charged interest starts only in November 1994.
- **Interest per household is an estimate and runs high.** Revolving credit includes balances paid off within the grace period (no interest) and some non-card lines, and the average APR is not the interest actually collected. Household counts are taken each March; the latest count is used for months after it.
- **Bank series follow charters, not companies.** A bank's card book can sit in more than one charter, and moves between charters show up as jumps. Charter names change over time (for example Capital One, N.A. filed as Hibernia National Bank before 2010; Discover Bank filed as Greenwood Trust). `series_info.csv` lists the names each charter filed under.
- **On-book loans only.** Before 2010 the big issuers kept much of their card balances in securitization trusts, outside these call-report loan figures.
- **Gaps are blanks, not zeros.** Rates are left out in merger quarters and when a bank's card book was under $50 million, so some bank series skip quarters. Quarters in which a bank filed no card loans are not in its loan series (so a few banks start later than 1976). A value of 0 in a rate series is a filed zero: for example, Goldman Sachs Bank USA filed zero card charge-offs in all three 2026 quarters (about $1.35 billion in 2025), most likely because its card book was moved to "held for sale". These are shown as filed and were not checked further.
- **Before 2001 the call-report card item includes related revolving plans**, and 1976–2000 bank names are short names.
- **Not included:** the full call-report panel of every US bank (only the 15 largest card banks today and 5 former leaders are here), late fees, swipe (interchange) fees, rewards costs, credit unions and finance companies' card lending, and card rates by issuer or by card.
- **Span.** The package starts in 1972, the first year of the card rate. Revolving credit (from 1968) and household counts (from 1940) go back further on the live site; those earlier values are not in this file.
- **Revisions.** Agencies and banks revise their data. The live pages use the latest figures; this file is a snapshot taken Dec 19, 2026.

## Update cadence

The live pages are rebuilt when the Fed, FFIEC and Census publish new data (card rates and bank data quarterly, revolving credit monthly). This archived file gets a new version once a year. Version 2027.1 will add the 2026 fourth quarter and 2027 data published by then.

## Data dictionary

### credit_card_rates_and_issuers_1972_2026.csv

| Column | Type | Unit | Meaning |
|---|---|---|---|
| `series_id` | text | | Series code; one row per series in `series_info.csv` |
| `name` | text | | Short name of the series, as on the live site |
| `date` | date | YYYY-MM-DD | Monthly series: first day of the month (amounts are end of month). Quarterly series: first day of the quarter (amounts are end of quarter, rates cover the quarter). Card-rate series: first day of the survey month. Households: January 1 of the survey year |
| `period` | text | | The same date as a label: `2026-08` for monthly and card-rate series, `2026 Q3` for quarterly series, `2026` for yearly |
| `value` | decimal | see `unit` | The value as the live site stores it |
| `unit` | text | | percent, percentage points, millions of US dollars, thousands of households, or US dollars per household per year |

### series_info.csv

| Column | Type | Unit | Meaning |
|---|---|---|---|
| `series_id` | text | | Series code |
| `name` | text | | Short name, as on the live site |
| `subtitle` | text | | One-line description, as on the live site |
| `section` | text | | card rates, balances, late payments and losses, households, issuers (industry), or issuers (banks) |
| `bank` | text | | Bank charter, for bank series (blank otherwise) |
| `bank_group` | text | | "top 15 at 2026 Q3" or "former leader, merged", for bank series |
| `measure` | text | | For bank series: card loans, yield, net charge-off rate or delinquency rate, with its definition |
| `unit` | text | | Unit of `value` |
| `frequency` | text | | How often the series has a value and how its dates are set |
| `seasonally_adjusted` | true/false | | True if the source seasonally adjusts the series |
| `first_date` | date | YYYY-MM-DD | First date in this file |
| `last_date` | date | YYYY-MM-DD | Last date in this file |
| `rows` | integer | rows | Number of values in this file |
| `computed_by_marketsince` | true/false | | True if MarketSince computed the series from agency data; false if it is the agency's own figure |
| `source` | text | | Agency and release (or "Computed by MarketSince from ...") |
| `source_code` | text | | The agency's series code or call-report item code ("computed" or "derived" for computed series) |
| `source_url` | text | | Where the source data comes from |
| `source_license` | text | | License of the source data |
| `credit` | text | | Suggested source credit line |
| `notes` | text | | Definition, coverage, breaks and checks for the series |
| `series_page` | text | | The series' page on marketsince.com |
| `hub_page` | text | | The overview page the series belongs to |

## License

This CC BY 4.0 license covers this credit card package only. All other MarketSince data, including company and stock data, stays under the site's terms at https://marketsince.com/terms/.

**Creative Commons Attribution 4.0 International (CC BY 4.0)**, https://creativecommons.org/licenses/by/4.0/. You may share and adapt the data for any purpose if you credit MarketSince and link to https://marketsince.com/credit-card-rates/ or https://marketsince.com/credit-card-issuers/. The underlying US government figures are public domain.

## How to cite

> MarketSince. (2026). *US Credit Card Interest Rates & Top-15 Issuer Summary, 1972–2026* (Version 2026.1) [Data set]. San Pratobornum LLC. https://doi.org/10.5281/zenodo.25454755

Permanent DOI (all versions): https://doi.org/10.5281/zenodo.25454755 (this version, 2026.1: https://doi.org/10.5281/zenodo.25454756). `CITATION.cff` has the same information in machine-readable form. Please also cite the original agency sources you rely on (the Board of Governors of the Federal Reserve System, the FFIEC, and the US Census Bureau).

Not financial, tax, or legal advice. Questions: help@marketsince.com.
