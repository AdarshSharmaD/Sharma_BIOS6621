# Sharma_BIOS6621

This is my repository for BIOS 6621 Statistical Consulting.  
Author: Adarsh Sharma

## Dr. Guth’s OSCE project

For this project, I looked at whether students classified as URM by the
University of Colorado School of Medicine scored differently from non-URM
students on each of the 16 pre-clerkship OSCE assessments. I used the
school’s URM definition because the question was about students at that
school and how they performed on its assessments.

I used a mixed-effects model to see whether the difference between the
groups varied by assessment. I also compared OPC final course grades and
added an exploratory comparison of USMLE Step 1 and Step 2 CK scores.

## Project files

- [Final HTML report](Reports/Guth_FinalReport1.html) — download it and open it in a web browser to read the formatted report.
- [Final report R Markdown](Code/Guth_FinalReport01.Rmd) — this is the file I used to run the analysis and knit the report.
- [Data checking R Markdown](Code/Data-Checking.Rmd) — before running the analysis, I checked for duplicate student IDs, counted missing OSCE scores, and reviewed the variable codes and score ranges. I also plotted the OSCE scores to see which assessments had many scores at or near 100.

## How to run the report

I keep the student data locally. With an authorized copy of
`BIOS6621_Guth_data.csv`, place it in your local `DataRaw/` folder. Open
`Sharma_BIOS6621.Rproj` in RStudio, then open `Code/Guth_FinalReport01.Rmd`
and click **Knit**.

The appendix of the final report lists the R and package versions I used.
