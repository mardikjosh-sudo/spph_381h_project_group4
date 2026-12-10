# Source and limitations

## Data source

- **Source:** [Public Health Agency of Canada, *Opioid- and Stimulant-related Harms in Canada*](https://health-infobase.canada.ca/substance-related-harms/opioids-stimulants/), September 22, 2026 CSV snapshot in `data/SubstanceHarmsData.csv`.
- **Technical documentation:** [PHAC technical notes](https://health-infobase.canada.ca/substance-related-harms/opioids-stimulants/technical-notes.html) describe coverage and 2025 reporting changes.
- The repository's fixed snapshot avoids live-data changes during rendering.

## Analytic sample and exclusions

- The analysis includes opioid-death annual crude-rate records for 2016–2025 for 14 jurisdictions: 13 provinces and territories plus the Canada reference series.
- Three measures are used per jurisdiction-year: overall, male, and female crude rates.
- Quarterly records, 2026 partial-year records, other substances, counts, and percentage measures are excluded.
- Nunavut 2023 is excluded from the 2016–2024 summary because it covers only part of the year.
- 2025 is kept in the audit and annual figures but is not included in the common 2016–2024 summary because the PHAC technical notes indicate reporting changes for selected series.
- Suppressed and unavailable values remain missing. Published zeroes remain zero. Male-to-female ratios are calculated only with a positive female denominator.

## Interpretation

The results are **descriptive** surveillance findings, not predictive estimates or causal evidence. Crude rates are not age-adjusted, and jurisdiction comparisons may reflect differences in population age structure, reporting coverage, and investigation status.

## Privacy and stewardship

The source contains aggregate published surveillance values, not individual records. The project does not attempt to infer or identify individuals and should not be used to rank jurisdictions or services.

## Limitation to state aloud

The 2024 Canada rate was higher than the 2016 rate, but these two endpoints do not show a uniform annual increase or explain why the rate changed.

## References

- Public Health Agency of Canada. 2026a. *Opioid- and Stimulant-Related Harms in Canada*. <https://health-infobase.canada.ca/substance-related-harms/opioids-stimulants/>.
- Public Health Agency of Canada. 2026b. *Technical Notes: Opioid- and Stimulant-Related Harms in Canada*. <https://health-infobase.canada.ca/substance-related-harms/opioids-stimulants/technical-notes.html>.
