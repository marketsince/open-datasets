# US Historical Everyday Prices & Purchasing Power, 1890–2026

**What everyday things cost in the United States every year from 1890 to 2026, next to what a dollar was worth.**

One row per year. Twelve everyday items, each in US dollars of that year (not adjusted for inflation): white bread, eggs, milk, butter, coffee, beef, regular gasoline, a first-class stamp, the federal minimum wage, a factory worker's hourly pay, the median new-home price, and gold. A thirteenth column, the median home value from each census (1940–2000), fills in home prices before 1963. Alongside them is the BLS Consumer Price Index (CPI-U), the yearly inflation rate, and what $1 of each year buys in November 2026.

| Item | Earliest | Latest full year (2025) |
|---|---|---|
| Eggs, a dozen | $0.21 (1890) | $4.25 |
| Milk | $0.07 a delivered quart (1890) | $4.07 a gallon |
| White bread, a pound | $0.06 (1913) | $1.87 |
| First-class stamp | $0.02 (1890) | $0.78 ($0.82 from July 2026) |
| Factory worker pay, an hour | $0.49 (1939) | $29.04 |
| Median new home | $18,000 (1963) | $417,400 |
| Gold, an ounce | $20.67, fixed by law (1890) | $3,441.50 |
| $1 of that year, in November 2026 dollars | $37.31 (1890) | $1.04 |

**Live version, with a page for every year: https://marketsince.com/prices/** (for example https://marketsince.com/prices/1950/). **What a dollar was worth in any year: https://marketsince.com/inflation/**. Those pages update as agencies publish new data. This file is a fixed snapshot (version 2026.1, data through November 2026).

## Files

| File | What it is |
|---|---|
| `us_everyday_prices_1890_2026.csv` | The data: one row per year, 137 rows (1890–2026), 24 columns (UTF-8, comma-separated, header row) |
| `us_everyday_prices_sources.csv` | Where each column comes from, year by year: 27 rows, one per source segment, with the agency, link, original unit, how the yearly figure is formed, and the source's license |
| `README.md` | This file: method, sources, limits, data dictionary |
| `CITATION.cff` | Citation metadata |

**Why two files.** Prices are in one table so each year reads across in one row. Where an item changed during the 137 years (milk went from a delivered quart to a store gallon; beef from round steak to ground beef), a text column next to the price names what was priced that year. The full source detail would add another 30 columns, so it sits in the small companion table instead. Join on `column` and `year` between `first_year` and `last_year`.

## How each year's value is formed

| Column | Years | Yearly value is… |
|---|---|---|
| Bread, eggs, milk, butter, coffee, beef | 1890–1972 | BLS's yearly US average as printed (BLS calls them "estimated US average retail prices") |
| Bread, eggs, milk, coffee, beef | 1980–2026 | The average of BLS's 12 monthly US city average prices. 11 months where BLS skipped one: all foods in 2025 (no October collection during the federal shutdown) and ground beef in 2012 (October not published). 2026: January–November. |
| Gasoline | 1974–1975 | The average of BLS's 12 monthly prices for leaded regular |
| Gasoline | 1976–2025 | EIA's yearly figure: the simple average of BLS's 12 monthly prices for unleaded regular |
| Gasoline | 2026 | The average of BLS's monthly prices, January–November |
| First-class stamp | 1890–2026 | **Point in time:** the rate in force on December 31 |
| Federal minimum wage | 1938–2026 | **Point in time:** the rate in force on December 31 |
| Factory worker pay | 1939–2026 | The average of the 12 monthly figures (2026: January–November) |
| Median new home | 1963–2025 | The Census Bureau's yearly median of new homes sold that year |
| Census median home value | 1940–2000 | **Point in time:** census day (April 1), every 10 years |
| Gold | 1890–1959 | **Point in time:** the price set by law, in force on December 31 |
| Gold | 1960–2026 | The average of the World Bank's monthly average prices (2026: January–November) |
| CPI-U | 1890–1912 | BLS's yearly estimate, put on the 1982–84 = 100 base |
| CPI-U | 1913–2025 | BLS's own published annual average |
| CPI-U | 2026 | The average of January–November |
| Dollar value | all | The November 2026 CPI-U (336.040) ÷ that year's CPI-U |

Averages computed from monthly figures are rounded to a tenth of a cent (gold: to the cent). Figures that come as yearly values are given exactly as published, converted from cents to dollars where the source printed cents.

### Where a series changes source or item

| Year | Change |
|---|---|
| 1913 | CPI: BLS's official CPI-U begins (before 1913, BLS's own estimate from earlier research). Bread and coffee prices begin. |
| 1938 | Federal minimum wage begins (October 24, 1938) |
| 1939 | Factory worker pay begins |
| 1960 | Gold: market price (World Bank) replaces the price set by law. The market was held at the $35 official price until March 1968. |
| 1973–1979 | No food prices: BLS printed yearly US averages through 1972 and began its current average-price series in 1980 |
| 1974 | Gasoline begins (leaded regular) |
| 1976 | Gasoline: unleaded regular replaces leaded |
| 1980 | Food: BLS's monthly average-price series replace the 1890–1972 table. Milk is store-bought by the half gallon (was delivered by the quart). Beef is ground chuck (was round steak). Bread is "white bread, pan"; eggs are "grade A, large". |
| 1984 | Beef: ground beef replaces ground chuck |
| 1998 | Milk is priced by the gallon |

The `source_changes` column marks these years in the data.

## Sources

| Item | Years | Source |
|---|---|---|
| Bread, eggs, milk, butter, coffee, beef | 1890–1972 | [BLS Handbook of Labor Statistics 1973 (Bulletin 1790), Table 129](https://fraser.stlouisfed.org/title/handbook-labor-statistics-4025/handbook-labor-statistics-1973-499008) |
| Bread, eggs, milk, coffee, beef, gasoline | 1974– | [BLS CPI Average Price Data](https://www.bls.gov/cpi/factsheets/average-prices.htm) (series APU0000702111, APU0000708111, APU0000709111, APU0000709112, APU0000717311, APU0000703111, APU0000703112, APU000074712, APU000074714; [flat files](https://download.bls.gov/pub/time.series/ap/)) |
| Gasoline | 1976–2025 | [EIA Monthly Energy Review, Table 9.4](https://www.eia.gov/totalenergy/data/browser/csv.php?tbl=T09.04) |
| First-class stamp | 1890– | [USPS Historian, Rates for Domestic Letters Since 1863](https://about.usps.com/who-we-are/postal-history/domestic-letter-rates-since-1863.pdf); USPS Postal Explorer price files for 2022 on |
| Federal minimum wage | 1938– | [US Department of Labor, history of federal minimum wage rates](https://www.dol.gov/agencies/whd/minimum-wage/history/chart) |
| Factory worker pay | 1939– | [BLS Current Employment Statistics, series CEU3000000008](https://data.bls.gov/timeseries/CEU3000000008) |
| Median new home | 1963– | [Census/HUD New Residential Sales](https://www.census.gov/construction/nrs/index.html) |
| Census median home value | 1940–2000 | [Census Bureau, Historical Census of Housing Tables](https://www.census.gov/data/tables/time-series/dec/coh-values.html) |
| Gold (price set by law) | 1890–1959 | US Statutes at Large: Gold Standard Act of 1900 (31 Stat. 45), [Gold Reserve Act of 1934 (48 Stat. 337)](https://www.govinfo.gov/content/pkg/STATUTE-48/pdf/STATUTE-48-Pg337.pdf), Proclamation 2072 |
| Gold (market) | 1960– | [World Bank Commodity Price Data (the Pink Sheet)](https://www.worldbank.org/en/research/commodity-markets), CC BY 4.0 |
| CPI-U | 1913– | [BLS Consumer Price Index, series CUUR0000SA0](https://data.bls.gov/timeseries/CUUR0000SA0) |
| CPI before 1913 | 1890–1912 | [BLS Handbook of Labor Statistics 1973 (Bulletin 1790), Table 121](https://fraser.stlouisfed.org/title/handbook-labor-statistics-4025/handbook-labor-statistics-1973-499008) |

Every source is a US government agency or US law except the World Bank (gold from 1960). MarketSince typed the two 1973 BLS Handbook tables (Table 129 for food 1890–1972, Table 121 for the CPI before 1913) and the gold price set by law from scans of the printed pages and checked each against the page image. `us_everyday_prices_sources.csv` names the series behind every year, and each has a page on MarketSince (column `marketsince_page`).

## Known limits

- **Items changed over time.** Milk went from a quart delivered to the home to a store gallon. Beef went from round steak, a dearer cut, to ground chuck and then ground beef. Bread and eggs have tighter specifications from 1980. Leaded and unleaded gasoline are different grades. Compare across a change with care. The columns `milk_unit`, `beef_cut`, `gasoline_grade` and `gold_basis` say what was priced each year.
- **Gaps.** No food prices for 1973–1979. Bread and coffee begin in 1913. Butter ends in 1972 (MarketSince has no later butter series yet). Coffee is missing for 2007–2009 and 2018–2019, when BLS published fewer than 11 months. Gasoline begins in 1974 (see below). There was no federal minimum wage before October 1938. Factory pay begins in 1939. There is no 2026 new-home median yet; Census publishes the yearly figure in February.
- **Gasoline before 1974 is left out.** The only yearly US figures for 1949–1973 come from Platt's, a trade publication, reprinted by EIA. Their reuse terms are unclear, so they are not in this file. The live pages at https://marketsince.com/prices/ show them, credited to Platt's.
- **Home prices are two different measures.** The new-home median (1963 on) is the sale price of newly built single-family homes. The census figure (1940–2000) is what owners said their home was worth, every 10 years. Neither is the price of all homes sold.
- **Gold was not a market price before 1968.** Through 1959 the column is the price set by law ($20.67 an ounce, then $35 from January 31, 1934). From 1960 it is the World Bank market average, which stayed at $35 until the London market split in March 1968.
- **The CPI before 1913 is an estimate.** BLS spliced earlier researchers' indexes and printed whole numbers, so year-to-year changes before 1913 are only good to about 2–4 percentage points. The 1913 inflation figure compares the first CPI-U year with that estimate.
- **2025 and 2026.** BLS collected no prices in October 2025 during the federal shutdown, so 2025 food prices average 11 months. 2026 is a partial year: averages cover January–November, and the stamp and minimum wage are the December 2026 rates. The `notes` column marks these rows.
- **The dollar column uses one month.** It divides the November 2026 CPI-U (a single month, not seasonally adjusted) by each year's yearly CPI-U, the same way the MarketSince inflation calculator does.
- **Postage** is the first ounce of a stamped domestic letter. Odd-size surcharges are left out. Before July 1, 1885 the rate was per half ounce; every year in this file is per ounce.
- **The minimum wage** is the federal rate for workers covered by the 1938 Act (the headline rate). State minimums are not included.
- **Factory pay** is average hourly earnings of production and nonsupervisory workers in manufacturing, before taxes.
- **Differences from the live year pages.** The pages at https://marketsince.com/prices/YYYY/ leave out a yearly food average unless all 12 months exist, so they show no 2025 food prices and no 2012 ground beef; this file gives the 11-month averages, the same figures shown (marked with *) on each item's own series page. This file also adds ground chuck for 1980–1983 and leaded gasoline for 1974–1975 from their series pages. Every other figure matches the year pages.
- **Revisions.** Agencies revise their data. The live pages use the latest figures; this file is a snapshot taken December 19, 2026.

## Update cadence

The live pages are rebuilt when source agencies publish new data. This archived file gets a new version once a year, after the year's full figures are out (about late February). Version 2027.1 will complete 2026.

## Data dictionary

All money is in US dollars of that year (not adjusted for inflation). A blank cell means no figure for that year.

| Column | Type | Unit | Meaning |
|---|---|---|---|
| `year` | integer | year | Calendar year, 1890–2026 |
| `bread_usd_per_lb` | decimal | $ a pound | White bread (1913–1972: BLS table; 1980 on: white bread, pan) |
| `eggs_usd_per_dozen` | decimal | $ a dozen | Eggs (1980 on: grade A, large) |
| `milk_usd` | decimal | $ per `milk_unit` | Whole milk, in the unit named in `milk_unit` |
| `milk_unit` | text | | "quart, delivered to the home" (1890–1972), "half gallon, whole, store" (1980–1997), "gallon, whole, store" (1998 on) |
| `butter_usd_per_lb` | decimal | $ a pound | Butter, 1890–1972 |
| `coffee_usd_per_lb` | decimal | $ a pound | Coffee (1980 on: 100% ground roast, all sizes) |
| `beef_usd_per_lb` | decimal | $ a pound | Beef, of the cut named in `beef_cut` |
| `beef_cut` | text | | "round steak" (1890–1972), "ground chuck" (1980–1983), "ground beef, 100% beef" (1984 on) |
| `gasoline_usd_per_gallon` | decimal | $ a gallon | Regular gasoline, US city average retail price including taxes |
| `gasoline_grade` | text | | "leaded regular" (1974–1975) or "unleaded regular" (1976 on) |
| `postage_stamp_usd` | decimal | $ a letter | First-class stamp, first ounce of a domestic letter, in force on December 31 |
| `minimum_wage_usd_per_hour` | decimal | $ an hour | Federal minimum wage in force on December 31 |
| `factory_wage_usd_per_hour` | decimal | $ an hour | Average hourly earnings, production and nonsupervisory workers in manufacturing |
| `new_home_median_price_usd` | integer | $ | Median sale price of new single-family homes sold that year (including land) |
| `home_value_median_census_usd` | integer | $ | Median value of owner-occupied homes at each census (1940, 1950 … 2000) |
| `gold_usd_per_oz` | decimal | $ a troy ounce | Gold, as described in `gold_basis` |
| `gold_basis` | text | | "official price fixed by law" (1890–1959) or "market price" (1960 on; 1960–1967 held at the $35 official price) |
| `cpi_u_index_1982_84` | decimal | index, 1982–84 = 100 | Consumer Price Index for All Urban Consumers, all items, US city average, yearly |
| `cpi_basis` | text | | What the CPI figure is that year: BLS estimate (1890–1912), BLS annual average (1913–2025), or the January–November 2026 average |
| `inflation_pct` | decimal | % | Change in `cpi_u_index_1982_84` from the year before (blank for 2026, a partial year) |
| `dollar_value_in_nov_2026_usd` | decimal | $ | What $1 of that year buys in November 2026 (purchasing power) |
| `source_changes` | text | | Items that begin, end or change source that year (blank if none) |
| `notes` | text | | Partial-year and 11-month averages in that row (blank if none) |

Companion table `us_everyday_prices_sources.csv`: `column`, `first_year`, `last_year`, `what_was_priced`, `series_id` (MarketSince's series id), `unit_as_published`, `converted` (e.g. cents ÷ 100), `how_the_yearly_value_is_formed`, `source`, `source_url`, `source_type` (US government release, World Bank release, or MarketSince transcription of a printed US government table), `license_of_source`, `marketsince_page`.

## License

This CC BY 4.0 license covers this US Everyday Prices package only. All other MarketSince data stays under the site's terms at https://marketsince.com/terms/.

**Creative Commons Attribution 4.0 International (CC BY 4.0)**, https://creativecommons.org/licenses/by/4.0/. You may share and adapt the data for any purpose if you credit MarketSince and link to https://marketsince.com/prices/. The underlying US government figures and US law are public domain. Gold prices from 1960 are from the World Bank's Commodity Price Data under CC BY 4.0 (credit: World Bank); MarketSince's change is averaging the monthly figures to yearly ones.

## How to cite

> MarketSince. (2026). *US Historical Everyday Prices & Purchasing Power, 1890–2026* (Version 2026.1) [Data set]. San Pratobornum LLC. https://doi.org/10.5281/zenodo.25438090

Permanent DOI (all versions): https://doi.org/10.5281/zenodo.25438090 (this version, 2026.1: https://doi.org/10.5281/zenodo.25438091). `CITATION.cff` has the same information in machine-readable form. Please also cite the original agency sources you rely on.

Not financial, tax, or legal advice. Questions: help@marketsince.com.
