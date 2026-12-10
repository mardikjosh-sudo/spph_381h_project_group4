# Data provenance and access

The project uses the public aggregate CSV snapshot `SubstanceHarmsData.csv`.

- **Source:** Public Health Agency of Canada, *Opioid- and Stimulant-related Harms in Canada*
- **Snapshot date:** September 22, 2026
- **Access used by the project:** October 26, 2026
- **Source page:** <https://health-infobase.canada.ca/substance-related-harms/opioids-stimulants/>
- **Technical notes:** <https://health-infobase.canada.ca/substance-related-harms/opioids-stimulants/technical-notes.html>
- **Sharing boundary:** The committed file contains aggregate published surveillance values, not individual-level records.

No credentials or private URLs are used. The report reads this fixed file with repository-relative paths and does not query the live PHAC site. Suppressed or unavailable source labels remain missing in analysis; published zeroes remain zero. 2025 and Nunavut partial-year coverage are treated with explicit reporting caveats.
