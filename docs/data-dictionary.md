# Housing Lab data dictionary

## Sources

One row per report, dataset, policy document or case-study record. Give each source a stable ID such as `SRC-009`. Keep the publisher, original title, edition or release year, place covered and direct link. Record the date you consulted the source and the stated reuse terms, or mark them `Check before redistribution`. Use Notes to explain access, sampling, draft status or a reported claim that still needs verification.

## Indicators

One row per indicator, geography, period, population and source. Reuse the source ID from **Sources** and enter the exact table, sheet, page or series code in **Source locator**. Use the reference period of the value, which can precede the publication year. Name the area and specify whether it covers a region, country, state, city or neighbourhood. Record the population or denominator, such as urban residents or renter households, and the reported definition. Enter the value numerically in the published unit. For a published `45.0%`, enter `45.0` as Value and `%` as Unit. Add a currency code where the unit calls for it. Use a blank value and `Missing` when a source shows a dash or an unavailable value. Use zero only when the source reports zero.

| Indicator | Definition to carry with the result | Minimum comparison information |
|---|---|---|
| Rent-to-income ratio | Rent as a share of income for the same reporting period. Specify whether the figure is a median of household ratios or a ratio of two separate medians. | Renter population, rent inclusions, income definition, geography and period. |
| Housing cost overburden | Share of a defined population above a specified housing-cost-to-income threshold. Record the source threshold and what costs it includes. | Denominator, threshold, cost and income components, and geography. |
| House price-to-income ratio | Reported house price divided by annual household income. Record the price and income statistics the source uses. | Unit type, market coverage, population, period and currency. |
| Upfront cash to move in | Advance rent plus all disclosed mandatory amounts due before move-in, including any refundable deposit. | Payment terms, fee coverage, currency, dwelling type and observation date. |
| Urban population in slums or informal settlements | Share of the urban population under the source’s definition of slums or informal settlements. | Denominator, indicator definition, geography, and reference year. |
| Adequacy or services | Source-defined measures of conditions such as access to water, sanitation, thermal comfort or secure tenure. | Measurement method, denominator, unit, place and period. |
| Construction cost or embodied carbon | Source-reported cost per floor area or emissions per floor area. Record what work or life-cycle stages are included. | Area basis, project type, date, currency or CO₂e unit, and scope. |

Compare records after checking their definitions, geography, coverage, periods and units. For the existing Lab prototype, use city-level evidence for city inputs and keep synthetic examples labeled as such. Store rent and income as separately sourced indicators with a compatible geography and time period. Add the exchange-rate source and date when comparing money values across currencies.

## Rental observations

Enter one row for a dwelling observed on a particular date. Use a stable reference for the individual ad, quote or transaction, plus the observation date, city, neighbourhood and dwelling type. Keep `Advertised ask`, `Agent quote` and `Documented paid` distinct. Online listings describe a sample of the advertised market. A sample without compatible household income evidence can describe rental prices and upfront cash requirements.

| Field | Entry rule |
|---|---|
| Observation ID | Unique and stable, for example `RENT-001`. |
| Observed date | Date the listing was seen, the quote was obtained or the transaction was recorded. Use the Notes field for an original listing or transaction date if it differs. |
| Quote currency and rent | Three-letter currency code and the rent for the quoted period. Exclude separately itemised charges from rent. |
| Months per quote | Number of months the rent quote covers. Enter `12` for an annual quote and `1` for a monthly quote. |
| Advance months | Number of months of rent due before moving in. Confirm explicitly. This can differ from the quote period. |
| Agent, agreement, deposit, service and other fees | Record amounts due before move-in in the same currency. For a confirmed absence enter `0`. Leave an undisclosed amount blank. Keep a refundability detail in Notes where relevant. |
| Fee coverage | `Complete` when all required fee lines are confirmed, including any zeros. `Partial` when any remain unknown. |
| Source reference | Listing link or an anonymised reference to a quote or receipt in private records. |
| Duplicate of | Use the original observation ID after confirming that two records refer to the same dwelling and observation. A repeated source reference on the same date is a prompt for manual review. Record the reason in Notes. |
| Monthly rent equivalent | Quoted rent divided by months per quote. This standardises the amount for comparison. |
| Upfront cash | Monthly rent equivalent × advance months plus the five fee fields. The workbook calculates this when all components are confirmed and entered. A refundable deposit still counts toward cash due. |
| Review | Flags missing basics, repeated IDs or source references, invalid amounts, and incomplete fees. Resolve flags before using the affected records. |

The template prepares 100 entry rows. To add more, copy the last row’s formats, dropdowns and formulas into new rows. The duplicate checks cover rows through 1007. Keep an untouched copy of the original workbook.
