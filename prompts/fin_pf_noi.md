# Independent {noi_horizon} NOI Forecast

## Place in the report

Add this section to the final report after section 4, Financial Underwriting Challenges and Calculations. When the same report also contains Key Risks, place this section before Key Risks. Include this section even if an earlier instruction says to stop after section 4.

Forecast property-level operating NOI for {noi_forecast_years} {noi_year_word}. Do not calculate debt service, DSCR, IRR, cash-on-cash, equity multiple, or a purchase-price yield.

## Method

Independently forecast {noi_horizon} NOI. Start from the latest historical actual financials.

Derive each revenue and expense assumption from the property's own historical operating metrics. Use STR results, market conditions, and property-specific facts when they are disclosed. Do not replace property history with an industry benchmark.

Do not invent a figure. If an input is missing, say it is unavailable and name that missing item. Cite the financial source named below. Label a speculation **[LLM OPINION]**. Label a derived figure `[LLM ANALYST ADJUSTMENT]` and name the rows or pages it uses.

## Financial source

Take every dollar amount in this forecast from the offering memorandum already supplied with this prompt. Cite a memorandum fact, for example `[OM p. 23]`.

## Independent {noi_horizon} NOI

Present the latest historical actual, the broker {noi_horizon}, and the analyst {noi_horizon} on one row per line item. The {noi_amount_columns} amount columns are dollars. In Analyst Commentary, state each of those {noi_amount_columns} amounts as a percent of total revenue when total revenue is known, and give a concise quantitative reason for each material analyst assumption.

Include recurring FF&E reserves as their own row, below operating expenses. Include an NOI row that reconciles to revenue minus the operating expenses and that reserve. For each line item, name the further diligence required to support the analyst assumption. Keep that request at the subject already named. Do not add a more specific document, form, or exhibit. Leave out transaction and closing paperwork, including seller pricing guidance, loan assumption documentation, and closing cost schedules.

Use this table and no other columns:

{noi_table}

Formatting requirements:

- Use exactly {noi_column_count} columns in every row.
- Do not add, remove, rename, or reorder columns.
- Include the Markdown separator row immediately below the header.
- Include a leading and trailing pipe character in every row.
- Keep each table row on a single line.
- Do not use LaTeX or math delimiters inside table cells.
- Express monetary amounts as numbers with comma separators.
- Do not repeat the table in narrative form.

These formatting requirements take precedence over other financial presentation instructions.
