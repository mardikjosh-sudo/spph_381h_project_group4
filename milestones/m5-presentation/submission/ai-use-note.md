# AI-Use Note

## What AI helped with

ChatGPT (Codex) helped revise the M3 report into the M5 final report, implement the feedback on Table 1, organize analysis separately from rendered visuals, and update the project and reproducibility notes. The prompts below summarize the intended task for each code block; they are also recorded inline in `report-draft.qmd` beside each chunk. They are prompt summaries, not verbatim historical chat transcripts.

## Code-block audit

| QMD chunk | AI prompt summary | Verification | Result |
|---|---|---|---|
| `setup` | Load only the R packages needed for data preparation and visuals. | Confirmed each package is used by a later chunk. | Packages attach silently; no setup output. |
| `analysis-prepare-region-year-data` | Read the fixed CSV; select annual opioid-death crude rates from 2016–2025; preserve zeros and suppression; calculate ratios only with a positive female denominator; flag partial-year and 2025 reporting changes. | Checked filters, unique keys, numeric values, zeros, and source labels. | A 140-row panel for 14 series and 10 years. |
| `tbl-selection-flow` | Display source-record and jurisdiction-year counts. | Checked that selected data contain overall, female, and male records per jurisdiction-year. | The table documents the source-to-panel selection. |
| `analysis-summary-eligibility` | Retain common 2016–2024 columns, mark Nunavut 2023 partial-year data, and retain 2025 for audit and figures. | Checked coverage and caveats against the CSV and PHAC technical notes. | 126 jurisdiction-years in Table 1, including one partial-year observation; 2025 remains in the panel. |
| `tbl-selection-counts` | Render counts for the Table 1 window and partial-year marker. | Reconciled counts with the selected panel and PHAC coverage note. | The table shows the 2016–2024 scope, `P` marker, and 2025 count. |
| `analysis-missingness` | Summarize numeric, missing, suppressed, unavailable, and zero-denominator counts for overall, male, female, and ratio values; export the result. | Compared categories and percentages with independent base-R counts and the CSV output. | A four-measure audit covering all 140 jurisdiction-years, exported as `missingness-summary.csv`. |
| `tbl-missingness-summary` | Render the missingness audit with the observation unit identified. | Compared rendered values with the exported CSV. | Availability and reasons for gaps are visible before interpretation. |
| `analysis-regional-summary` | Build annual Table 1 with one row per jurisdiction and sex category, one column per year (2016–2024), rates per 100,000, and `S`/`NA`/`P` codes; retain gaps. | Checked the 42-row grid, year columns, code mapping, and formatted numeric cells against the source CSV. | Annual Table 1 exported as `outputs/table1.csv`. |
| `tbl-annual-rates` | Render the annual table with jurisdiction and sex sub-rows and define all codes. | Compared rates with the source and confirmed reported zeroes remain distinct from all markers. | Table 1 shows all nine years for each jurisdiction and measure. |
| `analysis-endpoint-comparison` | Compare published overall rates in 2016, 2024, and 2025 while preserving source labels and reporting cautions. | Compared endpoint values and flags with the CSV and PHAC notes. | An endpoint data frame with source labels preserved. |
| `tbl-endpoint-comparison` | Render selected endpoints without implying they show the complete trajectory. | Compared displayed values with the PHAC CSV. | The endpoint table supports a concise but qualified comparison. |
| `analysis-plot-data` | Prepare separate plotted and connecting-line values to preserve gaps and disconnect caution points. | Checked partial-year and reporting-change flags. | Plot-ready series retain gaps and separate 2025 caution points. |
| `fig-overall-rates` | Plot province/territory panels with a Canada reference, common zero-based axes, gaps, and disconnected 2025 caution triangles. | Checked plotted values, partial-year omission, and disconnected points. | A faceted annual-rate figure with comparable axes and a Canada reference. |
| `fig-sex-ratios` | Plot male-to-female ratios with a reference line at 1, gaps, disconnected caution points, and labels where ratios cannot be calculated. | Checked ratios, positive denominators, missing gaps, and no-ratio panel labels. | A faceted ratio figure that avoids treating missing ratios as equality. |

## What I changed and verified

I replaced the former summarized Table 1 with an annual-value table. The output uses all 2016–2024 year columns and keeps the partial-year Nunavut 2023 cells visible as `P`; suppressed and unavailable values are shown as `S` and `NA`. I separated data analysis from table/figure rendering, hid analysis code in the rendered report, and placed explanatory prose after each visual. The report disables code messages and warnings.

The report was rendered from the repository root using the command in `reproducibility-note.md`. The rendered HTML, generated CSV outputs, table structure, source-data matches, and figure labels were checked after rendering.
