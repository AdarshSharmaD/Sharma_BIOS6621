# Sharma_BIOS6621

This is my repository for BIOS 6621 Statistical Consulting.  
Author: Adarsh Sharma

## Dr. Guth’s OSCE project

For this project, I looked at whether URM and non-URM students differed
in mean scores on each of the 16 pre-clerkship Objective Structured Clinical
Examination (OSCE) assessments. I used the University of Colorado School
of Medicine’s definition of underrepresented in medicine (URM) because
Dr. Guth’s question focused on students and assessments at that school.

I used a mixed-effects model to see whether the score difference between
the groups varied by assessment. I also compared OPC final course grades
and added an exploratory comparison of USMLE Step 1 and Step 2 CK scores.

## Project files

- [Final HTML report](Reports/Guth_FinalReport01.html) — download the file and open it in a web browser to read the formatted report.
- [Final report R Markdown](Code/Guth_FinalReport01.Rmd) — the code I used to run the analysis and knit the final report.
- [Data checking report](Reports/Data-Checking.pdf) and [R Markdown source](Code/Data-Checking.Rmd) — I checked for duplicate student IDs, counted missing OSCE scores, reviewed variable codes and score ranges, and plotted score distributions to see where scores clustered near 100.
- [Scope of work](Reports/SOW_Guth.pdf) — the original project questions and analysis plan.

## How to run the report

I keep the student-level data local. If you have an authorized copy of
`BIOS6621_Guth_data.csv`, place it in the `DataRaw/` folder on your computer.
Open `Sharma_BIOS6621.Rproj` in RStudio, then open
`Code/Guth_FinalReport01.Rmd` and click **Knit**.

The report creates the datasets it needs during knitting, so
`DataProcessed/` can stay empty. The data checking file also uses
`BIOS6621_Guth_data_values.csv`, the course-provided coding reference.
The final report appendix lists the R and package versions I used.
