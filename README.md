# Complaints, Cleanliness, and Chance: What Drives a Failed Food Inspection in Chicago?

**Author:** Christian Young
**Course:** MATH 014 Introduction to Data Science, Fall 2026, Howard University

## Dataset
- **Name:** Food Inspections, City of Chicago Data Portal
- **Link:** https://data.cityofchicago.org/Health-Human-Services/Food-Inspections/4ijn-s7e5
- **Downloaded:** November 21, 2026 (`Food_Inspections_20261121.csv`)
- **Sample rule:** inspections dated in calendar year 2025 with a Pass, Pass w/ Conditions, or Fail result. 318,725 raw rows, 19,205 in 2025, 16,060 after removing no-outcome results.
- The raw file (about 357 MB) is not uploaded because GitHub rejects files over 100 MB. Download it from the link above.

## Summary of findings
Risk category barely predicts failing (21 to 23%), but complaint-triggered inspections fail 35.1% of the time versus 22.5% for routine canvass, and the median failed inspection cites 6 violations versus 2 for a pass.

## Files
- `christian_young_final_project_report.docx`: Part I report
- `christian_young_final_project.ipynb`: Part II notebook
- `christian_young_final_project.html`: HTML export of the fully run notebook
- `christian_young_final_project.csv`: cleaned 2025 dataset (16,060 rows)
- `christian_young_final_project_slides.pptx`: Part III presentation slides

## How to run
Put `Food_Inspections_20261121.csv` in the same folder as the notebook, run `pip install plotly` once, then choose Kernel > Restart & Run All.

## AI use
No AI Tools were Used.
