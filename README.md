# Opioid Toxicity Death Rates Across Canada

**Audience:** provincial and regional public-health decision makers

**Question:** How did reported annual crude opioid-death rates vary across Canadian provinces and territories from 2016–2025, and where did male and female sex-specific rates permit a ratio?

This project uses a fixed, public PHAC surveillance CSV snapshot. The report and knowledge-translation materials describe aggregate patterns only; they do not support causal, policy-effectiveness, or jurisdiction-ranking claims.

**Headline findings:** Canada's published crude rate was 7.8 deaths per 100,000 in 2016 and 16.2 in 2024, an observed endpoint increase of 8.4 (107.7%). Jurisdiction trajectories vary, and sex-specific ratios are available only where both published rates are usable. These descriptive results do not explain causes or justify ranking jurisdictions.

## Repository map

```text
data/                 <- Fixed public CSV snapshot and data notes
dashboard/            <- Static dashboard-style knowledge-translation preview
milestones/           <- Group milestone submissions and final portfolio
  m5-presentation/submission/
                      <- Presentation, final report, and supporting notes
references.bib        <- BibTeX sources for Quarto documents
README.md             <- Project overview and rerun instructions
```

Key final artifacts:

- Report source: [milestones/m5-presentation/submission/report.qmd](milestones/m5-presentation/submission/report.qmd)
- Rendered report: [milestones/m5-presentation/submission/report.html](milestones/m5-presentation/submission/report.html)
- KT preview source: [dashboard/dashboard.qmd](dashboard/dashboard.qmd)
- Rendered KT preview: [dashboard/dashboard.html](dashboard/dashboard.html)
- Presentation source: [milestones/m5-presentation/submission/slides.qmd](milestones/m5-presentation/submission/slides.qmd)
- Rendered presentation: [milestones/m5-presentation/submission/slides.html](milestones/m5-presentation/submission/slides.html)
- Final portfolio: [milestones/final-portfolio/submission/](milestones/final-portfolio/submission/)

## Reproduce the final artifacts

Run these commands from the repository root in the configured Codespace or local environment:

```sh
quarto render milestones/m5-presentation/submission/report.qmd
quarto render dashboard/dashboard.qmd
quarto render milestones/m5-presentation/submission/slides.qmd
```

Required R packages are `readr`, `dplyr`, `tidyr`, `knitr`, and `ggplot2`.

## Data and stewardship

The source is the Public Health Agency of Canada's public *Opioid- and Stimulant-related Harms in Canada* data. The snapshot and access notes are in [data/README.md](data/README.md). No raw individual-level records or credentials are committed. Suppressed and unavailable values remain missing, and 2025 reporting changes are disclosed in the report and slide deck.
