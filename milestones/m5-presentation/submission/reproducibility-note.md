# Reproducibility Note

The analysis uses the committed public CSV snapshot at `data/SubstanceHarmsData.csv` (SHA-256 `b9f014cedb78acfcee2b6307ff42aea6fa5116c61150af304d677f26faff14fa`). The report reads it with repository-relative paths; it does not query the live PHAC site during rendering. The source and technical notes are linked in the report.

From the repository root in an environment with Quarto, R, and the R packages `readr`, `dplyr`, `tidyr`, `knitr`, and `ggplot2`, run:

```sh
quarto render milestones/m5-presentation/submission/report-draft.qmd
```

The command writes `report-draft.html` beside the QMD and regenerates `outputs/table1.csv` and `outputs/missingness-summary.csv`. Table 1 contains the common 2016–2024 year columns and jurisdiction-level Overall, Female, and Male rows; `S`, `NA`, and `P` distinguish suppressed, unavailable, and partial-year values. The availability audit and figures retain the 2025 observations. Analysis chunks are separate from table and figure chunks, and analytical code is hidden in the rendered report. The HTML embeds figures for standalone viewing. The source checks unique jurisdiction-year keys, the 140-row / 14-series panel, and unexpected missing-value labels.
