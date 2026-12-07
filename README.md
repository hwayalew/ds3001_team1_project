# DS 3001 Semester Project

Fork this repository once for your team and use the fork as the single record of your semester project.

## Project information

- **Project title:** Using Online Customer Rating to Examine Restaurant Health Inspection Results
- **Team members:** Raffaella Alpaca, Helen Ayalew, Angel Pavu
- **Repository URL:** https://github.com/hwayalew/ds3001_team1_project

## Overview of Project
Our goal for this project is to compare online customer ratings on restaurants with the health-inspection results in Fairfax County and Falls Church to determine whether the restaurants customer ratings and health inspections are corelated.

We got our data sets from Health Food Inspection Results with a total of 13,271 inspections across 3,840 restaurants and Google Reviews of restaurants in Fairfax County and Falls Church included 876 local restaurants listing.

## Repository structure

```text
.
├── README.md
├── notebook.ipynb
├── final_report.docx
├── Fairfax_fallsChurch_inspection.ipynb
└── data/
    └── fairfax_falls_church_google_restaurants.csv
    └── food_inspections_all.xlsx
```

- `README.md` is the file that overviews the project contents and files.
- `notebook.ipynb` is the primary notebook. It runs from beginning to end
  and reproduce the results reported in `final_report.docx`.
- `final_report.docx` is the required report template. Complete it without
  changing the filename.
- `Fairfax_fallsChurch_inspection.ipynb` is the notebook we used to extract the data from the website to `food_inspections_all.xlsx`
- `data/` contains the data needed to reproduce the analysis or instructions
  for obtaining data that cannot be included in the repository.
- `fairfax_falls_church_google_restaurants.csv`is the data set that contains Fairfax and Falls Church customer restaurant ratings.
- `food_inspections_all.xlsx` is the data set that contains Fairfax and Falls Church Health Food Inspections Results.