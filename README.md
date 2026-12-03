# Sharma_BIOS6621

Repository for BIOS_6621 Statistical Consulting.
Author: Adarsh Sharma

## Project folders

- Background: Study descriptions, assignment instructions, data dictionaries, and reference materials.
- Code: R scripts for data preparation and statistical analysis.
- Reports: R Markdown reports and their knitted HTML, Word, or PDF output.
- DataProcessed: Cleaned or transformed datasets created by code.
- DataRaw: Original datasets.

## Reproducibility

Data corrections will be made in code rather than by editing the raw data.
Reports will use relative file paths so the project can run on another computer.

## Dr. Guth’s final OSCE report

- [Knitted HTML report](Reports/Guth_FinalReport1.html)
- [R Markdown source and analysis code](Reports/Guth_FinalReport1.Rmd)

The report compares pre-clerkship OSCE scores and OPC final course grades
by institutional URM status.

### Data sources

| File | Source and contents | Creation date |
|---|---|---|
| `BIOS6621_Guth_data.csv` | BIOS 6621 course-provided student data used in the analysis. | Unavailable |
| `BIOS6621_Guth_data_values.csv` | BIOS 6621 course-provided reference for variable codes. | Unavailable |

### Reproduce the report

Place an authorized copy of `BIOS6621_Guth_data.csv` in `DataRaw/`.
Open `Reports/Guth_FinalReport1.Rmd` in RStudio and click **Knit**.
The report uses `rmarkdown`, `bookdown`, `knitr`, `dplyr`, `tidyr`,
`tidyselect`, `ggplot2`, `lme4`, and `kableExtra`.
