# M5 Final Report

## Project and audience

**Title:** Apparent Opioid Toxicity Death Rates Across Canada, 2016–2025

**Audience:** Provincial and regional public-health decision makers who need a concise, qualified view of published opioid mortality surveillance.

## Research question

How did PHAC's published annual crude rates of apparent opioid toxicity deaths vary across Canada's provinces and territories from 2016 to 2025? Where both sex-specific rates are available, how did the reported male-to-female rate ratio vary?

## Data and analytic sample

The report uses the September 22, 2026 Public Health Agency of Canada *Opioid- and Stimulant-related Harms in Canada* CSV snapshot committed at `data/SubstanceHarmsData.csv`. It selects annual opioid-death crude rates for 2016–2025: 420 rate records forming 140 jurisdiction-years across 13 provinces and territories plus PHAC's separate Canada reference series. Table 1 uses one column for each year from 2016 through 2024 and sub-rows for Overall, Female, and Male within each jurisdiction. Its cells show the published crude rate per 100,000, `S` for suppressed, `NA` for unavailable, and `P` for Nunavut's partial-year 2023 data. A reported zero remains a numeric zero. The availability audit, endpoint table, and figures retain the 2025 values with reporting-change cautions for British Columbia, Quebec, and Canada.

## Current finding

PHAC reported a Canada crude rate of 7.8 deaths per 100,000 in 2016 and 16.2 in 2024. These endpoints do not show what happened in between or explain why the rate changed. Because crude rates are not adjusted for age, they should not be used to rank jurisdictions. The annual table and jurisdiction panels show variation in both reported rates and data availability.

## M3 feedback addressed

Table 1 now uses consistent annual columns, jurisdiction-level sex sub-rows, one reported value per cell, and explicit `S`, `NA`, and `P` codes. The 2023 Nunavut observation remains visible but is identified as partial-year data. The report keeps analysis code separate from table/figure rendering code, suppresses code output for analytical chunks, and places the rendered visuals before their explanatory paragraphs. Messages and warnings are disabled in the rendered report. Each code block includes an AI prompt, verification note, and result summary in the QMD; the AI-use note provides the audit trail.

## Interpretation and limitations

These are descriptive aggregate surveillance rates, not individual-level data. The rates are crude rather than age-adjusted; suppressed and unavailable values are not estimates; and the 2025 values for British Columbia, Quebec, and Canada are subject to reporting changes. The results can help identify patterns for local review but cannot explain causes, evaluate service performance, or establish which policy response would work.
