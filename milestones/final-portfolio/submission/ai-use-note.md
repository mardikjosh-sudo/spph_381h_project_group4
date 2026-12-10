# AI-Use Note

This cumulative note records AI assistance and human verification across the project. The inherited M2 prompts and checks below are historical audit entries; they describe the earlier M2 work, not new checks performed for the final portfolio. M3 prompt summaries are also identified as summaries rather than verbatim chat transcripts.

## Early milestone uses

### M0 group formation

AI helped make the group plan more concise and clarify parts of the communication plan.

**Verification:** The group independently tested repository and Codespace access, checked project scope, and made its own decisions about sources, interpretation, privacy, and submission.

### M1 proposal

AI helped outline variables in the PHAC dataset, summarize technical-note limitations, and edit proposal wording.

**Verification:** The group checked variable descriptions against the CSV, checked limitations against PHAC documentation, and compared edited passages with the original to ensure meaning and claims were retained.

## Audit trail

### Inherited M2 code-audit entries

The seven inherited M2 code-audit entries below are copied verbatim from the group's M2 `ai-use-note.md`. Their verification describes the M2 analysis. The M3 revision entries describe changed code and checks for that draft; comments for unchanged chunks were retained from the M2 QMD.

**prepare-region-year-data (M2)**

#### AI prompt

Read the PHAC CSV using repository-relative paths. Select annual opioid-death crude rates for 2016-2025 and reshape overall, male, and female values into unique region-years. Preserve zeroes and suppression labels, calculate ratios only with a positive female denominator, and flag partial-year coverage and the specified 2025 reporting changes.

#### Verification

Checked source filters, unique keys, numeric values, zeroes, and raw suppression labels.

**missingness-and-export (M2)**

#### AI prompt

Before exclusions, summarize availability of overall, male, female, and ratio values across all selected region-years. Include numeric and missing counts, missing percentages, and separate counts for suppression, unavailable values, and zero denominators. Display and export missingness-summary.csv.

#### Verification

Compared all availability categories and percentages with separate base-R counts and the exported CSV.

**summary-eligibility (M2)**

#### AI prompt

Create a summary dataset excluding partial-year Nunavut 2023 and the flagged 2025 records for BC, Quebec, and Canada. Retain the original panel for the availability audit and display the number excluded for each reason alongside the number of remaining region-years.

#### Verification

Checked Nunavut 2023 and the three flagged 2025 rows against PHAC notes and the group's M1 plan.

**table1-and-export (M2)**

#### AI prompt

Summarize each region and measure using eligible-year N, numeric N, missing N, and mean (sample SD) across available annual values. Handle groups with zero or one numeric value explicitly, round summaries to two decimals, and display and export the same table as table1.csv.

#### Verification

Checked numeric-year N, means, and sample SDs with independent base-R summaries and CSV read-back.

**table1-and-export / endpoint-comparison (M2)**

#### AI prompt

Align Yukon and Northwest Territories' overall means to years with both sex-specific rates reported, list the calendar years used in Table 1, and retain Prince Edward Island's independently reported overall series. Expand the endpoint comparison to 2016, 2024, and 2025, and organize the report under the M2 example's headings.

#### Verification

Checked matched year sets and recalculated means against the prepared panel; compared endpoint values with the source CSV, including suppression and unavailable labels; confirmed the six report headings match the example.

**figure-overall-rates (M2)**

#### AI prompt

Follow our M1 plan with one panel per province or territory, blue annual crude-rate trends, and a grey PHAC Canada reference. Preserve gaps, omit partial-year Nunavut 2023, and show flagged 2025 values as disconnected triangles. Use common zero-based axes and explain colours and markers.

#### Verification

Checked plotted values against source rates and confirmed partial-year omissions and disconnected caution points.

**figure-sex-ratios (M2)**

#### AI prompt

Plot annual male-to-female rate ratios by province or territory using common zero-based axes and a dashed reference at 1. Preserve gaps and disconnected flagged 2025 points, label panels with no defined ratios, and explain that missing ratios do not imply equality or describe gender identity.

#### Verification

Checked ratios against male and female rates, positive denominators, missing-data gaps, and empty-panel labels.

### Additional M2 methods-note audits

**AI prompt:** Summarize the key points in the provided course guidance and M2 project documents, then use them to outline a concise methods note covering data selection, missingness and exclusions, summaries, figures, and limitations.

**Verification:** The group revised the outline into a methods note describing the completed analysis and checked its claims against the QMD and exported tables.

**AI prompt:** Review methods-note.md for clarity and consistency with the M2 analysis, exported tables, and rendered report. Identify ambiguous wording about the counts, Canada reference series, exclusions, and limitations.

**Verification:** Cross-checked methods-note claims against the QMD and CSV outputs; the group reviewed and revised the final wording.

### M3 revision audit

The M3 prompt summaries below describe the actual M2 feedback and subsequent report revisions; they are representative summaries, not verbatim historical chat transcripts.

**prepare-region-year-data — output path only**

**AI prompt summary:** Keep the M2 data preparation unchanged, but write its generated CSV outputs under `milestones/m3-project-update/submission/outputs`.

**Verification:** Compared this chunk with M2; only `out_dir` changed. Confirmed the fixed CSV hash and generated M3 CSV outputs after rendering.

**summary-eligibility — common window**

**AI prompt summary:** Revise the M2 summary-eligibility chunk to use the same 2016–2024 calendar window for every region after checking data availability. Exclude partial-year Nunavut 2023, retain all 2016–2025 rows in the availability audit and figures, and display the Table 1 selection counts.

**Verification:** Checked 126 region-years in 2016–2024 before the Nunavut exclusion, 125 afterward, and the 2025 and Nunavut cautions against the source data and PHAC technical notes.

**table1-and-export — compact regional table**

**AI prompt summary:** Revise the M2 Table 1 chunk into one row per region and four columns: overall, female, male, and male-to-female ratio. Use the common 2016–2024 window, show mean (sample SD) and contributing-year n in each cell, remove year lists, and explain remaining n differences in the caption. Retain matched-year overall means for Yukon and the Northwest Territories and PEI's independently reported overall series.

**Verification:** Audited availability across all 14 regions and four measures; independently recalculated all 56 exported table cells from the CSV and checked the matched-year counts (Yukon n=4; Northwest Territories n=5).

**M3 AI assistance and changes:** AI adapted the M2 analysis into the M3 report, revised the summary window and Table 1 after M2 feedback, and helped draft report and submission notes. The M3 preparation chunk wrote outputs to the M3 folder; the summary used 2016–2024 across regions; Table 1 presented four key measures and contributing-year counts. The group retained the matched-year rule for Yukon and the Northwest Territories, excluded partial-year Nunavut 2023, and kept 2025 in the annual figures and availability audit.

**M3 verification:** Compared M2 and M3 code chunks; checked the fixed CSV fingerprint, selection and availability counts, PHAC technical notes, and all 56 Table 1 cells against the CSV and exported table. The report rendered after the revisions.

## M5 presentation and final-portfolio audit

The following are summaries of AI assistance for the final report, slides, narration, and submission materials. They are not verbatim prompt transcripts.

**Narration script and slide wording**

- **AI assistance:** Helped draft and edit the narration script, suggest the presentation title and slide headings, and clarify slide wording.
- **Verification:** Compared narration and slide claims against the final report and fixed PHAC CSV; manually checked the Canada endpoint values and interpretation. The script is about 935 words. The group still needs to record and rehearse it; actual narration duration and pacing have not yet been verified.

**Code organization and rendered output**

- **AI assistance:** Helped separate analysis/preparation code from visual-output code and suppress code, messages, and warnings from rendered presentation materials.
- **Verification:** Checked the labeled analysis and figure chunks, confirmed `echo`, `message`, and `warning` settings in the Quarto sources, and rendered the report, dashboard, and slides. Rendering completed successfully.

**Feedback summary and slide authorship/layout**

- **AI assistance:** Helped summarize the TA's Canvas feedback and the professor's project-meeting comments, add the four team members' names, and reorganize the slide sequence and layout.
- **Verification:** The group reviewed the feedback summary against the comments supplied for the project and checked the resulting changes. Checked the rendered title slide for all four names, confirmed the title matches the report, and confirmed the deck has a title plus six content slides.

**Evidence, source notes, and final-portfolio documents**

- **AI assistance:** Helped refine the source/limitations note, README, repository access note, checklists, risk list, and final AI-use audit.
- **Verification:** Checked the PHAC citations, provenance, sample and exclusions, descriptive/non-causal claims, and the reported 2016 and 2024 Canada values against the fixed CSV and technical notes. Reviewed the final prose for unsupported claims and privacy concerns.

## Overall AI-use summary

Across the project, AI assisted with data-analysis code, missingness and summary checks, report structure and wording, figures and tables, slide wording and layout, narration drafting, feedback summaries, and submission documentation. AI did not approve the analysis, decide what data were safe to share, or make the group's final interpretation and submission decisions.

## What the group changed

The group adapted the AI-assisted code to the PHAC data and project plan, revised analysis and visual-output sections, selected the final claims and limitations, edited the narration and slides, and accepted only feedback-summary and prose changes that matched the source comments and project evidence.

## Human review and responsibility

The group checked AI-assisted numeric results and citations against the fixed CSV and PHAC technical notes, tested code by rendering the report, dashboard, and slides, and reviewed the prose for accuracy, tone, privacy, and causal overclaiming. No row-level or identifiable data was uploaded to AI tools. The group retains responsibility for approving every number, citation, code chunk, interpretation, and sharing decision.
