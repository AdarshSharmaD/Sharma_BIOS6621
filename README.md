# Sharma_BIOS6621

BIOS 6621 Statistical Consulting  
**Author:** Adarsh Sharma

## Dr. Guth’s final OSCE report

This project compares pre-clerkship OSCE scores and OPC final course grades
by institutional underrepresented in medicine (URM) status. It also includes
an exploratory comparison of USMLE Step 1 and Step 2 CK scores.

- [Final report (HTML)](Reports/Guth_FinalReport1.html)
- [R Markdown source and analysis code](Code/Guth_FinalReport01.Rmd)

To view the formatted report, download the HTML file from GitHub and open
it in a web browser.

## Repository folders

| Folder | Contents |
|---|---|
| `Background/` | Study descriptions, assignment instructions, and reference materials |
| `Code/` | R scripts and R Markdown source files |
| `Reports/` | Knitted reports |
| `DataProcessed/` | Cleaned or derived datasets |
| `DataRaw/` | Location for original input files |

## Data sources

| File | Description |
|---|---|
| `BIOS6621_Guth_data.csv` | Course-provided student data used in the analysis |
| `BIOS6621_Guth_data_values.csv` | Course-provided reference for variable codes |

## Reproduce the report

1. Place an authorized copy of `BIOS6621_Guth_data.csv` in `DataRaw/`.
2. Open `Sharma_BIOS6621.Rproj` in RStudio.
3. Open `Code/Guth_FinalReport01.Rmd` and click **Knit**.
4. Save the knitted HTML as `Reports/Guth_FinalReport1.html`.

The source uses relative file paths. The report’s appendix lists the R
and package versions used to generate the report.
