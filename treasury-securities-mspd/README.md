# US Treasury Securities Outstanding at Year-End, 1953–2001

**Every marketable US Treasury security outstanding at the end of each year from 1953 to 2001, line by line from Treasury's December *Monthly Statement of the Public Debt*: bills, certificates, notes and bonds, with coupon, dates and the amounts issued, retired and outstanding.**

The Monthly Statement of the Public Debt (MSPD) lists each Treasury security outstanding at the end of the month. For 1953–2001 the statements exist only as printed pages. MarketSince transcribed the detailed list of marketable securities from page images of those statements and checked every line against the statement's own printed totals. This file holds the December statement of every year, 1953–2001: the 8,319 lines that passed and are published on the site, one row per security per year.

| | |
|---|---|
| Statements | 49: the December statement of every year, 1953–2001 |
| Rows | 8,319 (one per security per year) |
| Distinct securities | 3,553 (1,114 notes and bonds, each with its own live page) |
| Total marketable debt | $154.6 billion (Dec 31, 1953) → $2.98 trillion (Dec 31, 2001), as printed |
| Fully checked rows | 8,134 of 8,319 (see `checked`) |

**Live version, one page per year and per note and bond: https://marketsince.com/treasury-securities/**. The site also has the monthly statements of 1961–1978 (January to November), which are not in this file. This file is a fixed snapshot (version 1.0, taken Dec 19, 2026, of the data frozen Dec 6, 2026).

## Files

| File | What it is |
|---|---|
| `treasury_securities_mspd_december_1953_2001.csv` | The data: one row per security per year, 8,319 rows, 26 columns (UTF-8, comma-separated, header row) |
| `README.md` | This file: method, sources, limits, data dictionary |
| `CITATION.cff` | Citation metadata |

## Coverage

One statement per year: the December statement, dated December 31, for every year from 1953 to 2001 (49 statements, no gaps). Rows per statement run from 58 (Dec 1953) to 273 (Dec 1992).

Treasury also issued a statement every month. For 1961–1978 MarketSince has read and published all of them on https://marketsince.com/treasury-securities/ (each of those years' pages has a month-by-month table, and its CSV download, with a free account, holds every monthly statement). They are not in this file, which holds year-end positions only.

## Method

- **What was read.** Only the detailed list of *interest-bearing marketable public issues*: Treasury bills, certificates of indebtedness, Treasury notes, Treasury bonds, inflation-indexed notes and bonds (from Dec 1997), and the few "other bonds" printed inside the marketable section (Panama Canal loan, Postal Savings bonds, Federal Financing Bank). Reading stops at the "Total marketable" line. Savings bonds, special issues, other nonmarketable debt, guaranteed debt and agency tables are not included.
- **How.** Each line was transcribed from the page image of the printed statement (1953–1996 are page pictures with no text layer; 1997–2001 PDFs also carry a text layer). Titles are kept as printed, made readable (fractions as `2-1/2%`, "do" (ditto) marks resolved to the value they repeat). Amounts are kept exactly as printed, in the units the statement uses; a dollar version is added.
- **Checks on every statement.** (1) each printed subtotal equals the sum of its lines (to the cent for dollar tables, within rounding for millions); (2) "Total marketable" equals the sum of the subtotals; (3) on each line, amount issued − amount retired = amount outstanding; (4) the coupon and dates parse, and issue date ≤ statement date ≤ maturity; (5) a line's dates and coupon agree with its own title (for example "Series A-1972" must mature in 1972) and with the same security in other statements; (6) from one statement to the next, large moves and securities that vanish before maturity are listed for review.
- **Result.** 46 of the 49 December statements pass every check. In the other 3 (Dec 1977, Dec 1978, Dec 1996), a line is published only if its own arithmetic holds, its dates and coupon parse, and no check names it. Lines that failed were re-read from the page image at higher zoom (Dec 6, 2026).
- **Lines under review are left out.** 6 lines of the December statements (Dec 1977, Dec 1978, Dec 1996) have at least one cell that could not yet be read with certainty (a blotted, overinked, faint or punched-through figure). They are not in this file. The live statement pages show them as "Under review".
- **A second Treasury source for 12 unreadable amounts.** Where the statement's own amount outstanding could not be read (Dec 1976, 1977 and 1978), it was read instead from the *Treasury Bulletin*: Table PDO-1 (maturity schedule) or Table MQ-1 (bill quotations) for the same security and the same month-end. 3 bill values come from an MQ-1 table dated the last trading day of the month; that was used only when the same bill neither was issued nor matured between that day and the month-end (bills were not bought back, so the amount cannot change). Every such value had to agree with every digit the statement still shows. Column `outstanding_source` names the Bulletin issue, page and table.
- **Printed misprints are kept as printed.** On 1 line (Dec 1981) the statement's own figures do not add up (re-read and confirmed from the image). It is published as printed, marked `checked` = `source misprint`.
- **Identifiers.** `security_id` is MarketSince's own key, built from the security type, coupon, issue date and maturity (plus the series letter for notes), so the same security can be followed from year to year. Where Treasury printed a note or bond's issue date differently in some statements (for example the 1996 switch from dated date to settlement date), the key uses the usual date; the `issue_date` column keeps what was printed.

## Sources

| Part | Years | Source |
|---|---|---|
| Every line | 1953–2001 | U.S. Department of the Treasury, *Monthly Statement of the Public Debt of the United States*, "Entire" statement PDFs on [Fiscal Data](https://fiscaldata.treasury.gov/datasets/monthly-statement-public-debt/) (file pattern `https://fiscaldata.treasury.gov/static-data/published-reports/mspd-entire/MonthlyStatementPublicDebt_Entire_YYYYMM.pdf`) |
| 12 amounts outstanding (see `outstanding_source`) | 1976–1978 | U.S. Department of the Treasury, *Treasury Bulletin*, Tables PDO-1 and MQ-1, Internet Archive scans (items such as [treasurybulletin1974unitoct](https://archive.org/details/treasurybulletin1974unitoct)) |

Both are US government publications. The numbers are Treasury's; the transcription, the checks, the dollar conversion and the identifiers are MarketSince's work.

## Known limits

- **Year-end only.** Each year has its December statement only. Securities issued and repaid within the same year (many bills) never appear. The monthly statements of 1961–1978 are on https://marketsince.com/treasury-securities/ but not in this file.
- **Marketable debt only.** Savings bonds, special issues to government trust funds, other nonmarketable debt, guaranteed debt and agency securities are not in the file.
- **6 lines under review are left out** (Dec 1977, Dec 1978 and Dec 1996). In those statements the rows here do not add up to the printed total. The printed subtotals and totals themselves are not in this file; they are on the live statement pages.
- **Units change in 1974.** Through December 1973 the statements print amounts in dollars (and cents); from December 1974 on they print millions of dollars. `amount_*_usd` converts millions to dollars, but those values are only as precise as the printed millions.
- **Combined bill lines.** When the statement prints one amount for several bill issues of the same maturity (a brace), every line of that set shares a `group` label and the combined amount is on the first line only; the others have a blank amount. 1,513 rows are in such groups. Add a group's amounts, not its lines, when summing.
- **Blank amounts.** 7 lines (Dec 1976, 1977, 1978 and 1983) print an asterisk meaning "$500 thousand or less" in place of an amount; their amount is blank and the note says so.
- **Bill rates are yields.** For bills, `coupon_pct` is the rate printed for the bill (its yield at sale), not a coupon.
- **No CUSIP numbers.** CUSIP identifiers are licensed by CUSIP Global Services and are not included. Use `security_id`, or the coupon, issue date and maturity.
- **Footnotes are not transcribed.** Where the statement prints a footnote reference instead of a call date (for example "see footnote 6"), that text is kept as printed. Note markers such as "footnote 2" record the footnote marks on the line.
- **185 rows are not fully checked.** 184 have `checked` = `no`: they passed their own line checks, but their section's printed subtotal did not match the rows or could not be checked. 1 is a printed misprint (`checked` = `source misprint`).
- **Statements carry revisions.** Each row is what that statement printed at the time; later statements sometimes show a different figure for the same security.

## Update cadence

This is a fixed snapshot of a closed historical record; version 1.0 will not change. A later version may add lines now under review if they can be read with certainty. The live pages show any such change first.

## Data dictionary

Dates are YYYY-MM-DD. Amounts are US dollars of the time (not adjusted for inflation).

| Column | Type | Unit | Meaning |
|---|---|---|---|
| `row_id` | text | | Unique row key: the statement (YYYY12) and the line number in MarketSince's transcription of it, e.g. `196512-014`. Lines follow the printed order. |
| `statement_date` | date | | Date of the statement (December 31 of the year) |
| `section` | text | | `bills`, `certificates`, `notes`, `bonds`, `inflation_notes`, `inflation_bonds`, or `other_bonds` (Panama Canal, Postal Savings, Federal Financing Bank) |
| `title` | text | | The security's title as printed, made readable (e.g. `Treasury 2-1/2% bonds of 1967-72 (dated Nov. 15 1945)`, `Treasury bills maturing Jan. 7 1954`) |
| `coupon_pct` | decimal | % per year | Interest rate. For bills, the printed rate is the yield at sale. Blank where none is printed. |
| `issue_date` | date | | Issue date as printed |
| `call_date` | text | | Date from which the security can be called (redeemed early), as printed; usually a date, sometimes text such as "see footnote 6". Blank if none. |
| `maturity_date` | date | | Maturity date. Blank for a few aggregate lines; text for 2 lines printed as "20 years from date of issue". |
| `interest_payable` | text | | Interest payment dates as printed (e.g. `Feb. 15 Aug. 15`) |
| `units` | text | | Units of the printed amounts: `dollars` (Dec 1953–Dec 1973) or `millions` (Dec 1974–Dec 2001) |
| `amount_issued_printed` | decimal | `units` | Amount issued, as printed. Blank if not printed. |
| `amount_retired_printed` | decimal | `units` | Amount retired (redeemed or exchanged), as printed. Blank if not printed. |
| `amount_outstanding_printed` | decimal | `units` | Amount outstanding at the statement date, as printed. Blank if not printed (see `group`). |
| `amount_issued_usd` | decimal | $ | `amount_issued_printed` in dollars |
| `amount_retired_usd` | decimal | $ | `amount_retired_printed` in dollars |
| `amount_outstanding_usd` | decimal | $ | `amount_outstanding_printed` in dollars |
| `outstanding_source` | text | | `statement`, or for 12 lines `Treasury Bulletin, <issue>, p. <page>, <table>` where the statement's own figure could not be read. Blank if no amount outstanding. |
| `group` | text | | Label shared by lines the statement prints with one combined amount (a brace); the combined amount is on the first line only. Blank if none. |
| `checked` | text | | `yes`: the line and its section's printed subtotal both add up. `no`: the line adds up but its subtotal did not match or could not be checked. `source misprint`: the printed figures themselves do not add up; kept as printed. |
| `statement_passed_all_checks` | true/false | | True if the whole statement passed every check |
| `note` | text | | Transcription notes: footnote marks on the line, "rate is yield", what was re-read and why, and the Treasury Bulletin citation where used |
| `security_id` | text | | MarketSince's key for the security across statements: type, coupon, issue date, maturity (and series letter for notes), e.g. `note-4.750-1967-02-15-1972-02-15-A`. Blank for 22 aggregate lines (Federal Financing Bank, Postal Savings, matured debt). |
| `security_label` | text | | Readable name of a note or bond, as on its live page (e.g. `Treasury 5% note, Series A-1970`). Blank for bills and certificates. |
| `source_page` | text | | Page of the statement's "Entire" PDF on Fiscal Data; `8+9` is a two-page spread (titles on the left page, amounts on the right) |
| `statement_url` | text | | The live page showing this statement (the year's page) |
| `security_url` | text | | The live page of this note or bond. Blank for bills and certificates. |

## License

This CC BY 4.0 license covers this Treasury securities package only. All other MarketSince data, including company and stock data, stays under the site's terms at https://marketsince.com/terms/.

**Creative Commons Attribution 4.0 International (CC BY 4.0)**, https://creativecommons.org/licenses/by/4.0/. You may share and adapt the data for any purpose if you credit MarketSince and link to https://marketsince.com/treasury-securities/. The license covers MarketSince's transcription, checks and additions. The Monthly Statement of the Public Debt and the Treasury Bulletin are US government works in the public domain.

## How to cite

> MarketSince. (2026). *US Treasury Securities Outstanding at Year-End, 1953–2001, from the Monthly Statement of the Public Debt* (Version 1.0) [Data set]. San Pratobornum LLC. https://doi.org/10.5281/zenodo.25438098

Permanent DOI (all versions): https://doi.org/10.5281/zenodo.25438098 (this version, 1.0: https://doi.org/10.5281/zenodo.25438099). `CITATION.cff` has the same information in machine-readable form. Please also cite the original source: U.S. Department of the Treasury, *Monthly Statement of the Public Debt of the United States*, with the statement date and page (`statement_date`, `source_page`).

Not financial, tax, or legal advice. Questions: help@marketsince.com.
