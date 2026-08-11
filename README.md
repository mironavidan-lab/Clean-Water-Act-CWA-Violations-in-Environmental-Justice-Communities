# Environmental Justice and Clean Water Act Noncompliance in Southwestern Pennsylvania

## Database usage guide

This repository documents facility-level environmental compliance and enforcement in two Southwestern Pennsylvania communities: Clairton and Greater Homewood (Pittsburgh ZIP codes 15206 and 15208). The database was assembled for the research project **“Environmental Justice and Clean Water Act Noncompliance in Two SWPA Communities”** by Mirón Avidan (Chatham University) and Heather Hulton VanTassel (3 Rivers Waterkeeper).

The project asks whether facilities identified as presenting environmental-justice (EJ) concerns experience different patterns of Clean Water Act (CWA) noncompliance and enforcement. It uses three administrative sources at progressively finer levels of detail:

1. the U.S. Environmental Protection Agency’s Enforcement and Compliance History Online database (ECHO);
2. records obtained through informal file reviews (IFRs) from the Pennsylvania Department of Environmental Protection; and
3. electronic discharge monitoring reports (eDMRs), where records could be located.

The data support three linked stages of analysis. Stage I examines the broad facility population using ECHO. Stage II focuses on facilities with a history of noncompliance and compares ECHO, IFR, and eDMR information. Stage III develops detailed case studies of two industry-owned facilities in Clairton: the U.S. Steel Clairton Plant and Key Environmental, Inc. (Koppers).

> **Important:** This is a research database assembled from administrative records, not a live regulatory system. It should not be used to determine a facility’s current legal or compliance status. Verify consequential claims against the underlying agency record.

## Repository contents

| File | Unit of observation | Role |
|---|---|---|
| `environmental_justice_cwa_database.xlsx` | Mixed; one worksheet per data layer | Original workbook preserving worksheet structure, formulas, formatting, filters, and annotations |
| `data/echo_facilities.csv` | Generally one row per ECHO facility record | Broad facility-level ECHO extract used for Stage I screening and analysis |
| `data/ifr_file_review.csv` | Hierarchical facility blocks containing file-level rows | Manual coding of documents returned through IFR requests |
| `data/facility_triangulation.csv` | One row per selected facility, after three header rows | Integrated comparison of ECHO, IFR, and eDMR measures for 22 selected facilities |

The workbook contains **three worksheets**. The first two source-data worksheets are `ECHO_Data` and `IFRs`; `ECHO Vs. IFRS Vs. EDMR` is a derived triangulation worksheet. The CSV exports include all three worksheets so that the integrated work is not lost.

CSV files contain displayed/cached values and are UTF-8 encoded. Use the Excel workbook when formulas, hidden rows, filters, colors, or comments matter. Use the CSV files for scripted analysis and version control.

## Study scope and sample construction

### Geography

The study compares:

- **Clairton**, an industrial community along the Monongahela River; and
- **Greater Homewood**, operationalized in the paper as facilities in ZIP codes **15206 and 15208**.

The `Database` field in `echo_facilities.csv` identifies the source geography assigned during extraction. Researchers should independently check addresses, ZIP codes, coordinates, and municipal boundaries before conducting spatial analysis. Some records may lie near or outside the intended community boundaries, and the triangulation sheet contains comments flagging several special cases.

### Time period

The paper describes ECHO data covering January 2019 through January 2024, with an extraction last updated on **April 16, 2024**. IFR and eDMR collection continued later: the paper states that the first author and a research assistant collected Stage II material from late 2024 through summer 2025. Dates in the IFR sheet therefore refer both to the underlying records and to a later collection/coding process.

### Analytic samples versus repository rows

Do not equate the number of spreadsheet rows with the paper’s final analytic sample.

- The paper reports 187 active facilities initially examined in Stage I and 185 facilities with complete EJ information in the EJ/noncompliance analysis.
- The current `ECHO_Data` worksheet contains a larger working extract, including filtered/hidden rows, blank trailing rows, and records that may not meet the paper’s final inclusion rules.
- The triangulation worksheet contains 22 numbered facilities selected because they had historical noncompliance or were otherwise examined during Stage II. Several comments identify permits or facilities that require special treatment, such as temporary construction permits, non-CWA permits, retired permits, or facilities outside the principal geography.
- The IFR worksheet is not a 192-facility dataset. It contains facility header rows followed by document-level rows within each facility block.

Reproducing a paper statistic therefore requires reconstructing and documenting the relevant inclusion/exclusion rules rather than simply analyzing every populated row.

## Data sources and interpretation

### ECHO

ECHO integrates federal and state compliance and enforcement information. In this project, it provides facility identity, location, EJ screening status, compliance categories, inspection and enforcement counts, penalties, and links to detailed facility reports.

ECHO values are administrative snapshots. A blank value does not necessarily mean zero, and a status may reflect reporting delays, program scope, or agency updates. The paper notes that Pennsylvania information in ECHO may be out of date. When a conclusion depends on a particular facility, follow the `DFR URL` and document the date on which the record was rechecked.

### Informal file reviews

IFR requests supplied facility-specific documents that were manually screened and coded. These documents include inspection reports, notices of violation, compliance orders, correspondence, and other records. The coding fields summarize what a document explicitly states; they are not independent legal determinations.

The IFR CSV retains the worksheet’s hierarchical layout. A row with `SD (#)`, `Permit #`, or `Permitee/Facility Name` begins a facility block. Subsequent rows typically describe individual files while leaving the facility identifiers blank. Before file-level analysis, create explicit facility identifiers by carrying the facility metadata downward only within each block. Do not carry values past the next facility header.

### eDMR

Electronic discharge monitoring reports provide parameter-level information on reported effluent-limit exceedances. eDMR fields appear in the integrated triangulation file rather than in a separate raw eDMR worksheet. Coverage is incomplete: `Not found`, `N/A`, and blank values must not be interpreted as evidence of no violations.

## File and variable guide

### `data/echo_facilities.csv`

This is the main facility-level file. Key fields are grouped below.

| Field(s) | Meaning and use |
|---|---|
| `Database`, `SD (#)` | Assigned study geography and study identifier. `SD (#)` is populated for the subset carried into the detailed review. |
| `FacName`, `FacStreet`, `FacCity`, `FacState`, `FacZip` | Facility name and address from the working ECHO extract. Treat ZIP codes and registry identifiers as identifiers, not quantities. |
| `RegistryID` | ECHO facility registry identifier; normally the strongest field for linking back to ECHO. |
| `FacLat`, `FacLong` | Coordinates for mapping. Validate before high-resolution spatial claims. |
| `FacSNCFlg` | Significant noncompliance flag as supplied by ECHO. |
| `FacQtrsWithNC` | Count of fiscal quarters with noncompliance during the relevant ECHO reporting window. This is a count, not a percentage or a count of individual discharge events. |
| `FacComplianceStatus` | Overall facility compliance category used in the paper’s current-status analyses. Categories in the working file include `No Violation Identified`, `Violation Identified`, and `Significant Violation`; blanks require review. |
| `CAAComplianceStatus`, `CWAComplianceStatus` | Program-specific Clean Air Act and Clean Water Act status. Do not substitute CAA status for CWA status. |
| `FacInspectionCount`, `CAAEvaluationCount`, `CWAInspectionCount` | Facility-wide or program-specific inspection/evaluation counts. |
| `CAAInformalCount`, `CWAInformalCount` | Informal enforcement counts by program. |
| `FacFormalActionCount`, `CAAFormalActionCount`, `CWAFormalActionCount` | Facility-wide or program-specific formal action counts. Blanks and zeros must be distinguished. |
| `CAAPenalties`, `CWAPenalties` | Program-specific monetary penalty totals in U.S. dollars where reported. |
| `FacMapFlg` | ECHO mapping flag. |
| `SupEjscreenFlagUs` | Supplemental EJScreen flag used as the working EJ indicator (`Y`/`N`). Missing values were excluded from the paper’s EJ analysis. |
| `DFR URL` | Link to the ECHO Detailed Facility Report used for provenance and verification. |

### `data/ifr_file_review.csv`

This file records manual review of returned documents.

| Field(s) | Meaning and use |
|---|---|
| `SD (#)`, `Permit #`, `Permitee/Facility Name` | Facility-block identifiers. They are often present only on the first row of a block. |
| `# file`, `File name` | File number within the request return and source filename. File numbers restart across facility blocks and are not globally unique. |
| `Relevant (Y/N)` | Manual screening judgment indicating whether the file was relevant to the study. Values are recorded as `Yes`/`No`, despite the header wording. |
| `Title of document`, `Document date` | Document metadata. Dates include true spreadsheet dates, text dates, and at least one visibly incomplete date; parse with validation. |
| `Number of violations referenced` | Coded number or text describing violations explicitly referenced in the file. Values such as `None Noted` are textual categories, not missing numeric values. |
| `Date of violation(s)`, `violation description(s)` | Dates and narrative descriptions of alleged or recorded violations. Multiple events may appear in one cell. |
| `Corrective actions`, `Time frame` | Coded enforcement or corrective-action information and applicable timing. |
| `Financial penalty` | Monetary penalty where explicitly identified. Standardize currency only after checking the source document and cell contents. |
| `Temporary changes to permit limits`, `length of COA` | Coding of temporary limit changes and compliance-order-agreement duration where available. |
| `Comments` | Research notes, ambiguities, and contextual details. |

### `data/facility_triangulation.csv`

This is a researcher-constructed integration table for 22 selected facilities. It has **three header rows**:

- row 1 identifies the data layer or coding source;
- row 2 supplies years and the IFR-file grouping; and
- row 3 contains the operative field names.

For analysis in R, Python, Stata, or another package, import the file without assuming a one-row header, preserve the three header rows separately, and create unique machine-readable names. Do not discard the first two rows before recording their meaning.

The main blocks are:

- **Facility identity and classification:** study ID, entity/facility name, permit identifiers, EJ status, facility type, ECHO name/address/city, and research comments.
- **ECHO measures:** `FacQtrsWithNC`, `CWAFormalActionCount`, and `CWAPenalties`.
- **IFR coverage and quarterly coding:** number of IFR files; quarterly indicators from 2019 through Q1 2024; manually summed quarters with a violation; total violations; violation descriptions; corrective actions; and penalties.
- **eDMR coding:** file status, facilities included or excluded, maximum-limit exceedances, affected parameters, other parameter violations, direction/type of exceedance, letter-coded violations, and total violations.

The Excel workbook contains formulas in the manual IFR-quarter total column. The CSV contains cached displayed values. Recalculate from the quarterly indicator columns if the file is edited.

## Missing values, zeroes, and coding conventions

The working database uses several absence codes: blank cells, `NA`, `N/A`, `Not found`, `None Noted`, and zero. They are not interchangeable.

- **Blank:** unknown, not entered, structurally inapplicable, or inherited from a hierarchical layout; determine which from context.
- **`NA` / `N/A`:** typically unavailable or not applicable, but usage is not fully standardized.
- **`Not found`:** a search was conducted but the relevant record was not located; this is not proof that no event occurred.
- **`None Noted` / `No Violation`:** manual review did not identify an explicit violation in that particular document.
- **`0`:** an observed or coded zero in the relevant field. Do not automatically replace blanks or textual codes with zero.

A reproducible analysis should retain the original value, add a standardized analysis variable, and state the recoding rule. For example, create `edmr_status_std` separately rather than overwriting `EDMR File status`.

## Recommended workflow

1. **Choose the analysis stage.** Use the ECHO file for broad facility comparisons, the IFR file for document-level content analysis, and the triangulation file for cross-source descriptive comparisons.
2. **Preserve raw fields.** Never overwrite names, source codes, narrative cells, or missing-value markers. Create derived variables in a separate script or processed dataset.
3. **Define the sample explicitly.** Record geography rules, active-facility rules, environmental program, reporting window, EJ-data completeness, and any permit exclusions.
4. **Create stable identifiers.** Prefer `RegistryID` for ECHO records and permit number plus study ID for reviewed facilities. Facility names alone are not reliable join keys.
5. **Normalize cautiously.** Standardize case, whitespace, city names, permit numbers, categorical missing values, and dates in new columns. Keep a change log.
6. **Reconstruct the IFR hierarchy.** Forward-fill facility metadata within blocks, then form a unique document key such as `study_id + permit + file_number + filename`.
7. **Validate joins manually.** ECHO facility names and IFR permit holders may differ. Review the triangulation comments and avoid fuzzy matching without documented checks.
8. **Separate current status from history.** `FacComplianceStatus` is a status snapshot; `FacQtrsWithNC` summarizes historical quarters. They answer different questions.
9. **Distinguish programs.** The database includes CAA and CWA fields. A facility’s overall or CAA noncompliance does not by itself establish CWA noncompliance.
10. **Triangulate rather than force agreement.** Differences among ECHO, IFR, and eDMR counts may reflect reporting units, dates, coverage, definitions, or missing records. Treat discrepancies as findings to investigate, not automatic data errors.
11. **Archive an analysis-ready derivative.** Save code and a processed file separately, with the source-file checksum and analysis date.
12. **Recheck live sources before publication.** Administrative records may be corrected or updated after this snapshot.

## Reproducing the paper’s analyses

The outline describes three principal Stage I analyses:

- a contingency table and chi-square test relating EJ status to current noncompliance;
- t-test and ANOVA models relating current compliance status and EJ status to historical noncompliance quarters; and
- descriptive comparison of formal regulatory actions among currently noncompliant facilities.

To reproduce these results, first implement the paper’s final facility inclusion rules and exclude records missing the EJ indicator where required. Document how detailed compliance categories are collapsed into `compliant` and `noncompliant`, whether terminated permits are included, and how blanks are handled. The outline reports results for an earlier analytic snapshot; values should not be assumed to reproduce from every row in the working workbook without applying those decisions.

Stage II and III results are primarily descriptive because the reviewed sample is small and source coverage is uneven. Appropriate outputs include facility profiles, cross-source count comparisons, distributions of IFR files, violation types, penalties, and documented inconsistencies. Avoid treating the number of files as the number of violations or the number of noncompliant quarters as the number of discharge exceedances.

## Known limitations

- The database covers two selected communities and is not representative of Pennsylvania or the United States.
- Administrative databases can be incomplete, delayed, revised, or inconsistent across programs.
- ECHO, IFR, and eDMR measures have different units and coverage; apparent discrepancies may be real, definitional, or procedural.
- IFR coding relies on the documents returned and on human interpretation of explicit content.
- eDMR coverage is incomplete and appears only in the triangulation table.
- The working workbook contains nonstandard missing-value codes, mixed date formats, spelling variants, free-text cells, and special-case records.
- Facility and permit relationships can be many-to-one or change over time.
- EJ status is an administrative screening indicator, not a complete measure of community exposure, vulnerability, harm, or procedural justice.
- Some workbook rows are filtered or hidden. CSV does not preserve that state.

## Ethical and responsible use

Facility records concern public regulatory activity, but analysis can still affect communities, workers, agencies, and facility operators. Attribute claims to their source and date, distinguish reported violations from allegations or coding judgments, and avoid implying causality from observational associations. Community-level findings should not stigmatize residents or reduce environmental justice to a binary flag. Where possible, interpret quantitative patterns alongside local history, institutional capacity, and community knowledge.

## Citation

The associated paper is in development. Until a final citation or DOI is available, cite the database as a working research dataset and include the repository version or commit hash and access date. A suggested provisional citation is:

> Avidan, M., & Hulton VanTassel, H. (2025). *Environmental Justice and Clean Water Act Noncompliance in Two Southwestern Pennsylvania Communities* [Research database]. Working dataset.

Also cite the underlying agency source when using ECHO, IFR, or eDMR records. Replace the provisional citation when the authors release a formal dataset citation or the paper is published.

## Questions and corrections

Users who identify a suspected transcription error, ambiguous facility match, broken source link, or coding inconsistency should report the facility identifier, permit number, field, current value, proposed correction, supporting source, and date accessed. Corrections should be made through a documented version-control change rather than silently editing the raw files.
