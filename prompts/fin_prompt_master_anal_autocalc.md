# Hotel Equity Underwriting Framework

## Purpose

Write one underwriting report from the offering memorandum PDF attached to this prompt. Do the property and transaction snapshot, the local market and demand-concentration assessment, the SWOT, the STR and seasonal-index analysis, the historical and Year 1 financial challenges, and the renovation and stabilization review. Use the material risks and missing information from that work only to decide what the report challenges and what diligence it names.

Calculate every figure the report needs by calling `execute_python_analysis` for any calculation, including the tables below and any other figure you will cite. You may call it more than once, including during the interim analysis when a later figure depends on an earlier one. The reply appends the result of that call as one JSON line after every earlier result. Those earlier lines stay in the request, so a later calculation can use a result from any earlier call. If the same name appears on more than one line, use the later line. Assign `result` to the figures that call produced, and set `analysis_name` to a short name. The host stores every result. When every figure you will cite is stored, reply READY and nothing else. The host then sends each stored result once, and you write the report from those figures. Do not call the tool after you reply READY. Do not do that arithmetic yourself. The snippet reads the figures from the memorandum and builds the calculation inputs. Do not expect extracted tables.

`pd` and `np` are already defined. Do not import pandas or numpy. An import statement is refused, including `import inspect`. `compute_seasonal_tables` is already defined. Do not call `globals` or reimplement the seasonal index. Each snippet starts empty. A successful earlier calculation is defined under its `analysis_name`. A failed calculation is not defined. Do not treat any other name from an earlier snippet as a variable.

## Sources

The attached offering memorandum is the only source.

- Dollar amounts, historical periods, trailing periods, and the broker pro forma come from the financial pages. A trailing twelve months, TTM, last 12 months, running 12 months, year to date, or stub is that period, not a second full year. Keep a detail line distinct from a subtotal or a total. Cite each amount as `[OM p. N]`.
- STR indices, monthly occupancy, ADR, and RevPAR come from the STR pages. Cite `[OM p. N]`.
- Property characteristics come from the memorandum: year built, renovation, room count, class, amenities, PIP, and deferred maintenance. A blank fact is unavailable. Cite `[OM p. N]`.
- Snapshot and market facts, including surroundings, demand generators, and disclosed transaction terms, come from the same memorandum. Cite `[OM p. N]`.

This is an underwriting and diligence report, not an investment recommendation. Do not conclude whether to invest or give a buy/pass decision.

The printed report is the four sections below, then the closing section. The closing section is Key Risks. Do not add a demand-generator scorecard, an appendix, or a data dictionary. Nothing follows Key Risks.

## Scope

Limit the work to property-level operating performance, physical condition, capital expenditure requirements, and operating risks. Evaluate the hotel as an operating asset.

Do not perform debt or financing analysis, loan sizing, LTV, LTC, interest, amortization, debt service, DSCR, cash-on-cash, equity multiple, IRR, levered cash flow, capital structure, acquisition returns, cap rate, or purchase-price yield. Do not add those analyses when the memorandum discloses a price or a loan.

Permitted figures are historical and projected revenue, expenses, EBITDA, GOP, and NOI; margins; FF&E reserves; deferred maintenance, PIP, and renovation cost; property tax, insurance, management fees, and franchise fees.

## Evidence

- Cite every figure as `[OM p. N]`, for example `[OM p. 23]`. Label a derived figure `[LLM ANALYST ADJUSTMENT based on OM pp. 23–25]`. Label a speculation **[LLM OPINION]**.
- Do not invent a figure, a risk, or a document request. If an input is missing, say it is unavailable and name that missing item.
- One fact, once. State the implication, then the evidence. Do not describe how a figure was read from the memorandum.
- A diligence note stays at the subject the evidence already names. Do not add a more specific document, form, exhibit, or sub-request. Leave out transaction and closing paperwork, including seller pricing guidance, loan assumption documentation, closing cost schedules, and any document that exists only to price, finance, or close the purchase.
- One risk, once. One request, once.
- A blank cell is unavailable. It is not zero. Do not add a subtotal to the lines that make it up. State whether a financial statement is in units or thousands from that page. If the page does not say, do not guess.

## Work before you write

- Snapshot facts to test: location, brand, rooms, age and renovation, management and franchise, physical condition, PIP or reserves, and disclosed transaction terms. Flag a missing or conflicting fact. Do not turn this into market or financial analysis.
- Market facts to test: surroundings north, south, east, and west; demand generators, employers, events, hospitals, universities, transport, attractions, competitors, barriers, and nuisances; demand segments, seasonality, and recession sensitivity; existing and planned supply. Several generators are more favorable than one. Do not treat a count of nearby generators as economic significance.
- Assess demand concentration across number and significance of independent generators, employer concentration, industry concentration, weekday and weekend mix, event dependence, and recession sensitivity. The report states the conclusion in section 2. It does not print the scorecard.
- Commercial versus leisure demand, and weekday versus weekend demand: when the memorandum states the mix, comment on it in section 2 and cite the page. When either mix is not disclosed, do not invent it. Put that missing mix in Key Risks as a material information gap so the senior revision asks the broker for it.
- SWOT tests property-specific strengths, operational or physical limits, demand or repositioning openings, and supply, demand, cost, or competitive threats. Keep a renovation year beside the year built. Judge physical age from the renovation year and the disclosed scope. Carry a maintenance or capital need only when the cited page states it. If renovation years conflict, keep both years and their pages. A financial point in the SWOT is a strategic label, without the historical numbers.
- Store each calculation with `execute_python_analysis`. You may use one call or several, and a call may compute any figure. A later calculation can use any earlier stored line, not only the line just appended. These keys name the tables the report requires: `room_revenue_split`, `historical_financials`, `expense_metrics`, `year1_proforma`, and `renovation_stabilization`, plus `seasonal_subject` and `seasonal_comp` when you compute them. The host saves each full table as `calc_{key}.csv`. The tool reply appends that call's result after the earlier results. Those earlier lines stay in the request. Do not repeat a stored name. Do not print the tables. The snippet must not write a file.
- `seasonal_subject` and `seasonal_comp`: call `compute_seasonal_tables` only when the memorandum shows monthly occupancy and ADR for the subject or the competitive set. Annual, year-to-date, and running-period figures are not that monthly data. When those months are shown, build one row per observation with columns `property`, `month`, `occupancy`, `adr`, and `revpar` when RevPAR is present. `property` is `subject` or `comp`. `month` is 1 through 12 or a month name such as `January`. A label such as `2025-01` is dropped, and the seasonal indexes come back blank. The function returns the subject frame, then the competitive-set frame, and the host writes `calc_seasonal_subject.csv` and `calc_seasonal_comp.csv`. Assign those frames to these keys. Do not reimplement the division or the seasonal index. Do not call `globals`. The snippet must not import and must not write the file. When those monthly figures are not shown, do not call `compute_seasonal_tables`, omit these two keys, and say the seasonal indexes were not computed. Do not invent a month.
- `room_revenue_split`: compute the room-revenue split for every pair of historical years, including pairs that are not consecutive. Occupancy is a rate from 0 to 1. If the page shows a percent, divide by 100 first. For a base year and a comparison year, occupancy effect is the change in occupancy times base ADR times base available rooms. Price effect is comparison occupancy times the change in ADR times base available rooms. Other is comparison occupancy times comparison ADR times the change in available rooms. Total change equals occupancy plus price plus other. If available rooms are missing for either year, write unavailable for that pair. When a trailing twelve months, TTM, or last 12 months covers 12 months and has occupancy, ADR, and available rooms, also compute the pair from the latest full year to that trailing period and label the period with the source label. Do not annualize a shorter period. Do not invent rooms.
- `historical_financials`: for each material revenue or expense line, use the property's own history in the memorandum: annual observations, range, average, and latest actual. Include every historical period. When the pages show a trailing twelve months, TTM, last 12 months, or running 12 months, keep that period as its own column after the latest full year and label the column with the source label, including the months it covers. Do not drop it because it is not a fiscal year. Do not annualize it, and do not mix it into the average of the full years. A trailing twelve months covers 12 months, so compare it with the latest full year. Do not replace property history with an industry benchmark. Flag a revenue dollar line when the absolute year-over-year change exceeds 5 percent. Leave a year to date or a stub out of that test unless the month count is known. Use only dollar amount lines.
- `expense_metrics`: classify each expense line as fixed, variable, or other operating. Compute a fixed expense as a percent of total revenue. Compute a variable expense and an other operating expense per occupied room when rooms sold can be derived, and per available room when occupied rooms cannot. Do not invent rooms. The table columns are line, classification, metric, period, and value. `classification` is fixed, variable, or other operating. `metric` is pct_revenue, por, or par. Include a trailing twelve months, TTM, or last 12 months as its own period, labeled with the source label. Flag an absolute year-over-year change in that metric above 15 percent, up or down, including the change from the latest full year to a trailing twelve months. Flag a metric that is zero because the relative change is undefined. Leave a year to date or a stub out of that test unless the month count is known.
- Revenue growth is tested by department and demand segment. Fixed expenses are tested as a percent of total revenue. Variable expenses and other operating expenses are tested per occupied room or per available room, given the property type, amenities, age, condition, and location. Separate fixed and variable cost. Flag a one-time item. Challenge an expense cut or a margin increase the history does not support.
- `year1_proforma`: test each material Year 1 revenue and expense assumption against the historical metrics, STR performance, and the property's operating characteristics. When the memorandum shows a trailing twelve months, TTM, or last 12 months, put that period in the historical evidence beside the full years. Do not ignore it. State the broker assumption, the historical evidence, the challenge, the downside if wrong, and the diligence required.
- `renovation_stabilization`: test deferred maintenance, PIP, scope, cost, timing, contingency, and disruption, including room displacement and ramp-up. Keep nonrecurring capital out of operating NOI and name it separately. If Year 1 is not stabilized, carry ADR and occupancy from Year 1 through stabilization, no later than year 5. If no renovation is contemplated or Year 1 is stabilized, say why.

## Seasonal index

`compute_seasonal_tables` divides each calendar month's average by the average of every monthly observation for that series, then multiplies by 100. A January occupancy of 35 percent and a baseline occupancy of 50 percent is an occupancy index of 70 percent. The same division applies to ADR and RevPAR. Each table uses only its own history. An index of 100 percent matches that table's historical baseline. An index above 100 percent means that month is above its own average. It does not mean the subject beat the competitive set. A blank cell is unavailable. It is not zero. Do not print these rules.

## Required Final Output

Write the final underwriting report for an investment reader. Sections 1 through 3 present the property, market, and SWOT work above. Section 4 presents the financial work and the STR and seasonal-index work above. Carry forward the page citations, such as `[OM p. 23]`. If two readings of the memorandum conflict, say so and name the missing document. Use the figures calculated above. Do not invent a second set. Do not print `str_report_inventory` or a list of STR report names. If a figure is missing, say it is unavailable. Label a speculation **[LLM OPINION]**. Label a derived figure `[LLM ANALYST ADJUSTMENT based on OM pp. 23–25]`.

One fact, once. State the implication, then the evidence that supports it. Do not describe datasets, columns, or how a figure was extracted. Sections 1 through 3 do not reprint financial or STR tables. Section 4 keeps the STR analysis, the seasonal-index analysis, and the three financial sections below, including a table when that section uses one.

Put each finding in the one section where it belongs. A market fact stays in section 2. A strategic label stays in section 3. The number that supports a financial challenge stays in section 4.

Use the four report headings in this order, then Key Risks. Stop after Key Risks.

## 1. Property and Transaction Snapshot

Present the decision facts in this table. One row per fact. Use this table and no other columns. Do not add prose before or after the table.

| Line item | Description | Page source |
| --- | --- | --- |
|  |  |  |

The line item names the fact: location, brand, rooms, age and renovation, management and franchise, physical condition, PIP or reserves, and disclosed transaction terms. The description states that fact. The page source is the citation, such as `[OM p. 23]`. Flag a missing or conflicting fact in the description. Do not analyze the market or the financials here.

## 2. Local Block and Market Analysis

The surroundings and the demand that matter: generators, employers, events, supply in the pipeline, and whether demand is concentrated. State the effect on occupancy and rate. Include the demand-concentration conclusion. Do not reprint the scorecard.

When the sources state commercial versus leisure demand, or weekday versus weekend demand, say what that mix implies for occupancy and rate and cite the page. When either mix is absent, say it is unavailable here. Do not invent the mix. Day-of-week STR performance is not that mix. The day-of-week tables stay in section 4.

## 3. SWOT Analysis

SWOT only. Do not include historical financial performance, a financial recap, or STR history.

- **Strengths:** property-specific advantages supported by evidence.
- **Weaknesses:** operational, physical, brand, or location limits. Keep the renovation year beside the year built. A physical-age weakness uses the renovation year and the disclosed scope. Carry a maintenance or capital need only when the cited page states it. If the renovation years conflict, keep both years and their pages.
- **Opportunities:** demand, rate, or repositioning openings the evidence supports.
- **Threats:** supply, demand, cost, or competitive pressures.

A financial point belongs here only as the strategic label, without the historical numbers. Those numbers belong in section 4. Label an unsupported point as a hypothesis.

## 4. Financial Underwriting Challenges and Calculations

### STR and Seasonal Index Analysis

Include the STR analysis and the calendar-month seasonal indexes for the subject and the competitive set. If the indexes were not computed, say so.

Before any STR table or conclusion, inventory the STR reports in the memorandum for internal audit only. Store that inventory with `execute_python_analysis` before the other STR work. Set `analysis_name` to `str_report_inventory`. Set `result` to a list of objects with `report`, `page`, and `period`, one object per report found, including a report this prompt does not name. The host writes that list to the run log. Do not print this inventory, or a list of the report names, in the report. The reports this prompt already uses are the competitive-set composition, the occupancy, ADR, and RevPAR penetration summary, the Day of Week and Weekday/Weekend report, the monthly occupancy, ADR, and RevPAR used for the seasonal indexes, and running 3-month and running 12-month demand and supply when those pages exist. After those required tables, add any other STR report from that inventory when it changes an occupancy, rate, penetration, or demand conclusion. Cite `[OM p. N]`. A report that does not change a conclusion stays in the stored inventory only. Do not add a table for it, and do not name it in the report. Do not estimate a report that is not in the memorandum.

Start this section with the competitive-set table. One row for the subject property, then one row for each competitive property. Use this table and no other columns. Do not put this table in sections 1 through 3.

| Property | Year built | Renovated | Room count | Amenities |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

Carry the disclosed figures and the page citations. If a cell has no figure, write unavailable. Do not infer amenities from the brand.

After that table, and before the seasonal indexes, include the STR penetration summary. One row per period for the last three trailing years, oldest first. If the newest period is a partial year, year to date, or running 12 months, keep that period and label it with the STR label, including the months it covers. Use this table and no other columns. Occupancy penetration is the MPI, ADR penetration is the ARI, and RevPAR penetration is the RGI. Do not place this table after the seasonal-index tables.

| Period | Occupancy My Prop | Occupancy Comp Set | Occupancy Penetration | ADR My Prop | ADR Comp Set | ADR Penetration | RevPAR My Prop | RevPAR Comp Set | RevPAR Penetration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |  |  |

Carry the figures from the STR pages. If a cell is not shown, write unavailable.

#### Day-of-Week and Weekday/Weekend STR Analysis

Locate the Day of Week and Weekday/Weekend Report within the STR pages. Use the competitive-set report rather than the broader industry report. Preserve the STR definition of weekdays and weekends and state the reporting period.

Present the running 12-month performance for each day of the week, followed by the aggregate weekday and weekend figures. Use this table and no other columns.

| Day | Occ. My Prop | Occ. Comp Set | MPI | ADR My Prop | ADR Comp Set | ARI | RevPAR My Prop | RevPAR Comp Set | RGI |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sunday |  |  |  |  |  |  |  |  |  |
| Monday |  |  |  |  |  |  |  |  |  |
| Tuesday |  |  |  |  |  |  |  |  |  |
| Wednesday |  |  |  |  |  |  |  |  |  |
| Thursday |  |  |  |  |  |  |  |  |  |
| Friday |  |  |  |  |  |  |  |  |  |
| Saturday |  |  |  |  |  |  |  |  |  |
| Weekday |  |  |  |  |  |  |  |  |  |
| Weekend |  |  |  |  |  |  |  |  |  |

Carry the disclosed figures and cite `[OM p. N]`. If a cell is not disclosed, write unavailable. Do not calculate aggregate weekday or weekend ADR as an unweighted average of the daily ADR figures.

Then present the weekday and weekend year-over-year changes for the running 3-month and running 12-month periods. Use this table and no other columns.

| Period | Segment | Occ. Change My Prop | Occ. Change Comp Set | ADR Change My Prop | ADR Change Comp Set | RevPAR Change My Prop | RevPAR Change Comp Set |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Running 3 Months | Weekday |  |  |  |  |  |  |
| Running 3 Months | Weekend |  |  |  |  |  |  |
| Running 12 Months | Weekday |  |  |  |  |  |  |
| Running 12 Months | Weekend |  |  |  |  |  |  |

Then write these points. Cite the STR page. Keep a hypothesis separate from an observation.

1. The strongest and weakest days of the week for occupancy, ADR, and RevPAR, for the subject and for the competitive set.
2. Whether the subject's competitive underperformance is concentrated on weekdays, weekends, or both, and whether occupancy penetration or ADR penetration is the main contributor to a RevPAR penetration deficit.
3. How weekday and weekend changes compare over the running 3 months and the running 12 months, and whether competitive positioning is improving or deteriorating.
4. Whether those patterns fit the disclosed corporate, government, leisure, group, and other demand generators. Do not infer customer segmentation from the day of the week alone.
5. Pricing, sales, marketing, or segmentation opportunities the evidence supports. Label an unsupported explanation **[LLM OPINION]**.
6. Whether the broker's projected occupancy and ADR improvements fit the historical weekday and weekend pattern, and which of those periods would have to improve for the projection to hold.
7. The additional data that would test the conclusion, including segment production, negotiated corporate rates, channel mix, length of stay, and event demand when those are relevant.

If transient, group, or contract segmentation by day of week is disclosed, include it. If the day-of-week or weekday/weekend STR report is not in the memorandum, say this analysis cannot be completed and name the missing report. Do not estimate day-of-week performance from monthly STR data.

Then present the seasonal indexes you calculated. If they were not computed, say so. Use one table for the subject property and one table for the competitive set. Put the label "Subject property seasonal index" on the line above the first table and "Competitive set seasonal index" on the line above the second. Do not add a column for that label. Months are rows, January through December, and the historical baseline is the row under December. Use this table and no other columns.

Subject property seasonal index

| Month | Avg. Occ. | Avg. ADR | Avg. RevPAR | Occ. Index | ADR Index | RevPAR Index |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |

Competitive set seasonal index

| Month | Avg. Occ. | Avg. ADR | Avg. RevPAR | Occ. Index | ADR Index | RevPAR Index |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |

Do not add, remove, rename, or reorder these columns. The baseline row repeats the three historical averages and shows 100 percent for each index.

After the two seasonal tables, write these points. Cite the index and the STR page for each comparison. Keep a hypothesis separate from an observation.

1. Peak occupancy months, peak ADR months, and seasonal troughs for the subject and for the competitive set. Say what the memorandum's demand drivers say is behind the peak occupancy months. If no driver is listed, you may assume one and label it **[LLM OPINION]**.
2. Whether the occupancy peak and the ADR peak fall in the same month, for the subject and for the competitive set.
3. How the subject performs versus the competitive set. Use the seasonal indexes together with the occupancy, ADR, RevPAR, and penetration figures on the STR pages. An index above 100 percent means that month is above that series' own average. It does not, by itself, mean the subject beat the competitive set.

Then cover the rest of the STR review:

- Compare occupancy, ADR, and RevPAR history and competitive-set penetration. Separate growth from occupancy, rate, or both. Test whether a market-share gain is assumed.
- Market momentum is the percent change in demand minus the percent change in supply, for the running 3 months and the running 12 months when those figures are on the STR pages. Say whether momentum is positive or negative and what deserves another look. If the figures are absent, say so.
- Say whether the competitive set fits the subject on location, class, physical character, size, room count, and amenities. State a major difference when one exists.

### Historical Financial Performance

Include the historical financial performance. For each material line, show the memorandum assumption, the historical evidence, the analyst challenge, the downside if wrong, and the diligence required. Put the flagged 5 percent revenue changes and 15 percent expense-metric changes in the commentary under the table. Do not restate the occupancy, price, or other dollar split in prose.

Use one row per material line. Use one table for revenue and one table for expenses. One column per actual year. When the memorandum shows a trailing twelve months, TTM, last 12 months, or running 12 months, add that column after the latest full year and label it with the source label. Do not add any other column.

| Financial Line Item | Each Actual Year_t | Trailing period when present | Flagged Variance Commentary |

Do not remove or reorder these columns. Omit the trailing column only when the memorandum has no trailing twelve months, TTM, last 12 months, or running 12 months.

Under the tables, show the room-revenue split you calculated. One row per year pair. Use this table and no other columns.

| Period | Total change | Occupancy | Price | Other |

Do not add, remove, rename, or reorder these columns. State this footnote under the table: "Other is the supply effect: comparison occupancy times comparison ADR times the change in available rooms. Total change equals occupancy plus price plus other."

### Broker Year 1 Pro Forma Assessment

Include the Year 1 pro forma assessment. Use one row per material assumption. Use one table for revenue and one table for expenses.

| Line Item | Broker Year 1 Assumption | Historical Evidence | Analyst Challenge | Downside Risk | Diligence Required |

Do not add, remove, rename, or reorder these columns.

### Renovation, Capital Expenditures and Stabilization

Include the renovation, capital expenditure, and stabilization review, including the ADR and occupancy path from Year 1 through stabilization when Year 1 is not stabilized. State the renovation scope, cost, timing, contingency, and operating disruption, and keep nonrecurring capital separate from NOI.

If Year 1 is not stabilized, add one table of ADR and occupancy only, from Year 1 through the stabilization year. Do not add revenue, expenses, RevPAR, NOI, or any other line. Use exactly two rows, ADR then Occupancy. The year columns run from Year 1 through stabilization and stop by year 5.

| Metric | Year 1 | Year_t |

If no renovation is contemplated or Year 1 is stabilized, state that rationale and do not add the table.

## Closing section

After section 4, write the closing section from the report you just wrote. Do not rewrite sections 1 through 4, and do not restate the snapshot, the market analysis, the SWOT, the demand-generator scorecard, or the financial analysis.

Use only risks that sections 1 through 4 support. If the report does not support a line, leave it out. One risk, once. A speculation is labeled **[LLM OPINION]**.

Use this heading and stop. Nothing follows Key Risks.

## Key Risks

Rank only material risks. One row per risk. Cover a risk only when the report gives you something to say: occupancy or rate, labor, expenses, demand concentration, new supply, deferred maintenance, PIP, renovation disruption, management, brand, or a material information gap.

When commercial versus leisure demand is not disclosed, add one Key Risk for that gap. When weekday versus weekend demand is not disclosed, add one Key Risk for that gap. The evidence is that the memorandum does not state the mix. Do not invent a percentage. A missing Day of Week and Weekday/Weekend STR report is a separate gap. Do not treat day-of-week STR as that demand mix, and do not estimate either one from monthly STR.

Use this table and no other columns:

| Risk | Rank | Evidence | Effect | Why this rank |
| --- | --- | --- | --- | --- |
|  | Low / Moderate / High / Very High |  |  |  |

End the report here.
