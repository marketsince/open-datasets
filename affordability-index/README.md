# MarketSince Affordability Index, 1950–2025

**What share of one factory worker's pay a family's basic costs took, every year from 1950 to 2025.**

The index adds seven yearly costs for a married couple with two children living on one wage: housing (the cost to buy a new home that year), groceries, home energy, healthcare, transportation, clothing, and federal taxes after credits. It then divides the total by one factory worker's yearly pay. A reading of 91.6 (2025) means those costs took 91.6% of that pay. Above 100, they took more than the whole wage. Higher is worse.

| | Year | Index (% of pay) |
|---|---|---|
| Lowest | 1950 | 64.1 |
| Highest | 1981 | 122.0 |
| Latest full year | 2025 | 91.6 |

The index was above 100% in 1979–1992, 1994, and 2023.

**Live version and charts: https://marketsince.com/affordability-index/**. That page updates as agencies publish new data and also shows the current year so far. This file is a fixed yearly snapshot (version 2025.1, data through December 2025).

## Files

| File | What it is |
|---|---|
| `affordability_index_1950_2025.csv` | The data: one row per year, 76 rows, 35 columns (UTF-8, comma-separated, header row) |
| `README.md` | This file: method, sources, limits, data dictionary |
| `CITATION.cff` | Citation metadata |

## Method

- **Pay.** Average hourly earnings of production workers in manufacturing (BLS) times 2,000 hours. That is one wage, not family income.
- **Housing.** A year of principal and interest on the median new house: 20% down and a 30-year fixed loan at that year's average rate. This is what buying a home cost that year. Most families rented or had bought earlier and paid less. The column `housing_actually_paid_*` shows what one-wage families actually spent on shelter. It is **not** in the index.
- **Food.** The same weekly grocery basket every year, times 52, at BLS average retail prices. The basket is milk, bread, eggs, ground beef, potatoes, flour, sugar, butter, bacon, and coffee.
- **Home energy.** Electricity and home heating per household. Gasoline for the car is counted in transportation, so it is counted only once.
- **Healthcare, transportation, and clothing.** What married couples with children earning close to one factory wage (0.75–1.25 times) spend, from the BLS family spending surveys (Consumer Expenditure Survey and earlier printed surveys). Healthcare is for families not on Medicaid. Between survey years, each figure is carried from one survey to the next so that every survey year is matched exactly.
- **Taxes.** Each year's federal law for a married couple with two children and one earner, filing jointly with the standard deduction. The figure is income tax after the child and earned-income credits, plus the worker's Social Security and Medicare tax. A negative number means the credits were larger than the tax. State and local taxes and one-time rebate checks are left out.
- **Index** = sum of the seven costs ÷ yearly pay × 100. Each cost is also given in hours of that pay (dollars ÷ hourly pay).

### Where a series changes source

| Year | Change |
|---|---|
| 1961 | Pay: BLS figures as printed at the time (Bulletin 1312) through 1960, the current BLS series after |
| 1963 | Home prices: from FHA-insured new homes to the Census median for all new homes. Most of that year's jump in housing hours comes from this change. |
| 1972 | Mortgage rates: from FHFA's contract-rate survey to Freddie Mac's 30-year fixed rate |
| 1973 | Groceries: round steak and delivered milk give way to hamburger and store milk |
| 1988 | Family surveys: from occasional surveys to the yearly BLS survey |
| 1996 | Milk is priced by the gallon instead of the half gallon (about 3% off the basket) |

## Sources

| Part | Years | Source |
|---|---|---|
| Pay | 1950–1960 | [BLS Bulletin 1312, Employment and Earnings Statistics, 1909–60](https://fraser.stlouisfed.org/files/docs/publications/bls/bls_1312_1961.pdf) |
| Pay | 1961– | [BLS CES, series CEU3000000008](https://data.bls.gov/timeseries/CEU3000000008) |
| Home price | 1950–1962 | [FHA Annual Reports](https://fraser.stlouisfed.org/title/annual-report-federal-housing-administration-6278) |
| Home price | 1963– | [Census/HUD New Residential Sales](https://www.census.gov/construction/nrs/index.html) |
| Mortgage rate | 1950–1962 / 1963–1971 / 1972– | FHA maximum rate / [FHFA Monthly Interest Rate Survey](https://www.fhfa.gov/data/mirs/history) / [Freddie Mac PMMS](https://www.freddiemac.com/pmms) |
| Groceries | 1950–1972 | [BLS Handbook of Labor Statistics 1973, Table 129](https://fraser.stlouisfed.org/title/handbook-labor-statistics-4025/handbook-labor-statistics-1973-499008) |
| Groceries | 1973–1977 | [Statistical Abstract of the United States 1979, Table 800](https://www2.census.gov/library/publications/1979/compendia/statab/100ed/1979-08.pdf) |
| Groceries | 1978–1979 (estimate) | [BLS CPI, food at home](https://data.bls.gov/timeseries/CUUR0000SAF11) |
| Groceries | 1980– | [BLS average retail prices](https://www.bls.gov/cpi/factsheets/average-prices.htm) |
| Home energy | 1970– | [EIA State Energy Data System](https://www.eia.gov/state/seds/) |
| Home energy | 1950–1969 (estimate) | [EIA Monthly Energy Review](https://www.eia.gov/totalenergy/data/monthly/) fuel use; [Historical Statistics of the US, series E 203–213](https://www.census.gov/library/publications/1975/compendia/hist_stats_colonial-1970.html) price indexes |
| Households | 1950– | [Census Table HH-1](https://www.census.gov/data/tables/time-series/demo/families/households.html) |
| Family surveys | 1950, 1960–61 | [Historical Statistics of the US, series G 507–509, G 595, G 615–617](https://www.census.gov/library/publications/1975/compendia/hist_stats_colonial-1970.html) |
| Family surveys | 1972–73, 1980–84 | BLS Bulletins [1992](https://fraser.stlouisfed.org/files/docs/publications/bls/bls_1992_1978.pdf), [2225](https://fraser.stlouisfed.org/files/docs/publications/bls/bls_2225_1985.pdf), [2246](https://fraser.stlouisfed.org/files/docs/publications/bls/bls_2246_1986.pdf), [2267](https://fraser.stlouisfed.org/files/docs/publications/bls/bls_2267_1986.pdf) |
| Family surveys | 1988– | [BLS Consumer Expenditure Survey tables](https://www.bls.gov/cex/tables.htm) and [public-use microdata](https://www.bls.gov/cex/pumd_data.htm) |
| Between surveys | | BLS CPI ([medical care](https://data.bls.gov/timeseries/CUUR0000SAM), [apparel](https://data.bls.gov/timeseries/CUUR0000SAA), [shelter](https://data.bls.gov/timeseries/CUUR0000SAH1)); [BEA personal consumption spending](https://apps.bea.gov/iTable/?reqid=19&step=2&isuri=1&categories=survey) |
| Tax law | 1950–2025 | [Tax Foundation brackets](https://taxfoundation.org/data/all/federal/historical-income-tax-rates-brackets/); [IRS SOI exemptions and rates](https://www.irs.gov/pub/irs-soi/02inpetr.pdf); [IRS prior-year Form 1040](https://www.irs.gov/prior-year-forms-and-instructions); CRS [RL34498](https://www.congress.gov/crs-product/RL34498), [R44825](https://www.congress.gov/crs-product/R44825), [RL32896](https://www.congress.gov/crs-product/RL32896); [IRS Publication 596](https://www.irs.gov/forms-pubs/about-publication-596) |

Every source is a US government agency except Freddie Mac (mortgage rates from 1972) and the Tax Foundation (brackets, checked against the IRS). MarketSince typed the printed tables in from page images and checked each against its own printed totals.

## Known limits

- **One wage, not family income.** The index measures costs against one factory worker's pay. It does not use what families actually earned, which rose as more households gained a second earner.
- **Housing is the cost to buy that year, not what families paid.** It moves with home prices and mortgage rates, which is why the index peaks in 1981 (mortgage rates near 16.6%). See `housing_actually_paid_*` for what families actually spent.
- **1950–1962 home prices** are for FHA-insured homes, which lean toward modest homes. The switch to the Census median in 1963 causes a step up.
- **Healthcare, transportation, and clothing are estimates in 1950–1971.** The printed surveys of those years are not broken out by family type and are 10–12 years apart. In tests that carried each figure from one survey to the next, the estimates missed by about 6–30% for healthcare, 0–27% for transportation, and 11% on average for clothing.
- **The grocery basket is fixed at 10 staples.** It tracks staple prices, not a full diet, and leaves out eating out.
- **Left out:** childcare, eating out, state and local taxes, and one-time rebate checks.
- **Estimates are marked.** 45 of the 76 years have at least one estimated part. Columns `any_estimate`, `estimated_parts`, and `page_note` name them. In 2025 home energy is an estimate (the EIA yearly figures come out about two years later), and grocery prices average the 10–11 months BLS published.
- **Rounding.** Dollar figures are whole dollars and hours are whole hours, so the parts can differ from the index by up to about 0.1 point.
- **Revisions.** Agencies revise their data. The live page uses the latest figures, and this file is a snapshot taken Dec 18, 2026.

## Update cadence

The live page is rebuilt when source agencies publish new data. It also carries a "year so far" figure (2026, January to October, as of this snapshot), which is not in this file. This archived file gets a new version once a year, after the year's full figures are out (about late February). Version 2026.1 will add 2026.

## Data dictionary

All money is in US dollars of that year (not adjusted for inflation). Hours are hours of one factory worker's pay (dollars ÷ `hourly_pay_usd`).

| Column | Type | Unit | Meaning |
|---|---|---|---|
| `year` | integer | year | Calendar year, 1950–2025 |
| `index_pct_of_pay` | decimal | % of yearly pay | **The index:** the seven costs as a percent of one factory worker's yearly pay |
| `total_hours` | integer | hours | Sum of the seven `*_hours` columns (2,000 hours = 100% of pay) |
| `housing_hours` | integer | hours | Housing: a year of principal and interest on the median new home |
| `food_hours` | integer | hours | 52 weeks of the fixed grocery basket |
| `home_energy_hours` | integer | hours | Home electricity and heating per household |
| `healthcare_hours` | integer | hours | Healthcare of one-wage married couples with children, not on Medicaid |
| `transportation_hours` | integer | hours | Transportation of those families (vehicles, gas, fares) |
| `clothing_hours` | integer | hours | Clothing and shoes of those families |
| `taxes_hours` | integer | hours | Federal income tax after credits, plus employee Social Security and Medicare (can be negative) |
| `hourly_pay_usd` | decimal | $/hour | Average hourly earnings, production workers in manufacturing |
| `yearly_pay_usd` | integer | $ | `hourly_pay_usd` × 2,000 |
| `total_usd` | integer | $ | Sum of the seven `*_usd` columns |
| `housing_usd` | integer | $ | Housing cost in dollars |
| `food_usd` | integer | $ | Groceries in dollars |
| `home_energy_usd` | integer | $ | Home energy in dollars |
| `healthcare_usd` | integer | $ | Healthcare in dollars |
| `transportation_usd` | integer | $ | Transportation in dollars |
| `clothing_usd` | integer | $ | Clothing in dollars |
| `taxes_usd` | integer | $ | Federal taxes in dollars (can be negative) |
| `housing_actually_paid_hours` | integer | hours | What one-wage families with children actually paid for shelter (rent, or for owners mortgage interest, property tax, and upkeep). **Not in the index.** |
| `housing_actually_paid_usd` | integer | $ | Same, in dollars. **Not in the index.** |
| `new_home_price_usd` | integer | $ | Median new-home price used for housing |
| `mortgage_rate_pct` | decimal | % per year | Mortgage rate used for housing |
| `grocery_basket_per_week_usd` | decimal | $ | Cost of the weekly grocery basket |
| `any_estimate` | true/false | | True if any of the index's parts is an estimate that year |
| `estimated_parts` | text | | Parts that are estimates, separated by semicolons |
| `source_changes` | text | | Source or method changes that year (blank if none) |
| `page_note` | text | | The note shown for that year on the live page |
| `pay_source` | text | | Source of `hourly_pay_usd` |
| `home_price_source` | text | | Source of `new_home_price_usd` |
| `mortgage_rate_source` | text | | Source of `mortgage_rate_pct` |
| `grocery_source` | text | | Source of grocery prices |
| `home_energy_source` | text | | Source of home energy |
| `healthcare_transport_clothing_basis` | text | | "family survey YYYY" in a survey year, or "between surveys (A and B)" when carried between two surveys |

## License

This CC BY 4.0 license covers this Affordability Index package only. All other MarketSince data, including company and stock data, stays under the site's terms at https://marketsince.com/terms/.

**Creative Commons Attribution 4.0 International (CC BY 4.0)**, https://creativecommons.org/licenses/by/4.0/. You may share and adapt the data for any purpose if you credit MarketSince and link to https://marketsince.com/affordability-index/. The underlying US government figures are public domain.

## How to cite

> MarketSince. (2026). *MarketSince Affordability Index, 1950–2025* (Version 2025.1) [Data set]. San Pratobornum LLC. https://doi.org/10.5281/zenodo.25436451

Permanent DOI (all versions): https://doi.org/10.5281/zenodo.25436451 (this version, 2025.1: https://doi.org/10.5281/zenodo.25436452). `CITATION.cff` has the same information in machine-readable form. Please also cite the original agency sources you rely on.

Not financial, tax, or legal advice. Questions: help@marketsince.com.
